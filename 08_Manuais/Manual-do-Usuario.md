# Financy: Manual do Usuário

Sistema de Folha de Pagamento. Trabalho Integrador de Garantia da Qualidade de Software (A3).

| Campo | Valor |
|---|---|
| Público | Gestor da folha de pagamento, sem conhecimento técnico |
| Versão do manual | 1.0, para o código do ramo `a3/sqlite` (commit 08acd4b) |
| Data | 01/12/2026 |
| Responsável pelo documento | Mariana F. Hammel da Silva |
| Equipe | João Vitor Rosiak de O. Baltezan, Mariana F. Hammel da Silva, Iago Ferst Tubiana, Ana Clara S. F. Gomes |

---

## 1. Introdução

### 1.1 Para que serve

O Financy cadastra colaboradores, calcula a remuneração de cada um e emite a folha individual e o resumo da folha. Todos os cálculos são feitos pelo sistema. O gestor só informa os dados do cadastro.

### 1.2 O que o sistema faz

| Função | Requisito | Onde fazer na interface web |
|---|---|---|
| Cadastrar colaborador padrão, comissionado ou por produção | RF001 a RF004 | Novo colaborador |
| Consultar e buscar colaboradores | RF005 | Colaboradores |
| Ver os valores da folha de cada colaborador | RF006, RF010 | Colaboradores |
| Emitir a folha individual (recibo) | RF007 | Folha individual |
| Emitir o resumo consolidado da folha | RF008 | Resumo da folha |
| Alterar e excluir cadastros | RF009 | Colaboradores (botões Alterar e Excluir) |

### 1.3 Categorias de colaborador

| Categoria | Como o salário bruto é calculado |
|---|---|
| Padrão | Salário base |
| Comissionado | Salário base + (total de vendas × comissão ÷ 100) |
| Produção | Salário base + (quantidade produzida × valor por unidade) |

### 1.4 Descontos

| Desconto | Regra |
|---|---|
| INSS | 10% do salário bruto |
| IRRF | 7,5% sobre (salário bruto menos INSS), somente quando essa base passa de R$ 2.259,20. Até esse valor, o IRRF é R$ 0,00 |
| Salário líquido | Bruto menos INSS menos IRRF |

Exemplo, conferido com a tela de Folha individual: a colaboradora R01 é da categoria Produção, com salário base de R$ 1.500,00 e 500 unidades a R$ 10,00. O bruto é R$ 6.500,00. O INSS é R$ 650,00. A base do IRRF é R$ 5.850,00, e o IRRF é R$ 438,75. O líquido é R$ 5.411,25.

Na interface web, cada valor é arredondado para centavos, com meio centavo para cima, e os totais somam os valores já arredondados.

### 1.5 Duas formas de usar

| Forma | Quando usar |
|---|---|
| Interface web (principal) | Uso diário. Abre no navegador, com menu lateral, tabelas e recibo para imprimir |
| Menu de terminal (alternativa) | Quando não houver navegador. Funciona por números e perguntas na janela de texto |

As duas formas gravam no mesmo banco de dados (`financy.db`). O que se cadastra em uma aparece na outra.

---

## 2. Instalação

### 2.1 O que é preciso

| Item | Detalhe |
|---|---|
| Sistema operacional | Windows, Linux ou macOS |
| Python | Instalado e acessível pelo comando `python` (Windows) ou `python3` (Linux e macOS). O `LEIAME.md` da pasta `07_Executavel` pede 3.11 ou mais novo. O `README.md` do repositório pede 3.12 ou mais novo. Use 3.12 ou mais novo para ficar de acordo com os dois |
| Navegador | Qualquer navegador atual, como Chrome ou Edge |
| Internet | Necessária na primeira execução, para baixar as dependências. As fontes da tela vêm de um serviço externo (Google Fonts). Sem internet, a tela abre com a fonte padrão do sistema |
| Dependências | `nicegui` (4.1 a 4.x) e `Flask` (3.x), instaladas pelo próprio script |

