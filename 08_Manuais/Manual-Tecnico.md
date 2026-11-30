# Financy: Manual Técnico

Trabalho integrador de Garantia da Qualidade de Software, etapa A3. Artefato 18.

| Campo | Valor |
|---|---|
| Sistema | Financy, folha de pagamento em Python |
| Versão descrita | ramo `a3/sqlite`, commit `08acd4b` |
| Responsável pelo artefato | João Vitor Rosiak de O. Baltezan (desenvolvimento) |
| Equipe | João Vitor Rosiak de O. Baltezan, Mariana F. Hammel da Silva, Iago Ferst Tubiana, Ana Clara S. F. Gomes |
| Público | Quem vai manter, estender ou implantar o sistema |
| Data de referência | 30/11/2026 (entrega em 01/12/2026) |

Os fatos deste manual foram conferidos no código do commit acima e na execução dos testes de 30/11/2026. Onde algo não foi medido, o texto diz "não medido".

## 1. Visão geral

O Financy cadastra colaboradores de três tipos (Padrão, Comissionado e Produção), calcula salário bruto, INSS, IRRF e salário líquido, e emite folha individual e resumo consolidado. Os dados ficam em um banco SQLite local (`financy.db`). Não há servidor externo, conta de usuário nem rede obrigatória.

O sistema oferece três formas de uso sobre o mesmo domínio:

| Interface | Arquivo | Como abre | Papel |
|---|---|---|---|
| Web NiceGUI | `interface.py` | `python interface.py`, porta 8080 | Principal. É a que os scripts de execução abrem |
| API REST Flask e página `index.html` | `app.py` | `python app.py`, porta 5000 | Secundária. Serve a API JSON e uma página simples |
| Menu de terminal | `folhadepagamento.py` | `python folhadepagamento.py` | Uso sem navegador |

## 2. Arquitetura

### 2.1 Camadas

| Camada | Onde está | Responsabilidade |
|---|---|---|
| Domínio | `folhadepagamento.py`: `Colaborador` e subclasses, `validar_nao_negativo`, `ValidacaoError` | Regras de negócio RN001 a RN008, cálculo de bruto, INSS, IRRF e líquido |
| Persistência | `folhadepagamento.py`: `SistemaFolha`, `ESQUEMA`, `colaborador_de_registro` | Gravar e ler do SQLite, garantir matrícula única, migrar o JSON antigo |
| Interface NiceGUI | `interface.py` | Telas web, validação de campo na hora, arredondamento em centavos para exibição |
| API Flask | `app.py` e `index.html` | Rotas JSON em `/api/colaboradores` e página de apoio |
| Terminal | `folhadepagamento.py`: `menu`, `ler_float`, `ler_int` | Menu interativo com as mesmas operações |

As três interfaces importam o domínio e a persistência de `folhadepagamento.py`. Os descontos e o líquido vêm sempre do domínio. A exceção é a exibição na interface NiceGUI: `proventos_do` decompõe o bruto em itens do holerite e `centavos` arredonda cada valor. O total dos proventos deve coincidir com `calcular_salario_bruto`. Não existe teste dedicado a `proventos_do`. A linha 124 de `interface.py`, que monta o provento de produção, aparece como não coberta em `cobertura.txt`: o holerite de colaborador por produção não é exercitado pelos testes. A coincidência com o bruto do domínio não foi medida para esse tipo.

### 2.2 Diagrama

