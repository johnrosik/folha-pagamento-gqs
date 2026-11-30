# Relatório Final de Qualidade

**Projeto:** Financy, Sistema de Folha de Pagamento
**Versão avaliada:** ramo `a3/sqlite`, commit `08acd4b`
**Data:** 30/11/2026
**Referência de requisitos:** Documento de Visão e ERS da A1, versão 1.1

## 1. Resumo

| Indicador | Primeira validação (26/11, versão `73b2f6f`) | Depois das correções de D01 a D04 (26/11) | Versão final (30/11, `08acd4b`) |
|---|---|---|---|
| Testes automatizados | 16 de 16 | 51 de 51 (+19 subtestes) | 56 de 56 (+27 subtestes) |
| Cobertura (linhas e ramos) | 98% no domínio, 0% na API | 97% (domínio 96%, API 98%, interface 98%) | 97% (domínio 96%, API 98%, interface 98%) |
| Requisitos atendidos | 16 de 22 | 22 de 22 | 22 de 22 |
| Defeitos registrados | 4 | 4 | 6 |
| Defeitos abertos | 4 | 0 | 0 |
| Testes de aceitação | 13 de 14 | 18 de 18 | 19 de 19 executados (TA-18 não reexecutado) |

## 2. O que foi corrigido

| Defeito | Correção |
|---|---|
| D01 produção sem salário base | Salário base no domínio, no menu, na API, na interface e no banco |
| D02 sem alteração de cadastro | Alteração no domínio, no menu (opção 8), na API (`PUT`) e na interface |
| D03 persistência em JSON | Migração para SQLite, com as regras de negócio repetidas como restrições do banco |
| D04 teste com valor errado | Teste conferindo o CT R01 completo |
| D05 valores não finitos aceitos | Função `validar_nao_negativo` recusa `NaN` e infinito com a regra do campo (RN003 a RN007) |
| D06 HTML do usuário executado na página web | `index.html` passa a inserir nome e matrícula como texto (`textContent`) |

O D05 e o D06 foram encontrados pelo grupo na análise da A3 e corrigidos em 30/11/2026, no commit `f230674`, cada um com teste e controle negativo (D05: 9 testes vermelhos sem a correção; D06: 1). Detalhes e verificação: `10_Qualidade/Registro-de-Defeitos.md`.

## 3. O que foi acrescentado

| Item | Onde |
|---|---|
| Interface web em Python puro (NiceGUI), estilo ERP: menu lateral, telas de Colaboradores, Novo colaborador, Folha individual e Resumo; tabela com cabeçalho fixo e busca; validação ao digitar; prévia do cálculo feita pelo próprio domínio; tema escuro | `05_Codigo_Fonte/interface.py` |
| Testes de integração da API e verificação da página web | `05_Codigo_Fonte/test_integracao.py` |
| Testes das regras e das telas da interface | `05_Codigo_Fonte/test_interface.py`, `05_Codigo_Fonte/test_telas.py` |
| Scripts de execução | `07_Executavel/` |
| Banco SQLite e script de criação | `06_Banco_Dados/criar_banco.sql` |
| Teste de extensibilidade (RNF004): tipo novo herda os descontos | `05_Codigo_Fonte/test_folhadepagamento.py`, classe `TestExtensibilidade` |
| Relatório de execução e cobertura | `04_Testes/Relatorio-de-Execucao-e-Cobertura.md` |

## 4. Situação dos requisitos (ERS v1.1)

| Requisito | Implementação | Situação |
|---|---|---|
| RF001 Cadastro de Colaborador | `SistemaFolha.cadastrar`, API `POST`, tela Novo colaborador | Atendido |
| RF002 Colaborador padrão | `ColaboradorPadrao` | Atendido |
| RF003 Colaborador comissionado | `ColaboradorComissionado` | Atendido |
| RF004 Colaborador por produção | `ColaboradorProducao` com salário base | Atendido |
| RF005 Consulta de Colaboradores | `consultar`, API `GET`, tela Colaboradores com busca | Atendido |
| RF006 Cálculo de Salário | `calcular_salario_bruto` em cada tipo | Atendido |
| RF007 Geração da Folha de Pagamento (individual) | `gerar_folha_individual`, API `GET /<matrícula>`, tela Folha individual | Atendido |
| RF008 Emissão de Resumo da Folha | `emitir_resumo_folha`, tela Resumo da folha | Atendido |
| RF009 Manutenção de Cadastros (alteração e exclusão) | `alterar`, `excluir`, API `PUT` e `DELETE`, telas | Atendido |
| RF010 Descontos e salário líquido (nome conforme os comentários do código; o texto da ERS v1.1 não pôde ser lido, pois o PDF é imagem) | INSS 10%, IRRF 7,5% acima de 2.259,20 | Atendido |
| RN001 a RN007 | Validação no domínio (inclusive recusa de `NaN` e infinito, D05), repetida na tela ao digitar | Atendidas |
| RN008 Cálculo automático | Métodos de cálculo; a prévia da tela usa o próprio domínio | Atendido |
| RNF001 Interface amigável | Menu de terminal e interface NiceGUI | Atendido por inspeção |
| RNF002 Validação antes do cálculo | Domínio, API e interface; página web secundária sem inserção de HTML do usuário (D06) | Atendido |
| RNF003 Persistência | Banco SQLite (`financy.db`) | Atendido |
| RNF004 Novos tipos sem alterar cálculos | Classe abstrata `Colaborador` | Atendido, com teste automatizado (`test_tipo_novo_herda_descontos_sem_alterar_os_existentes`) |