Versão mínima exata do Python: não medida. A tabela acima repete o que os dois documentos do repositório dizem. Os testes automatizados foram executados com Python 3.14.7 (saída de `pytest` de 30/11/2026).

### 2.2 Instalar e abrir

1. Copie ou descompacte a pasta do projeto no computador.
2. Abra a pasta `07_Executavel`.
3. Execute o script do seu sistema:

| Sistema | O que fazer | Resultado |
|---|---|---|
| Windows | Dar dois cliques em `executar.bat` | Abre o sistema em http://localhost:8080 |
| Linux ou macOS | No terminal, dentro de `07_Executavel`, digitar `sh executar.sh` | Abre o sistema em http://localhost:8080 |

Na primeira execução, o script cria um ambiente virtual em `05_Codigo_Fonte/.venv` e instala as dependências de `requirements.txt`. Isso leva alguns minutos. Nas execuções seguintes, o sistema abre direto.

4. Se o navegador não abrir sozinho, digite `http://localhost:8080` na barra de endereço.
5. Para encerrar, feche a janela do script ou pressione Ctrl+C nela.

### 2.3 Banco de dados

Não é preciso instalar banco de dados. O arquivo `05_Codigo_Fonte/financy.db` (SQLite) é criado na primeira execução, com a tabela `colaboradores`. O script `06_Banco_Dados/criar_banco.sql` tem o mesmo comando de criação, para quem quiser criar o banco à mão.

### 2.4 Dados de exemplo na primeira execução

A pasta `05_Codigo_Fonte` traz o arquivo `colaboradores.json`, com três colaboradores de exemplo (matrículas 1, 2 e 3: fabio, julio e johan, um de cada categoria). Quando o banco está vazio, o sistema importa esses três na abertura. Por isso, o primeiro acesso mostra essa lista, e não uma tela vazia. As capturas de tela deste manual usam outros dados de exemplo (sete colaboradores), por isso os nomes e valores das imagens não são os mesmos da primeira abertura.

Atenção: a importação não acontece só uma vez. Ela se repete toda vez que o sistema abre com o banco sem nenhum colaborador. Se você excluir todos os cadastros e abrir o sistema de novo, os três de exemplo voltam (medido em 30/11/2026, com cópia do domínio e um banco temporário). Para não ter os de exemplo, apague ou renomeie `colaboradores.json` antes de abrir o sistema.

---

## 3. Configuração

O sistema não pede configuração para funcionar. Os pontos abaixo servem para quem precisa conferir ou mudar algo.

| Item | Valor padrão | Como mudar |
|---|---|---|
| Endereço da interface web | http://localhost:8080 | Não há opção de tela. Exige mudar o código |
| Arquivo do banco | `05_Codigo_Fonte/financy.db` | Para usar outro arquivo, defina a variável de ambiente `FINANCY_DADOS` com o caminho do arquivo antes de executar `interface.py`. Essa variável existe no código e é usada pelos testes de tela. Seu uso no dia a dia não foi testado |
| Alíquotas (INSS 10%, IRRF 7,5%, limite de R$ 2.259,20) | Fixas no código | Não há tela de configuração |
| Competência exibida | Mês e ano da data do computador | Não é editável. Confira a data do computador |
| Tema | Escuro | Botão Tema, na barra superior. O sistema lembra a escolha para o navegador usado. Onde o arquivo dessa preferência fica gravado: não medido |
| Dados de exemplo e da versão anterior | `05_Codigo_Fonte/colaboradores.json` | Se o banco estiver sem colaboradores e esse arquivo existir, os colaboradores dele são importados na abertura, e isso se repete a cada abertura com o banco vazio (seção 2.4). Para desativar, renomeie o arquivo |

### Cópia de segurança

Copie o arquivo `05_Codigo_Fonte/financy.db` para outro local, com o sistema fechado. Para restaurar, coloque a cópia de volta no mesmo lugar, com o mesmo nome.

---

## 4. Operação do sistema (interface web)

### 4.1 Estrutura da tela