```mermaid
flowchart TD
    subgraph Interfaces
        NG["interface.py<br/>NiceGUI, porta 8080"]
        FL["app.py + index.html<br/>Flask, porta 5000"]
        CLI["menu() em folhadepagamento.py<br/>terminal"]
    end
    subgraph Dominio["Domínio (folhadepagamento.py)"]
        COL["Colaborador (abstrata)"]
        PAD["ColaboradorPadrao"]
        COM["ColaboradorComissionado"]
        PRO["ColaboradorProducao"]
        VAL["validar_nao_negativo / ValidacaoError"]
        COL --> PAD
        COL --> COM
        COL --> PRO
    end
    subgraph Persistencia["Persistência (folhadepagamento.py)"]
        SIS["SistemaFolha<br/>cache em dict + SQLite"]
        REC["colaborador_de_registro"]
    end
    DB[("financy.db<br/>tabela colaboradores")]
    JSON[("colaboradores.json<br/>versão anterior, importado uma vez")]

    NG --> SIS
    FL --> SIS
    CLI --> SIS
    NG --> Dominio
    FL --> Dominio
    CLI --> Dominio
    SIS --> REC
    REC --> Dominio
    SIS <--> DB
    JSON -. importar_json .-> SIS
```

### 2.3 Decisões de projeto

| Decisão | Motivo | Onde |
|---|---|---|
| Classe abstrata `Colaborador` com `calcular_salario_bruto` e `to_dict` abstratos | RNF004: novo tipo sem alterar o cálculo de INSS, IRRF e líquido, que ficam na base | `folhadepagamento.py`, classe `Colaborador` |
| Regras repetidas no banco com `CHECK` | Um `INSERT` feito fora do sistema também não grava dado inválido (RNF003) | constante `ESQUEMA` |
| Cache em memória (`SistemaFolha.colaboradores`) e gravação imediata no banco | Leitura rápida; cada `cadastrar`, `alterar` e `excluir` grava na hora | `SistemaFolha` |
| `ValidacaoError` única para toda violação de regra | As três interfaces tratam o mesmo erro e mostram a mensagem com o código da regra (RN001 etc.) | `folhadepagamento.py` |
| Conexão aberta e fechada a cada operação (`_conectar` devolve `closing(conexao)`) | Sem conexão longa nem trava do arquivo entre operações | `SistemaFolha._conectar` |

## 3. Modelo de dados

### 3.1 Tabela `colaboradores`

Uma única tabela. O mesmo texto está em `06_Banco_Dados/criar_banco.sql` e na constante `ESQUEMA`. O sistema executa `CREATE TABLE IF NOT EXISTS` ao abrir o banco (`SistemaFolha.carregar_dados`).

| Coluna | Tipo SQLite | Restrição | Regra | Usada por |
|---|---|---|---|---|
| `matricula` | TEXT | `PRIMARY KEY` | RN001: matrícula única | todos |
| `tipo` | TEXT | `NOT NULL`, `CHECK (tipo IN ('Padrao', 'Comissionado', 'Producao'))` | tipo conhecido | todos |
| `nome` | TEXT | `NOT NULL`, `CHECK (length(trim(nome)) > 0)` | RN002: nome obrigatório | todos |
| `salario_base` | REAL | `NOT NULL DEFAULT 0`, `CHECK (salario_base >= 0)` | RN003 | todos |
| `vendas` | REAL | `CHECK (vendas >= 0)`, aceita NULL | RN004 | Comissionado |
| `comissao_pct` | REAL | `CHECK (comissao_pct >= 0)`, aceita NULL | RN005 | Comissionado |
| `qtd_produzida` | INTEGER | `CHECK (qtd_produzida >= 0)`, aceita NULL | RN006 | Produção |
| `valor_unidade` | REAL | `CHECK (valor_unidade >= 0)`, aceita NULL | RN007 | Produção |

As colunas específicas de um tipo ficam NULL nos outros tipos. O banco não obriga que as colunas de um tipo estejam preenchidas; quem garante isso é o domínio, ao montar o objeto.

### 3.2 Como a classe é reconstruída

`SistemaFolha.carregar_dados` lê `SELECT * FROM colaboradores ORDER BY rowid` e passa cada linha (`sqlite3.Row`) a `colaborador_de_registro(item)`. A função escolhe a classe pela coluna `tipo`:

| `tipo` | Classe criada | Campos lidos |
|---|---|---|
| `Padrao` | `ColaboradorPadrao` | matrícula, nome, salario_base |
| `Comissionado` | `ColaboradorComissionado` | mais vendas e comissao_pct |
| `Producao` | `ColaboradorProducao` | mais qtd_produzida e valor_unidade |
| outro | `ValidacaoError("Tipo de colaborador desconhecido: ...")` | |

Pontos que importam para a manutenção:

- Os construtores revalidam tudo. Um registro gravado por fora do sistema que passe pelo `CHECK` ainda é conferido na leitura pelas regras RN002 a RN007 (inclusive a recusa de NaN e infinito).
- Se uma linha falhar na reconstrução, `carregar_dados` captura `sqlite3.DatabaseError` ou `ValidacaoError`, imprime `[AVISO] Não foi possível carregar os registros do arquivo de banco de dados.` e para. As linhas lidas antes do erro ficam na memória; as seguintes não. Nenhum dado é apagado do arquivo.
- Para `Producao`, a função aceita registro sem a chave `salario_base` (JSON gravado antes da correção D01) e usa 0.
- A ordem de listagem é a de gravação (`ORDER BY rowid`). `alterar` faz `UPDATE`, então o colaborador mantém a posição (há teste: `test_alteracao_mantem_a_ordem_de_cadastro`).
- Gravação: `to_dict()` de cada classe devolve os campos; `SistemaFolha._valores` monta a tupla na ordem de `COLUNAS`, com `None` nas colunas que o tipo não tem.

### 3.3 Valores monetários

Os valores são `float` em Python e `REAL` no SQLite. O domínio calcula sem arredondar. O arredondamento para centavos (meio centavo para cima, `Decimal` com `ROUND_HALF_UP`) existe em `interface.py`, função `centavos`, aplicado por linha antes de somar. Assim o total exibido é igual à soma das linhas exibidas. A API e o menu de terminal mostram o valor do domínio sem esse arredondamento (o terminal formata com duas casas).

## 4. Estrutura do código

Pasta `05_Codigo_Fonte`.

### 4.1 `folhadepagamento.py` (domínio, persistência e terminal)

| Elemento | Tipo | Função |
|---|---|---|
| `ValidacaoError` | exceção | Toda violação de regra de negócio |
| `validar_nao_negativo(valor, mensagem_negativo)` | função | RN003 a RN007. Recusa NaN e infinito com a mesma regra do campo (correção D05) e valor negativo |
| `Colaborador` | classe abstrata | Valida nome (RN002), guarda `matricula` e `nome` (sem espaços nas pontas). Implementa `calcular_inss`, `calcular_irrf`, `calcular_salario_liquido` |
| `ColaboradorPadrao` | classe | RF002. Bruto igual ao salário base |
| `ColaboradorComissionado` | classe | RF003. Bruto = base + vendas × comissao_pct / 100 |
| `ColaboradorProducao` | classe | RF004. Bruto = base + qtd_produzida × valor_unidade |
| `colaborador_de_registro(item)` | função | Reconstrói o objeto a partir de linha do SQLite ou item do JSON antigo |
| `ESQUEMA`, `COLUNAS`, `PASTA`, `BANCO_PADRAO`, `JSON_ANTIGO` | constantes | DDL, ordem das colunas e caminhos. `BANCO_PADRAO` é `financy.db` ao lado do código |
| `SistemaFolha(arquivo_db, importar_json=None)` | classe | Gerenciador da folha. O padrão de `arquivo_db` é o texto `"financy.db"`, relativo à pasta de execução; as interfaces passam `BANCO_PADRAO` (caminho absoluto) |
| `SistemaFolha.cadastrar` | método | RF001 e RN001. Recusa matrícula repetida pelo cache e, de novo, pela `IntegrityError` do banco |
| `SistemaFolha.alterar` | método | RF009. A matrícula identifica o registro e não muda |
| `SistemaFolha.excluir` | método | RF009 |
| `SistemaFolha.consultar` | método | RF005. Devolve o objeto ou `None` |
| `SistemaFolha.gerar_folha_individual`, `emitir_resumo_folha` | métodos | RF006 a RF008. Imprimem no terminal |
| `SistemaFolha.carregar_dados` | método | Cria a tabela e restaura os registros (RNF003) |
| `SistemaFolha.importar_json` | método | Migração única do JSON antigo, ver seção 7.4 |
| `ler_float`, `ler_int` | funções | Repetem a pergunta até haver número válido (RNF002) |
| `menu()` | função | Menu de terminal com 8 operações e saída |

