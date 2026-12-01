# Relatório de Revisão Técnica

**Projeto:** Financy, Sistema de Folha de Pagamento
**Disciplina:** Garantia da Qualidade de Software, A3
**Artefato:** 16, Relatório de Revisão Técnica (dona: Mariana). Cumpre também a ata da revisão técnica (issue #25).
**Versão revisada:** PR #31, ramo `folha-de-pagamento`, commit `73b2f6f`
**Versão final:** ramo `a3/sqlite`, commit `08acd4b` (30/11/2026)
**Data deste relatório:** 30/11/2026

## 1. Identificação da revisão

| Campo | Valor |
|---|---|
| Projeto | Financy, folha de pagamento em Python |
| Objeto revisado | Código, testes e relatório de qualidade do PR #31 (autor: Iago, 20/11 a 25/11/2026) |
| Referência | ERS v1.1 da A1 (RF001 a RF010, RN001 a RN008, RNF001 a RNF004) |
| Método | Leitura do código, execução dos testes, conferência contra a ERS, testes adicionais da API |
| Datas | Prevista na issue #25 e no enunciado: 22/11/2026 (prazo interno 14h). Efetiva, pelo histórico do Git: 25/11 (relatório do PR #31), 26/11 (correções), 30/11 (D05 e D06) |
| Reunião presencial | Não há registro de data nem de pauta no repositório. A issue #25 está aberta e sem comentários. A ata abaixo reconstrói a revisão pelo histórico de commits e pull requests |

### Participantes

| Pessoa | Papel no projeto | Papel nesta revisão |
|---|---|---|
| João Vitor Rosiak de O. Baltezan | Desenvolvimento | Autor dos commits de correção (26/11 e 30/11): código, testes, SQLite |
| Mariana F. Hammel da Silva | Requisitos, UML, escrita | Dona deste relatório |
| Iago Ferst Tubiana | Gestão e qualidade | Autor do código do PR #31 e do relatório de qualidade (conta `IFTnomai`); dono da ata (issue #25) |
| Ana Clara S. F. Gomes | Testes de aceitação, homologação, apresentação | Participação na revisão não registrada no repositório |

Presença em reunião: não registrada. Campo a preencher pelo grupo: ______________________

## 2. Linha do tempo medida

| Data | Evento | Commit ou PR |
|---|---|---|
| 20/11/2026 | Iago implementa domínio, API Flask, `index.html` e 16 testes (JSON como persistência) | PR #31, commits `2d1174a` a `a5f4f8a` |
| 25/11/2026 | Iago publica o relatório de qualidade: "0 defeitos", 16 de 16 testes | `73b2f6f` |
| 26/11/2026 00:08 | Relatórios corrigidos contra a ERS v1.1; Registro de Defeitos aberto com D01 a D04 | PR #32, `f54413b` |
| 26/11/2026 00:47 | D01, D02 e D04 corrigidos; testes de integração da API | PR #33, `4c22054` |
| 26/11/2026 01:58 | Interface NiceGUI, testes de tela, scripts de execução | PR #33, `703e717`, `c9b2b7e` |
| 26/11/2026 15:02 | Persistência em SQLite (D03) | PR #34, `6562bc8`, `9bfcb09` |
| 26/11/2026 15:09 a 15:21 | Ajuste visual da interface | PR #34, `e103bff`, `2ec9e83` |
| 30/11/2026 17:39 | D05 e D06 corrigidos | PR #34, `f230674` |
| 30/11/2026 | RNF004 ganha teste: tipo novo herda os descontos (horário não medido) | `08acd4b` |

Observação: a revisão do PR #31 não deixou comentários nem aprovação no GitHub (`reviews` e `comments` vazios, medido em 30/11). O registro dela é o Registro de Defeitos e os commits de correção. Os quatro PRs foram mesclados no ramo `main` em 30/11, entre 17:57 e 17:58 (medido com `gh pr list --state merged` em 01/12).

## 3. Não conformidades

Cada item compara o que a ERS v1.1 e a A1 pedem com o que o PR #31 entregava.

| ID | Não conformidade | Requisito | Evidência no PR #31 (`73b2f6f`) | Severidade |
|---|---|---|---|---|
| NC-01 | Colaborador por produção sem salário base: bruto igual a quantidade vezes valor | RF004, RF006, RN008 | O teste de produção esperava 1.800 (120 x 15). A regra da A1 é base + quantidade x valor | Alta |
| NC-02 | Alteração de cadastro inexistente | RF009 | Havia só cadastro e exclusão no domínio, no menu e na API (`app.py` tinha `GET`, `POST` e `DELETE`) | Alta |
| NC-03 | Persistência em arquivo JSON; a arquitetura da A1 prevê SQLite | RNF003 | `salvar_dados` e `carregar_dados` gravavam `colaboradores.json` | Média |
| NC-04 | Teste afirmava o valor errado | RF004 | `assertEqual(..., 1800)` em `test_folhadepagamento.py`. O teste passava porque confirmava o defeito | Alta |
| NC-05 | API REST sem nenhum teste | RF001, RF005, RF007 | O relatório do PR #31 cita 4 chamadas HTTP de fumaça e 14 cenários de aceitação via API, mas o repositório não tinha arquivo de teste da API (`git ls-tree 73b2f6f`). Cobertura da API: 0% (coluna "PR #31" da tabela de indicadores do `Relatorio-Final-de-Qualidade.md`) | Alta |
| NC-06 | Relatório de qualidade afirmava "nenhum defeito" e não media cobertura | Plano de Garantia da Qualidade | Texto do relatório: "Não foram encontrados defeitos". O mesmo relatório apresenta 99% de cobertura só para `folhadepagamento.py` e declara "Cobertura percentual instrumentada: Não medida"; `app.py` ficou fora da medição | Alta |
| NC-07 | Rastreabilidade com numeração de requisitos divergente da ERS | ERS v1.1 | O relatório contava 21 requisitos (9 RF), listava RF006 e RF007 ambos como "folha individual", tratava RF009 como exclusão e omitia RF010. A ERS v1.1 tem 10 RF | Média |

## 4. Problemas encontrados

Os problemas abaixo são os defeitos do Registro de Defeitos. D01 a D04 vieram da revisão do PR #31. D05 e D06 foram encontrados pelo grupo na A3 (no Google Doc como DEF-001 e DEF-002); a suíte original não os cobria.

| ID | Descrição | Origem | Severidade | Situação em 30/11 |
|---|---|---|---|---|
| D01 | Produção sem salário base | NC-01 | Alta | Fechado |
| D02 | Alteração de cadastro inexistente | NC-02 | Alta | Fechado |
| D03 | Persistência em JSON no lugar de SQLite | NC-03 | Média | Fechado |
| D04 | Teste de produção esperava 1.800 | NC-04 | Alta | Fechado |
| D05 | Valores não finitos (NaN e Infinity) aceitos como salário, vendas, comissão, quantidade e valor por unidade. A validação `valor < 0` deixava NaN passar, e Infinity chegava ao banco (comentário no código, `folhadepagamento.py` linha 19). Medido em 30/11 no commit anterior ao conserto (`f230674^`, SQLite): NaN no salário devolveu 400 com a mensagem de matrícula repetida (RN001) no primeiro cadastro, com o banco vazio; Infinity devolveu 201, foi gravado e a listagem mostrou bruto Infinity e líquido NaN | Teste adicional da API (DEF-001 do Google Doc) | Alta | Fechado em `f230674` |
| D06 | `index.html` inseria nome e matrícula com `innerHTML`, o que permitia executar script a partir de um nome com `<img onerror>` (comentário em `test_integracao.py` linha 44) | Teste adicional da API e da página (DEF-002 do Google Doc) | Alta | Fechado em `f230674` |

Total: 6 defeitos encontrados, 6 corrigidos, 0 abertos (código `08acd4b`).

Lacuna de documentação, fechada em 30/11: `Registro-de-Defeitos.md` (D01 a D06), `Relatorio-Final-de-Qualidade.md`, `Relatorio-de-Execucao-e-Cobertura.md` e `Testes-de-Aceitacao.md` (20 cenários) foram atualizados para o estado de `08acd4b`. Ver seção 7.

## 5. Correções realizadas

Nenhuma atribuição de responsável ficou registrada na issue #25 (0 comentários). A coluna Responsável traz o autor do commit.

| ID | Correção | Onde | Responsável (autor do commit) | Commit | Verificação |
|---|---|---|---|---|---|
| NC-01 / D01 | `ColaboradorProducao` recebe e valida o salário base. Bruto = base + quantidade x valor. Menu, API, interface e dados atualizados. Registro antigo sem o campo carrega com 0 | `folhadepagamento.py`, `app.py` | João | `4c22054` | CT018 (R01, Carla Dias) dá bruto 6.500, INSS 650, IRRF 438,75 e líquido 5.411,25 (A1, linha 695 do texto). Controle negativo: 4 testes vermelhos (Registro de Defeitos) |
| NC-02 / D02 | `SistemaFolha.alterar`, opção 8 do menu, `PUT /api/colaboradores/<matrícula>`, tela de edição | `folhadepagamento.py`, `app.py`, `interface.py` | João | `4c22054`, `703e717` | P01 alterado de 3.000 para 3.500 dá líquido 2.913,75 (caso do repositório, não é CT da A1: o texto da A1 não contém esse valor). Controle negativo: 4 testes vermelhos (Registro de Defeitos) |
| NC-03 / D03 | Banco SQLite `financy.db`, tabela `colaboradores` com restrições das regras de negócio, importação única do JSON antigo, consultas parametrizadas | `folhadepagamento.py`, `06_Banco_Dados/criar_banco.sql` | João | `6562bc8`, `9bfcb09` | Controles negativos do registro: sem as restrições, reimportando sempre, alterando com REPLACE e cadastrando só em memória, os testes ficam vermelhos |
| NC-04 / D04 | Teste de produção passa a conferir o CT018 (R01) completo (bruto, INSS, IRRF, líquido) | `test_folhadepagamento.py` | João | `4c22054` | Fica vermelho quando o salário base sai do cálculo (Registro de Defeitos) |
| NC-05 | Testes de integração da API, depois testes de regras e de telas da interface | `test_integracao.py`, `test_interface.py`, `test_telas.py` | João | `4c22054`, `703e717` | Cobertura da API: 98% (`cobertura-2026-11-30.txt`) |
| NC-06 | Relatórios reescritos com números medidos: defeitos abertos, testes, cobertura de linhas e ramos | `10_Qualidade/`, `09_Homologacao/`, `04_Testes/` | João | `f54413b`, `703e717` | Comandos de execução e evidências em `04_Testes/evidencias/` |
| NC-07 | Matriz de rastreabilidade refeita sobre a ERS v1.1 (RF001 a RF010) | `Relatorio-Final-de-Qualidade.md` | João | `f54413b`, `703e717` | Lista de requisitos conferida contra a ERS v1.1 |
| D05 | Função `validar_nao_negativo` usa `math.isfinite` antes de comparar. Valor não finito é recusado com a regra do campo (RN003 a RN007) e a mensagem "o valor informado precisa ser um número válido" | `folhadepagamento.py` | João | `f230674` | Testes de domínio e de API no mesmo commit. Controle negativo: quebrar o conserto deixou 9 testes vermelhos |
| D06 | A página cria as células com `textContent` e `addEventListener`, sem `innerHTML` nos dados do usuário. A matrícula na URL de exclusão passa por `encodeURIComponent` | `index.html` | João | `f230674` | Teste de integração confere que `tr.innerHTML` não existe na página. Controle negativo: quebrar o conserto deixou 1 teste vermelho |

Os números dos controles negativos de D05 e D06 vêm do relato do desenvolvedor sobre o commit `f230674`; esta revisão não os refez.

Estado dos testes na versão final (execução de 30/11/2026, `04_Testes/evidencias/execucao-2026-11-30.txt`):

| Arquivo | Tipo | Testes aprovados |
|---|---|---:|
| `test_folhadepagamento.py` | Unitário | 24 |
| `test_integracao.py` | Integração da API | 12 |
| `test_interface.py` | Regras da interface | 9 |
| `test_telas.py` | Telas com usuário simulado | 11 |
| **Total** | | **56** (mais 27 subtestes), 0 falhas |

Cobertura de linhas e ramos (`04_Testes/evidencias/cobertura-2026-11-30.txt`): 97% no total. `folhadepagamento.py` 96%, `app.py` 98%, `interface.py` 98%. Meta do plano: 80%.

## 6. Lições aprendidas

| Lição | O que aconteceu | O que o grupo faz a partir daqui |
|---|---|---|
| Teste que confirma o defeito é pior que ausência de teste | O teste de produção passava com 1.800 porque repetia o erro do código (NC-04) | Valor esperado vem da ERS ou do caso de teste da A1 (CT018), não do que o código devolve |
| Relatório de qualidade só afirma o que mediu | "0 defeitos" foi escrito sem medir cobertura e sem testar a API (NC-05, NC-06) | Todo número do relatório leva comando e evidência. O que não foi medido entra como "não medido" |
| Revisar contra a especificação, não contra o código | O código era coerente com o próprio teste, mas divergia da ERS (RF004, RF009, RNF003) | A revisão começa pela matriz de requisitos da ERS v1.1 |
| Teste de defeito precisa ficar vermelho sem o conserto | Cada correção veio com um controle negativo: quebrar o conserto e ver os testes falharem | Manter a prática. Teste que não falha com o defeito presente não conta como evidência |
| Validar entrada inclui o que não é número comum | A comparação `valor < 0` não vê NaN e deixa Infinity passar (D05) | Validação de número checa `isfinite` antes de checar faixa |
| Dado do usuário nunca vira HTML | Nome e matrícula entravam em `innerHTML` (D06) | Inserir como texto (`textContent`) por padrão |
| Regra de negócio também no banco | A tabela SQLite repete RN001 (chave primária) e RN002 a RN007 (`CHECK`), e um caminho que fure o domínio ainda é barrado | Manter a regra nas duas camadas |
| Documento versionado envelhece no mesmo dia | Os relatórios do repositório já estão atrás do código final (seção 4) | Regerar testes e cobertura no fechamento e antes de cada entrega |
| Rastreabilidade com a numeração da ERS | A matriz do PR #31 repetia RF006 e RF007 e omitia RF010 | Usar a lista de IDs da ERS como fonte única |

## 7. Pendências e verificações do texto do grupo

### 7.1 Pendências da entrega

| Item | Situação | Responsável (preencher) |
|---|---|---|
| Incluir D05 e D06 em `Registro-de-Defeitos.md` | Feito em 30/11: o arquivo lista D01 a D06 | ______________ |
| Atualizar `Relatorio-Final-de-Qualidade.md` para 56 testes, 27 subtestes, 97% e 6 defeitos | Feito em 30/11 | ______________ |
| Atualizar `Relatorio-de-Execucao-e-Cobertura.md` para a execução de 30/11 | Feito em 30/11 | ______________ |
| Acrescentar cenários de aceitação para D05 e D06 | Feito em 30/11: TA-19 e TA-20 | ______________ |
| Fechar a issue #25 com link para este relatório | Pendente | ______________ |
| Mesclar os PRs #31 a #34 | Feito em 30/11: os quatro estão mesclados no `main` | ______________ |

### 7.2 Itens do texto do Google Doc que não existem no repositório

O texto do grupo para a seção 6.8 descreve uma versão que não é a entregue. Conferência no ramo `a3/sqlite`, commit `f230674`:

| Citação do texto | Resultado da conferência | Texto correto para a entrega |
|---|---|---|
| `repositorio.py` e `RepositorioSQLite` | Nenhum dos dois existe. A persistência está na classe `SistemaFolha`, em `folhadepagamento.py`, com `sqlite3` direto | "Persistência em SQLite dentro de `folhadepagamento.py`" |
| `dominio.py` | Não existe. As classes de domínio estão em `folhadepagamento.py` | Citar `folhadepagamento.py` |
| `schema.sql` e `folha_pagamento.db` | Não existem. O script é `06_Banco_Dados/criar_banco.sql` e o banco é `financy.db` | Citar `criar_banco.sql` e `financy.db` |
| `config.py` | Não existe | Não citar `config.py` |
| `ruff` | Não está em nenhum arquivo de requisitos do repositório | Não citar análise estática com ruff |
| `pytest-cov`, `Flask-CORS`, versões fixas | `requirements-dev.txt` tem `coverage`, `pytest` e `pytest-asyncio`. `requirements.txt` tem `Flask` e `nicegui` | Usar os pacotes reais |
| "pytest com `tmp_path`" | Existe, em uma fixture: `conftest.py` linha 9 (`dados_temporarios(tmp_path, monkeypatch)`) cria um `financy.db` temporário por teste | Pode ser mantido, citando `conftest.py` |
| "21 casos de teste" e `CT021` (RNF004) | `CT021` não aparece em nenhum arquivo de texto do repositório. O documento A1 em texto tem CT001 a CT020. O `Registro-de-Defeitos.md` cita CT001 a CT024. O PDF do plano de testes não foi lido nesta revisão | Informar "não medido" para a contagem de CT, ou conferir no PDF antes de citar |
| Produção com `salario_base IS NULL` na tabela | Na tabela real: `salario_base REAL NOT NULL DEFAULT 0 CHECK (salario_base >= 0)`. Produção tem salário base | Usar o script real |
| "16 testes", "persistência JSON", "cobertura 99%", "0 defeitos" | Valem para o PR #31 e não para a versão final | Usar os números da seção 5 |
| Causas da A1 (arquitetura acoplada, PGQ sem parâmetro objetivo, artefatos em um único PDF) | Não medido, com uma exceção: no texto da A1 v1.1, a coluna de requisito dos CT001 a CT020 só cita RNF003 (CT020); RNF001, RNF002 e RNF004 não aparecem em CT. O resto não foi conferido; é sobre a A1, não sobre o código | Manter só se o grupo confirmar com a ERS e o PGQ |

## 8. Conclusão

A revisão do PR #31 encontrou 4 defeitos e 3 problemas de processo (relatório sem medição, API sem teste, rastreabilidade fora da ERS). Todos foram corrigidos entre 26/11 e 30/11, e o grupo acrescentou 2 defeitos de validação e segurança (D05 e D06) na A3, também corrigidos. Na versão `08acd4b`: 56 testes aprovados, 27 subtestes, 0 falhas, 97% de cobertura de linhas e ramos, 6 defeitos encontrados e 6 corrigidos. Os relatórios versionados foram atualizados para esses números em 30/11/2026; falta a entrega de 01/12/2026.

## Assinaturas

| Nome | Assinatura | Data |
|---|---|---|
| João Vitor Rosiak de O. Baltezan | | |
| Mariana F. Hammel da Silva | | |
| Iago Ferst Tubiana | | |
| Ana Clara S. F. Gomes | | |