| Área | O que tem |
|---|---|
| Menu lateral (esquerda) | Nome Financy. Grupo Cadastros: Colaboradores, Novo colaborador. Grupo Folha: Folha individual, Resumo da folha. Rodapé: Equipe GQS |
| Barra de título (topo) | Nome da tela e botão Tema. Em janela estreita aparece também o botão Menu, que abre e fecha o menu lateral |
| Faixa de ferramentas | Busca, botões e seletores de cada tela |
| Barra de status (rodapé) | Quantidade de colaboradores, Competência (mês/ano) e "Banco de dados: SQLite" |

O item do menu da tela atual aparece destacado.

### 4.2 Tela Colaboradores

![Tela Colaboradores](prints/final-1-colaboradores.png)

Mostra todos os colaboradores cadastrados e os valores da folha de cada um.

| Elemento | Função |
|---|---|
| Campo "Buscar por nome ou matrícula" | Filtra a tabela enquanto se digita. O X limpa a busca. Se a busca também encontra texto de outras colunas (categoria, valores): não medido |
| Botão Novo colaborador | Abre a tela Novo colaborador |
| Colunas Matrícula, Nome, Categoria, Bruto, INSS, IRRF, Líquido | Matrícula, Nome, Categoria, Bruto e Líquido ordenam a tabela ao clicar no título |
| Botão Folha (na linha) | Abre a Folha individual daquele colaborador |
| Botão Alterar (na linha) | Abre o formulário de alteração |
| Botão Excluir (na linha) | Pede confirmação e exclui |
| Linha "Total (N)" no fim | Soma de Bruto, INSS, IRRF e Líquido dos colaboradores que aparecem na tabela. Com a busca ativa, soma só os filtrados |

Sem cadastros, a tabela mostra "Nenhum colaborador cadastrado."

### 4.3 Cadastrar um colaborador

![Tela Novo colaborador](prints/final-2-novo.png)

1. No menu, clique em Novo colaborador (ou no botão de mesmo nome na tela Colaboradores).
2. Em Identificação, preencha **Matrícula \*** e **Nome completo \***.
3. Em Categoria e remuneração, escolha a **Categoria**: Padrão, Comissionado ou Produção.
4. Preencha os campos da categoria:

| Categoria | Campos |
|---|---|
| Padrão | Salário base \* |
| Comissionado | Salário base \*, Total de vendas \*, Comissão \* (em %) |
| Produção | Salário base \*, Quantidade produzida \* (número inteiro, em un), Valor por unidade \* |

5. Confira a **Prévia da folha**, à direita. Ela mostra Salário bruto, INSS (10%), IRRF (7,5%) e Salário líquido, calculados pelo mesmo cálculo da folha. Antes de preencher, mostra "Preencha os valores para ver o cálculo."
6. Clique em **Cadastrar**. Aparece a mensagem "Colaborador cadastrado" e o sistema volta para a tela Colaboradores.
7. Para desistir, clique em **Cancelar**.

Campos com \* são obrigatórios. A matrícula é o código único do colaborador, por exemplo P01, C01 ou R01. Espaços sobrando no começo e no fim da matrícula, e espaços duplicados no nome, são ajustados ao sair do campo.

Se algum campo estiver errado, o botão Cadastrar não grava. O campo fica marcado em vermelho e aparece o aviso "Corrija os campos marcados em vermelho". As mensagens de cada campo estão na seção 7.

### 4.4 Alterar um cadastro

1. Na tela Colaboradores, clique em **Alterar** na linha do colaborador.
2. Corrija o nome ou os valores de remuneração. A matrícula e a categoria aparecem bloqueadas e não podem ser mudadas. Para trocar de categoria, exclua o cadastro e cadastre de novo.
3. Clique em **Salvar alteração**. Aparece "Cadastro alterado".

O título da tela é "Alterar colaborador" seguido da matrícula. Se a matrícula não existir, a tela mostra "Colaborador não encontrado."

### 4.5 Excluir um cadastro