### 4.2 `interface.py` (NiceGUI)

Cria o `SistemaFolha` ao ser importado. Se a variável de ambiente `FINANCY_DADOS` existir, usa esse arquivo de banco e não migra o JSON (é o que os testes de tela usam). Senão, usa `BANCO_PADRAO` com `importar_json=JSON_ANTIGO`.

| Grupo | Elementos |
|---|---|
| Regras da tela (funções puras) | `brl`, `validar_matricula`, `validar_nome`, `validar_nao_negativo` (versão de campo, devolve texto de erro), `montar_colaborador`, `centavos`, `linha_da_tabela`, `resumo_da_folha`, `proventos_do`, `competencia` |
| Moldura | `moldura(titulo, rota)` (menu lateral, barra de título, alternância de tema, rodapé), `faixa_ferramentas` |
| Telas | `/` `tela_colaboradores`, `/novo` `tela_novo`, `/editar/{matricula}` `tela_editar`, `/folha` `tela_folha` (aceita `matricula` opcional), `/resumo` `tela_resumo` |
| Formulário | `formulario(editando)`, compartilhado entre cadastro e alteração, com prévia calculada pelo próprio domínio |
| Execução | `ui.run(title="Financy", language="pt-BR", dark=True, storage_secret=...)`, dentro do `if __name__ in {"__main__", "__mp_main__"}` |

### 4.3 `app.py` e `index.html` (Flask)

O `SistemaFolha` é criado ao importar o módulo, com migração do JSON.

| Rota | Método | Resposta |
|---|---|---|
| `/` | GET | Entrega `index.html` |
| `/api/colaboradores` | GET | Lista com `bruto`, `inss`, `irrf`, `liquido` de cada um |
| `/api/colaboradores/<matricula>` | GET | Um colaborador ou 404 |
| `/api/colaboradores` | POST | 201 em caso de sucesso; 400 para erro de regra, JSON ausente ou número inválido |
| `/api/colaboradores/<matricula>` | PUT | Altera (RF009). 404 se não existe, 400 para erro |
| `/api/colaboradores/<matricula>` | DELETE | Exclui ou 404 |

Funções: `serializar`, `montar_colaborador` (monta o tipo pedido e converte campos numéricos; `TypeError` e `ValueError` viram 400), `ler_json`. A página `index.html` monta a tabela com `createElement` e `textContent`. O único `innerHTML` restante (linha 133) apenas esvazia o corpo da tabela com texto fixo `""`; nenhum dado do usuário passa por ele (correção D06).

### 4.4 Testes e apoio

| Arquivo | Conteúdo | Testes |
|---|---|---|
| `test_folhadepagamento.py` | Domínio, persistência, migração, relatórios, menu, entradas, extensibilidade (RNF004) | 24 |
| `test_integracao.py` | API Flask com banco temporário e conferência do `index.html` | 12 |
| `test_interface.py` | Funções puras da interface | 9 |
| `test_telas.py` | Telas NiceGUI simuladas | 11 |
| `conftest.py` | Fixture automática `dados_temporarios` (banco em `tmp_path`, variável `FINANCY_DADOS`, plugin `nicegui.testing.user_plugin`) | |
| `pytest.ini` | `asyncio_mode = auto`, `main_file = interface.py`, `python_files = test_*.py` | |