## 4.1 Resultados dos testes

| Nível | Total | Aprovados | Reprovados |
|---|---:|---:|---:|
| Testes automatizados (30/11/2026) | 56 | 56 | 0 |
| Subtestes automatizados | 27 | 27 | 0 |
| Testes de aceitação (20 cenários) | 19 executados | 19 | 0 (TA-18 não reexecutado) |

Por arquivo: domínio e persistência 24, API 12, regras da interface 9, telas 11. Detalhe em `04_Testes/Relatorio-de-Execucao-e-Cobertura.md`.

## 4.2 Métricas

| Métrica | Valor |
|---|---:|
| Cobertura de linhas e ramos (meta 80%) | 97% (647 instruções, 15 não cobertas; 138 ramos, 8 parciais) |
| Defeitos encontrados | 6 |
| Defeitos corrigidos | 6 |
| Defeitos abertos | 0 |
| Casos de aceitação aprovados | 19 de 19 executados |
| Requisitos atendidos | 22 de 22 (RF001 a RF010, RN001 a RN008, RNF001 a RNF004); RNF001 por inspeção |

## 5. Matriz de rastreabilidade

| Requisito | Testes que verificam |
|---|---|
| RF001, RF002, RF003, RF004 | `test_folhadepagamento.py`, `test_integracao.py` (cadastro dos três tipos), `test_telas.py` (cadastro) |
| RF005 | `test_integracao.py`, `test_telas.py::test_lista_mostra_colaboradores_e_valores` (a busca da tela só tem a presença do campo conferida, não o filtro), `test_folhadepagamento.py::test_relatorios_informam_quando_nao_ha_colaborador` |
| RF006, RN008 | `test_folhadepagamento.py` (CT P01, C01, R01), `test_interface.py` |
| RF007 | `test_integracao.py`, `test_telas.py::test_folha_individual` |
| RF008 | `test_integracao.py`, `test_interface.py`, `test_telas.py::test_resumo_da_folha` (CT019) |
| RF009 | `test_folhadepagamento.py`, `test_integracao.py`, `test_telas.py` (alterar e excluir com confirmação) |
| RF010 | `test_folhadepagamento.py`, `test_integracao.py` (INSS e IRRF nos casos P01, C01, R01) |
| RN001 a RN007 | `test_folhadepagamento.py` (subtestes por regra), `test_telas.py`; valores não finitos: `test_valores_nao_finitos_sao_rejeitados_com_a_regra_do_campo` e `test_valor_nao_finito_e_recusado_e_nada_e_gravado` |
| RNF002 | Os testes de regra acima; página web: `test_pagina_web_mostra_dados_do_usuario_como_texto` |
| RNF003 | `test_folhadepagamento.py` (persistência em SQLite) |
| RNF001 | Inspeção da interface; sem teste automatizado dedicado |
| RNF004 | `test_folhadepagamento.py::TestExtensibilidade::test_tipo_novo_herda_descontos_sem_alterar_os_existentes` |

A associação por arquivo vem dos relatórios de execução e dos nomes dos testes; a lista nominal teste a teste está em `04_Testes/evidencias/execucao-2026-11-30.txt`.

## 6. Evidências

| Evidência | Arquivo |
|---|---|
| Execução dos testes (56 aprovados, 27 subtestes, 7,10 s) | `04_Testes/evidencias/execucao-2026-11-30.txt` |
| Cobertura de linhas e ramos (97%) | `04_Testes/evidencias/cobertura-2026-11-30.txt` |
| Relatório de execução e cobertura | `04_Testes/Relatorio-de-Execucao-e-Cobertura.md` |
| Testes de aceitação | `09_Homologacao/Testes-de-Aceitacao.md` |
| Registro de defeitos | `10_Qualidade/Registro-de-Defeitos.md` |
| Correção de D05 e D06 | commit `f230674` |

## 7. Conclusão

O sistema atende aos requisitos funcionais e às regras de negócio da ERS v1.1, com 56 testes automatizados aprovados e 97% de cobertura. Os seis defeitos registrados estão fechados; D01, D02, D05 e D06 têm controle negativo, D03 tem controles negativos próprios e D04 é o próprio teste corrigido. Os dois últimos, D05 e D06, foram encontrados pelo grupo na análise da A3 e corrigidos em 30/11/2026.

Limites declarados: o teste do D06 confere o código da página web e não executa script em navegador; a autocorreção de digitação (TA-18) foi verificada manualmente em 26/11/2026 e não foi repetida; RNF001 não tem teste automatizado dedicado, e a usabilidade não foi medida com usuários.