1. Na tela Colaboradores, clique em **Excluir** na linha do colaborador.
2. Uma janela pergunta "Excluir Nome (matrícula)?" e avisa: "O registro sai da folha e não pode ser recuperado."
3. Clique em **Excluir** para confirmar, ou em **Cancelar** para desistir.
4. Após confirmar, aparece "Colaborador excluído".

A exclusão é definitiva. Se houver dúvida, faça a cópia de segurança antes (seção 3). Se você excluir todos os colaboradores, os três de exemplo do `colaboradores.json` voltam na próxima abertura (seção 2.4).

### 4.6 Consultar colaboradores

Use o campo de busca da tela Colaboradores. A busca vale para nome e matrícula. Para ver os dados completos de um colaborador, clique em **Folha** na linha dele.

---

## 5. Geração de relatórios

### 5.1 Folha individual (RF007)

![Tela Folha individual](prints/final-3-folha.png)

1. No menu, clique em Folha individual. Também é possível clicar em **Folha** na linha do colaborador, na tela Colaboradores.
2. No seletor **Colaborador**, escolha pela matrícula ou pelo nome. O campo aceita digitação para filtrar a lista.
3. O recibo aparece na tela, com o título "Recibo de pagamento de salário" e a competência.

| Parte do recibo | Conteúdo |
|---|---|
| Identificação | Matrícula, Nome, Categoria |
| Tabela | Descrição, Referência, Proventos, Descontos |
| Proventos | Salário base. Para Comissionado, "Comissão sobre vendas" com o percentual e o valor de vendas. Para Produção, "Produção" com a quantidade e o valor por unidade |
| Descontos | INSS (10,00%) e IRRF (7,50% sobre a base, quando ela passa de R$ 2.259,20) |
| Totais | Total de proventos e total de descontos |
| (=) Salário líquido | Valor a receber |

4. Para imprimir ou salvar em PDF, clique em **Imprimir**. O navegador abre a janela de impressão, onde também se pode escolher "Salvar como PDF".

Sem colaborador escolhido, a tela mostra "Escolha um colaborador para ver a folha."

### 5.2 Resumo da folha (RF008)

![Tela Resumo da folha](prints/final-4-resumo.png)

1. No menu, clique em Resumo da folha.
2. A tela mostra a Competência e uma tabela com as colunas Categoria, Colaboradores, Bruto, INSS, IRRF e Total líquido.
3. As linhas são Padrão, Comissionado e Produção, e no fim vem a linha **Total geral**, com a quantidade de colaboradores e os totais da folha.

Esta tela não tem botão de impressão. Para guardar o resumo, use a impressão do navegador (Ctrl+P).

### 5.3 Observações sobre os relatórios

- Os valores são calculados na hora, com os dados cadastrados. Alterar um cadastro muda o relatório imediatamente.
- A competência é sempre o mês e o ano da data do computador.
- Os relatórios da interface web e do terminal usam as mesmas regras de cálculo. O terminal mostra os valores com duas casas, sem arredondar cada linha antes de somar. Por isso, um total do terminal pode diferir em um centavo do total da interface web. Essa diferença não foi medida.

---

## 6. Menu de terminal (alternativa)

### 6.1 Abrir

Abra um terminal na pasta `05_Codigo_Fonte` e digite:

```
python folhadepagamento.py
```

Em Linux e macOS, use `python3`. Se as dependências foram instaladas pelo script de `07_Executavel`, use o Python do ambiente virtual: `.venv\Scripts\python folhadepagamento.py` (Windows) ou `.venv/bin/python folhadepagamento.py` (Linux e macOS). O menu de terminal não usa o NiceGUI e roda com o Python puro.

### 6.2 Opções do menu

O menu aparece com o título "=== SISTEMA DE FOLHA DE PAGAMENTO ===". Digite o número da opção e pressione Enter.