Total: 56 testes.

## 5. Dependências

| Arquivo | Pacote | Versão exigida | Versão usada na execução de 30/11/2026 |
|---|---|---|---|
| `requirements.txt` | Flask | `>=3.0,<4.0` | 3.1.3 |
| `requirements.txt` | nicegui | `>=4.1,<5.0` | 4.1.0 |
| `requirements-dev.txt` | coverage | `>=7.0` | 7.17.5 |
| `requirements-dev.txt` | pytest | `>=8.0` | 9.2.0 |
| `requirements-dev.txt` | pytest-asyncio | `>=0.23` | 1.5.0 |

Outros requisitos:

| Item | Detalhe |
|---|---|
| Python | O `LEIAME.md` pede 3.11 ou mais novo. A execução registrada usou 3.14.7. Versão mínima real não medida |
| SQLite | Módulo `sqlite3` da biblioteca padrão. Nenhum pacote extra |
| Rede | A interface NiceGUI carrega as fontes IBM Plex do Google Fonts (`ui.add_head_html`). Sem rede, o navegador usa fonte substituta. Efeito visual não medido |
| Navegador | Navegador atual, para a interface web |

## 6. Build e deploy

O Financy não tem etapa de compilação. "Deploy" é execução local.

### 6.1 Execução recomendada

| Sistema | Comando | Resultado |
|---|---|---|
| Windows | duplo clique em `07_Executavel/executar.bat` | Interface em http://localhost:8080 |
| Linux e macOS | `sh 07_Executavel/executar.sh` | Interface em http://localhost:8080 |

Os dois scripts fazem o mesmo:

1. Entram em `05_Codigo_Fonte`.
2. Se `.venv` não existe, criam o ambiente virtual e rodam `pip install -r requirements.txt`.
3. Executam `interface.py` com o Python do ambiente virtual.

O `.bat` chama `python` e o `.sh` chama `python3` para criar o ambiente. Os scripts instalam só `requirements.txt`; as dependências de teste (`requirements-dev.txt`) não são instaladas por eles.

A pasta `.venv` não faz parte do repositório (está no `.gitignore`).

### 6.2 Execução manual

Dentro de `05_Codigo_Fonte`, com as dependências instaladas:

| Modo | Comando | Endereço |
|---|---|---|
| Interface web principal | `python interface.py` | http://localhost:8080 (porta padrão do NiceGUI; o código não a define) |
| API Flask | `python app.py` | http://127.0.0.1:5000 (porta padrão do Flask, com `debug=True`) |
| Terminal | `python folhadepagamento.py` | menu no terminal |

As três formas podem usar o mesmo `financy.db`, mas cada processo guarda uma cópia dos dados na memória. Ver a limitação L2.

### 6.3 Arquivos de dados

| Arquivo | Situação |
|---|---|
| `05_Codigo_Fonte/financy.db` | Criado na primeira abertura. Não versionado (`*.db` no `.gitignore`) |
| `05_Codigo_Fonte/colaboradores.json` | Versionado, com 3 colaboradores de exemplo. O `.gitignore` lista o nome, mas o arquivo já era rastreado pelo git |

Na primeira execução com banco vazio, os três colaboradores do JSON são importados para o `financy.db`.

## 7. Manutenção

### 7.1 Incluir um novo tipo de colaborador

O RNF004 pede incluir tipo sem mudar o cálculo de descontos. Passos, na ordem:

| Passo | Arquivo | O que fazer |
|---|---|---|
| 1 | `folhadepagamento.py` | Criar a classe herdando de `Colaborador`. Implementar `calcular_salario_bruto` e `to_dict` (com `"tipo": "NomeNovo"`). Validar os campos com `validar_nao_negativo` |
| 2 | `folhadepagamento.py` | Incluir o ramo em `colaborador_de_registro` |
| 3 | `folhadepagamento.py` | Incluir as novas colunas em `COLUNAS` e no `ESQUEMA`, e o novo valor em `CHECK (tipo IN ...)` |
| 4 | `06_Banco_Dados/criar_banco.sql` | Repetir a mudança do `ESQUEMA`. Os dois textos devem ficar iguais |
| 5 | `folhadepagamento.py` | Incluir as opções de cadastro e de alteração em `menu()` |
| 6 | `app.py` | Incluir o ramo em `montar_colaborador` |
| 7 | `interface.py` | Incluir o tipo em `TIPOS`, `montar_colaborador`, `proventos_do` e nos campos de `formulario` |
| 8 | `index.html` | Incluir o tipo no formulário da página, se ela for mantida |
| 9 | testes | Cobrir cálculo, validação, gravação, releitura e a rota da API. Modelo para o teste de herança dos descontos: `TestExtensibilidade::test_tipo_novo_herda_descontos_sem_alterar_os_existentes` em `test_folhadepagamento.py` |

Atenção: `CREATE TABLE IF NOT EXISTS` não altera uma tabela que já existe. Em um `financy.db` já criado, o `CHECK` antigo continua valendo e as novas colunas não aparecem. É preciso migrar o banco (seção 7.5) ou, em ambiente de teste, apagar o arquivo. Os passos 5 a 8 não são conferidos por nenhum mecanismo automático: o tipo novo só funciona onde alguém o incluiu.

### 7.2 Mudar uma alíquota

As alíquotas estão escritas no código, não em arquivo de configuração.

| O que mudar | Onde | Valor atual |
|---|---|---|
| Alíquota do INSS | `Colaborador.calcular_inss`, `folhadepagamento.py` linha 49 | `0.10` |
| Alíquota e limite do IRRF | `Colaborador.calcular_irrf`, `folhadepagamento.py` linha 54 | `0.075` e `2259.20` |
| Rótulos que repetem o número | `interface.py` linhas 414, 415 e 488 | "INSS (10%)", "IRRF (7,5%)", "10,00%" |

Depois da mudança, rodar os testes. Os valores esperados dos testes de domínio, de integração e de interface vão falhar e precisam ser recalculados e atualizados, junto com os casos de aceitação que citam valores. A alíquota hoje é uma constante espalhada em três pontos do código, não um parâmetro.

### 7.3 Backup e restauração do `financy.db`

O banco é um arquivo único em `05_Codigo_Fonte/financy.db`. Não há rotina automática de backup no sistema.

| Operação | Como |
|---|---|
| Backup | Fechar o sistema e copiar `financy.db` para outro local, com a data no nome |
| Backup com o sistema aberto | `sqlite3 financy.db ".backup copia.db"` (exige a ferramenta de linha de comando do SQLite) |
| Restauração | Fechar o sistema, substituir `financy.db` pela cópia e abrir de novo |
| Começar do zero | Fechar o sistema e apagar `financy.db`. Na próxima abertura o banco é recriado e o `colaboradores.json` é importado de novo |

Estas rotinas são procedimentos descritos. Não foram executadas nem cobertas por teste automático na A3.

### 7.4 Migração do JSON antigo

A versão anterior gravava em `colaboradores.json`. `SistemaFolha.importar_json` migra esse arquivo para o SQLite:

- O construtor a chama só quando recebe `importar_json` e o banco está vazio (`not self.colaboradores`). Por isso a migração acontece uma vez: depois que o banco tem registros, o JSON é ignorado.
- Cada item passa por `colaborador_de_registro` e, portanto, pelas mesmas validações do domínio. Produção sem `salario_base` vale 0.
- Se o arquivo não existe, devolve 0. Se está inválido (erro de leitura, JSON malformado, chave faltando ou dado que fere uma regra), imprime `[AVISO] Não foi possível importar o arquivo JSON da versão anterior.` e não importa nenhum registro.
- Os testes de tela (`FINANCY_DADOS`) não migram o JSON.
- O JSON não é apagado nem alterado.