| Opção | Texto no menu | O que pergunta |
|---|---|---|
| 1 | Cadastrar Colaborador Padrao (RF002) | Matrícula, Nome, Salário Base (R$) |
| 2 | Cadastrar Colaborador Comissionado (RF003) | Matrícula, Nome, Salário Base (R$), Total de Vendas (R$), Percentual de Comissão (%) |
| 3 | Cadastrar Colaborador por Producao (RF004) | Matrícula, Nome, Salário Base (R$), Quantidade Produzida, Valor por Unidade (R$) |
| 4 | Consultar Colaborador (RF005) | Matrícula. Mostra "[ENCONTRADO]" com nome, tipo (aparece como ColaboradorPadrao, ColaboradorComissionado ou ColaboradorProducao) e bruto |
| 5 | Gerar Folha Individual (RF007) | Matrícula. Mostra o relatório individual |
| 6 | Emitir Resumo Consolidado da Folha (RF008) | Nada. Lista todos e mostra os totais |
| 7 | Excluir Colaborador (RF009) | Matrícula a remover. Não pede confirmação |
| 8 | Alterar Colaborador (RF009) | Matrícula, depois os novos dados |
| 0 | Sair | Encerra o programa |

Mensagens de resultado: "[SUCESSO] ..." quando deu certo, "[ERRO] ..." para erro de digitação e para colaborador inexistente nas opções 4, 5 e 8, e "[FALHA DE VALIDAÇÃO] ..." quando uma regra de negócio foi violada ou, na opção 7, quando a matrícula a excluir não existe ("[FALHA DE VALIDAÇÃO] Colaborador não encontrado."). Opção diferente das listadas mostra "Opção inválida!". A opção 6, sem nenhum colaborador, mostra "Nenhum colaborador cadastrado para gerar resumo."

### 6.3 Diferenças em relação à interface web

| Ponto | Terminal | Interface web |
|---|---|---|
| Excluir | Apaga na hora, sem confirmação | Pede confirmação |
| Alterar | Pede o nome e todos os valores de novo | Mostra os dados atuais para corrigir |
| Listar todos | Não há listagem direta. A opção 6 lista matrícula, nome, bruto e líquido | Tabela com busca e ordenação |
| Folha individual | Texto com Bruto, INSS, IRRF e Líquido | Recibo com proventos e descontos |
| Resumo | Lista de colaboradores e totais gerais | Totais por categoria e total geral |
| Prévia do cálculo | Não há | Mostrada no formulário |
| Matrícula em branco | Não é recusada (veja a seção 7.1) | Recusada: "Matrícula é obrigatória" |

### 6.4 Relatórios no terminal

A opção 5 imprime "RELATÓRIO DE FOLHA DE PAGAMENTO INDIVIDUAL", com Matrícula, Nome, Categoria (escrita Padrao, Comissionado ou Producao, sem acento), (+) Salário Bruto, (-) Desconto INSS, (-) Desconto IRRF e (=) Salário Líquido.

A opção 6 imprime "RELATÓRIO RESUMIDO E CONSOLIDADO DA FOLHA", com uma linha por colaborador (matrícula, nome, bruto, líquido) e, no fim, TOTAL GERAL DE COLABORADORES, TOTAL SALÁRIOS BRUTOS, TOTAL INSS RETIDO, TOTAL IRRF RETIDO e TOTAL GERAL DA FOLHA (LÍQ). Nomes com mais de 20 letras aparecem cortados no relatório.

---

## 7. Solução de problemas

### 7.1 Mensagens de validação (regras de negócio)

| Regra | Mensagem na interface web | Mensagem no terminal | Causa | O que fazer |
|---|---|---|---|---|
| RN001 | "RN001: essa matrícula já existe" | "RN001: Toda matrícula deverá ser única. A matrícula 'X' já existe." | Já há um colaborador com essa matrícula | Use outra matrícula. Para mudar os dados de quem já existe, use Alterar |
| Matrícula vazia | "Matrícula é obrigatória" | Sem mensagem. Medido: o domínio aceita matrícula só com espaços e grava o cadastro com matrícula em branco | Campo vazio | Preencha sempre a matrícula. No terminal, confira antes de teclar Enter |
| RN002 | "RN002: nome é obrigatório" | "RN002: O nome do colaborador é obrigatório." | Nome vazio ou só com espaços | Digite o nome completo |
| RN003 | "RN003: salário base não pode ser negativo" | "RN003: O salário base não pode ser negativo." | Valor menor que zero | Digite zero ou um valor positivo |
| RN004 | "RN004: total de vendas não pode ser negativo" | "RN004: O valor de vendas não pode ser negativo." | Comissionado com vendas negativas | Digite zero ou um valor positivo |
| RN005 | "RN005: comissão não pode ser negativo" | "RN005: O percentual de comissão não pode ser negativo." | Comissionado com percentual negativo | Digite zero ou um valor positivo |
| RN006 | "RN006: quantidade produzida não pode ser negativo" | "RN006: A quantidade produzida não pode ser negativa." | Produção com quantidade negativa | Digite zero ou um valor positivo |
| RN007 | "RN007: valor por unidade não pode ser negativo" | "RN007: O valor pago por unidade produzida não pode ser negativo." | Produção com valor por unidade negativo | Digite zero ou um valor positivo |
| RN008 | Sem mensagem de erro | Sem mensagem de erro | O cálculo do líquido é automático e não é editável | Nada a fazer. Confira a Prévia da folha |

No terminal, as mensagens aparecem depois de "[FALHA DE VALIDAÇÃO]". Na interface web, as mensagens de campo aparecem abaixo do campo, em vermelho. Se a regra for violada só na hora de gravar, a mensagem aparece como aviso no canto da tela.

### 7.2 Números inválidos

| Situação | O que o sistema mostra | O que fazer |
|---|---|---|
| Campo numérico vazio na interface web | "Salário base é obrigatório" (ou o nome do campo correspondente: Total de vendas, Comissão, Quantidade produzida, Valor por unidade) | Preencha o campo. Se o valor for zero, digite 0 |
| Valor negativo digitado na interface web | O aviso de RN003 a RN007 aparece enquanto o valor está no campo. Ao sair do campo, o sistema troca o valor pelo seu valor positivo (por exemplo, -500 vira 500) | Confira o valor depois de sair do campo. Se o valor positivo não for o desejado, digite o correto |
| Texto no lugar de número, no terminal | "[ERRO] Digite um valor numérico válido." Valores com vírgula decimal, como 1500,50, também caem aqui | Digite de novo, usando ponto como separador decimal, como 1500.50 |
| Quantidade produzida com decimal, no terminal | "[ERRO] Digite um número inteiro válido." | Digite um número inteiro |
| Valor que não é número finito (por exemplo `nan`, aceito na digitação do terminal) | "RN003: o valor informado precisa ser um número válido." (a sigla muda conforme o campo: RN003, RN004, RN005, RN006 ou RN007) | Digite um número comum |

### 7.3 Problemas ao abrir o sistema

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| A janela do `executar.bat` fecha logo ou mostra "python não é reconhecido" | Python não instalado, ou fora do PATH | Instale o Python 3.12 ou mais novo, marcando "Add Python to PATH" no instalador, e execute de novo |
| Erro ao instalar dependências na primeira execução | Sem internet | Conecte à internet e apague a pasta `05_Codigo_Fonte/.venv` (que ficou pela metade). Execute de novo |
| O navegador mostra "não foi possível acessar o site" em localhost:8080 | O script ainda está instalando ou foi encerrado | Aguarde o fim da instalação na janela do script. Se a janela estiver fechada, execute o script de novo |
| A porta 8080 está ocupada por outro programa | O sistema não trata esse caso no código. Qual mensagem o Python mostra: não medido | Feche o programa que usa a porta 8080, ou o outro Financy aberto, e execute de novo |
| A tela abre, mas com letra diferente da dos exemplos | Sem internet para carregar a fonte IBM Plex | Sem efeito sobre os dados. O sistema usa a fonte padrão do computador |
| O menu lateral sumiu | Janela estreita | Clique no botão Menu na barra superior, ou alargue a janela |
| Excluí um colaborador por engano | A exclusão é definitiva | Cadastre de novo. Se houver cópia de `financy.db`, restaure (seção 3) |