Cobertura: `test_migra_json_antigo_uma_vez_e_producao_sem_salario_base_vale_zero` e `test_json_antigo_invalido_exibe_aviso_e_nao_importa`.

### 7.5 Alterar a estrutura da tabela

Não há ferramenta de migração de esquema. Para mudar colunas ou `CHECK`:

1. Fazer backup do `financy.db` (seção 7.3).
2. Criar a tabela nova com o esquema novo, copiar os dados com `INSERT INTO ... SELECT`, apagar a antiga e renomear a nova (o SQLite não altera `CHECK` com `ALTER TABLE`).
3. Atualizar `ESQUEMA`, `COLUNAS` e `06_Banco_Dados/criar_banco.sql` juntos.
4. Rodar os testes.

Procedimento descrito, não executado na A3.

### 7.6 Armadilhas já encontradas

| Item | Lição para quem mantém |
|---|---|
| D05: NaN e infinito passavam pela validação | `valor < 0` é falso para NaN. Toda validação numérica deve passar por `validar_nao_negativo`, que testa `math.isfinite` antes |
| D06: `index.html` usava `innerHTML` com nome e matrícula | Dado digitado pelo usuário entra na página só por `textContent`. O teste atual confere o texto do HTML servido; não executa a página em navegador |
| Teste e banco real | `conftest.py` redireciona os testes de tela para banco temporário, e `test_folhadepagamento.py` e `test_integracao.py` usam arquivos temporários. Teste novo que crie `SistemaFolha()` sem argumento grava `financy.db` na pasta de execução |

O histórico de defeitos (D01 a D06) está em `10_Qualidade/Registro-de-Defeitos.md`.

## 8. Testes

### 8.1 Como rodar

Dentro de `05_Codigo_Fonte`:

```
pip install -r requirements.txt -r requirements-dev.txt
python -m pytest
python -m coverage run --branch --source=folhadepagamento,app,interface -m pytest
python -m coverage report -m
```

Em máquina compartilhada, rode uma suíte por vez. Os testes de tela abrem a aplicação NiceGUI simulada e são os mais pesados.

### 8.2 Resultado medido em 30/11/2026

| Medida | Valor |
|---|---|
| Testes aprovados | 56 de 56, mais 27 subtestes aprovados, em 7,10 s |
| Ambiente | Python 3.14.7, pytest 9.2.0, pytest-asyncio 1.5.0, Windows |
| Cobertura total (linhas e ramos) | 97% (647 instruções, 15 não cobertas; 138 ramos, 8 parciais) |

| Módulo | Cobertura | Itens não cobertos |
|---|---|---|
| `app.py` | 98% | linha 129 |
| `folhadepagamento.py` | 96% | 45, 63, 152, 210-211, 314, 322->321, 421, 444 |
| `interface.py` | 98% | 124, 220-221, 317->exit, 393-395 |

Cobertura de linha e ramo não prova ausência de defeito. Os testes de `test_telas.py` simulam a tela; não foram medidos em navegador real.

### 8.3 Controles negativos das correções D05 e D06

Foi quebrada de propósito a correção, observado o teste falhar e depois restaurado o código:

| Defeito | Correção quebrada | Resultado |
|---|---|---|
| D05 | Remoção da checagem de valor não finito | 9 testes ficaram vermelhos |
| D06 | Volta do `innerHTML` em `index.html` | 1 teste ficou vermelho |

## 9. Limitações conhecidas