### 7.4 Problemas com os dados

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| Aparece "[AVISO] Não foi possível carregar os registros do arquivo de banco de dados." na janela do script | O arquivo `financy.db` está corrompido (não é um banco SQLite válido), ou tem um registro inválido | Feche o sistema. Renomeie `financy.db` para guardá-lo e restaure a última cópia de segurança com o nome `financy.db`. Sem cópia, peça ajuda à equipe técnica antes de apagar o arquivo |
| Depois do aviso acima, o sistema fecha com a mensagem "sqlite3.DatabaseError: file is not a database" (ou aparece essa mensagem ao tentar cadastrar) | Com o arquivo `colaboradores.json` presente, o sistema tenta importar os dados dele para o banco corrompido e o SQLite recusa. Sem o JSON, o sistema abre com a lista vazia, mas qualquer cadastro novo falha com a mesma mensagem. O sistema não trata esse erro com uma mensagem amigável (medido em 30/11/2026, por teste direto no domínio com um arquivo de texto no lugar do banco) | Não cadastre nada. Faça o procedimento da linha anterior |
| Aparece "[AVISO] Não foi possível importar o arquivo JSON da versão anterior." | O `colaboradores.json` da versão anterior está ilegível ou inválido | O sistema abre normalmente, sem importar. Cadastre os colaboradores de novo, ou corrija o arquivo |
| "Colaborador não encontrado." | Matrícula inexistente (terminal, opções 4, 5, 7 e 8), ou endereço de alteração com matrícula que não existe (interface web) | Confira a matrícula na tela Colaboradores |
| Colaboradores que excluí voltaram depois de abrir o sistema | O banco ficou sem nenhum colaborador e o `colaboradores.json` foi importado de novo (seção 2.4) | Renomeie `colaboradores.json` e exclua de novo |
| O que se cadastrou no terminal não aparece na interface web aberta | Cada programa carrega os dados do banco ao iniciar e os guarda na memória | Feche e abra de novo o programa que ficou aberto. Evite usar o terminal e a interface web ao mesmo tempo |
| Competência com mês errado | Data do computador errada | Corrija a data do computador |

### 7.5 Interface web secundária (Flask)

Além da interface principal, o repositório tem uma API e uma página mais simples, abertas com `python app.py` dentro de `05_Codigo_Fonte`, em http://127.0.0.1:5000. Ela usa o mesmo banco. Para o uso diário, utilize a interface principal descrita neste manual.

### 7.6 Quando chamar a equipe técnica

Chame a equipe se o problema persistir depois dos passos acima, e informe a tela, o que foi feito e o texto exato da mensagem. Equipe: João Vitor Rosiak de O. Baltezan (desenvolvimento), Mariana F. Hammel da Silva (requisitos e documentação), Iago Ferst Tubiana (gestão e qualidade), Ana Clara S. F. Gomes (testes de aceitação e homologação).

---

## 8. Referência rápida

| Quero... | Faça |
|---|---|
| Abrir o sistema | `07_Executavel/executar.bat` (Windows) ou `sh executar.sh` (Linux e macOS), depois http://localhost:8080 |
| Cadastrar | Menu Novo colaborador, preencher, clicar em Cadastrar |
| Corrigir um cadastro | Colaboradores, botão Alterar, depois Salvar alteração |
| Remover um cadastro | Colaboradores, botão Excluir, depois Excluir na janela |
| Ver o recibo | Colaboradores, botão Folha, ou menu Folha individual |
| Imprimir o recibo | Folha individual, botão Imprimir |
| Ver os totais | Menu Resumo da folha |
| Trocar o tema | Botão Tema, na barra superior |
| Guardar uma cópia dos dados | Copiar `05_Codigo_Fonte/financy.db` com o sistema fechado |

Assinatura de aprovação do documento: ____________________________   Data: ____ / ____ / ________