| Id | Limitação | Evidência | Efeito |
|---|---|---|---|
| L1 | Sem autenticação nem controle de acesso, na interface web e na API | Nenhuma rota ou tela exige login | Quem alcançar a porta lê e altera a folha. Uso previsto: máquina local |
| L2 | Cache em memória por processo. Dois processos abertos ao mesmo tempo (por exemplo interface web e terminal) não veem o cadastro um do outro até reiniciar | `SistemaFolha.colaboradores` é carregado em `__init__`. Não medido em teste | Matrícula repetida é barrada pelo banco (`IntegrityError` vira RN001), mas as listas ficam defasadas |
| L3 | Valores monetários em `float` e `REAL`, sem tipo decimal exato | `folhadepagamento.py` e `ESQUEMA` | Fração de centavo no domínio. A interface arredonda por linha; API e terminal não |
| L4 | Alíquotas e limite do IRRF fixos no código | Seção 7.2 | Mudança exige alterar código e testes |
| L5 | Cálculo simplificado: INSS 10% sobre o bruto e IRRF de 7,5% sobre toda a base (bruto menos INSS) quando a base passa de R$ 2.259,20. Sem faixas progressivas, deduções, FGTS, férias ou 13º | `calcular_inss` e `calcular_irrf` (docstrings: "para fins acadêmicos") | Não serve para folha real |
| L6 | O texto "7,50% sobre o excedente da base" na tela de folha individual não descreve o cálculo do domínio, que aplica 7,5% sobre a base inteira | `interface.py` linha 488 contra `folhadepagamento.py` linha 54. O valor exibido vem do domínio; só o rótulo diverge | Rótulo enganoso. Corrigir o texto ou, se a intenção for cobrar só sobre o excedente, mudar a regra e a ERS |
| L7 | Sem histórico por competência: o sistema guarda a situação atual do colaborador. A tela mostra o mês da data do computador | `competencia()` em `interface.py` | Não há folhas de meses anteriores nem fechamento |
| L8 | Sem migração de esquema. `CREATE TABLE IF NOT EXISTS` não atualiza banco existente | `ESQUEMA`, seção 7.5 | Mudança de tabela exige procedimento manual |
| L9 | Falha de leitura de uma linha interrompe o carregamento das seguintes e o aviso sai só no terminal | `carregar_dados` | Com banco adulterado, parte da folha pode não aparecer, sem aviso na tela web |
| L10 | A API converte `qtd_produzida` com `int(...)`: um número com decimais (por exemplo 2.5) é truncado sem erro | `app.py`, `montar_colaborador`. Comportamento da função `int` do Python (`int(2.5)` dá 2); a rota não foi testada com esse valor | Quantidade pode ser gravada diferente da enviada |
| L11 | `app.py` inicia com `debug=True` e sem servidor de produção | `app.run(debug=True)` | Aceitável em desenvolvimento local; inadequado fora dele |
| L12 | `storage_secret` do NiceGUI é um texto fixo no código | `ui.run(... storage_secret="financy-gqs" ...)` | Guarda só a preferência de tema; trocar por variável de ambiente se a aplicação for exposta |
| L13 | Fontes da interface vêm do Google Fonts | `ui.add_head_html` em `interface.py` | Sem internet a tipografia muda |
| L14 | Sem exportação de relatório (PDF ou planilha). A tela de folha tem botão Imprimir do navegador | `window.print()` em `tela_folha` | Relatório sai pela impressão do navegador |
| L15 | Testes de tela não rodam em navegador real; os 98% de `interface.py` vêm da simulação | `test_telas.py` com `nicegui.testing.user_plugin` | Falha visual ou de layout não é detectada |
| L16 | Versão mínima do Python não medida | Seção 5 | Documentado 3.11; testado só em 3.14.7 |

## 10. Referências no repositório

| Documento | Caminho |
|---|---|
| README | `README.md` |
| Como executar | `07_Executavel/LEIAME.md` |
| Criação do banco | `06_Banco_Dados/criar_banco.sql` |
| Relatório de execução e cobertura | `04_Testes/Relatorio-de-Execucao-e-Cobertura.md` |
| Registro de defeitos | `10_Qualidade/Registro-de-Defeitos.md` |
| Relatório final de qualidade | `10_Qualidade/Relatorio-Final-de-Qualidade.md` |
| Testes de aceitação | `09_Homologacao/Testes-de-Aceitacao.md` |
