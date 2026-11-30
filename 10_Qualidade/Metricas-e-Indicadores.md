# Métricas e Indicadores de Qualidade

**Projeto:** Financy, Sistema de Folha de Pagamento
**Responsável pelo artefato:** Iago Ferst Tubiana (gestão e qualidade)
**Versão medida:** ramo `a3/sqlite`, commit `08acd4b`
**Data da medição:** 30/11/2026
**Referências:** PGQ da A1 (item 5.5, métricas adotadas, e item 5.6, critérios de aprovação), ERS v1.1, `04_Testes/Relatorio-de-Execucao-e-Cobertura.md`, `09_Homologacao/Testes-de-Aceitacao.md`, `10_Qualidade/Registro-de-Defeitos.md`

## 1. Resumo contra as metas do PGQ

| Métrica | Meta do PGQ | Resultado | Situação |
|---|---|---|---|
| Cobertura de testes | maior ou igual a 80% | 97% (linhas e ramos); 97,7% só de linhas | Atingida |
| Requisitos atendidos | 100% dos RF com caso de teste aprovado | 10 de 10 RF (100%); 22 de 22 requisitos no total | Atingida |
| Casos de teste aprovados | 100% na homologação | 19 de 19 cenários de aceitação executados (TA-18 conferido em 26/11 e não repetido); 56 de 56 testes automatizados | Atingida |
| Defeitos críticos abertos | 0 | 0 (nenhum defeito classificado como crítico) | Atingida |
| Taxa de correção | 100% dos críticos e altos | 5 de 5 altos corrigidos; 6 de 6 no total | Atingida |
| Densidade de defeitos | acompanhamento, sem meta | 5,4 por mil linhas de código | Sem meta |
| Conformidade de estilo (ruff) | 0 avisos | **Não medido** | Pendente |

## 2. Cobertura de testes

**Como foi medida:** comando registrado em `04_Testes/Relatorio-de-Execucao-e-Cobertura.md`: `coverage run --branch --source=folhadepagamento,app,interface -m pytest -v` e `coverage report -m`, dentro de `05_Codigo_Fonte`. A saída de 30/11/2026 traz as colunas de ramos e lista só os três módulos, coerente com esse comando. Os arquivos de teste não entram na conta.

| Arquivo | Instruções | Não cobertas | Ramos | Ramos parciais | Cobertura (linhas e ramos) | Só linhas |
|---|---:|---:|---:|---:|---:|---:|
| `folhadepagamento.py` | 285 | 8 | 62 | 5 | 96% | 97,2% |
| `interface.py` | 290 | 6 | 58 | 2 | 98% | 97,9% |
| `app.py` | 72 | 1 | 18 | 1 | 98% | 98,6% |
| **Total** | **647** | **15** | **138** | **8** | **97%** | **97,7%** |

A coluna "Só linhas" é calculada a partir da saída: (instruções menos não cobertas) dividido por instruções. A coluna "linhas e ramos" é a saída do `coverage`.

**Pontos não cobertos (saída do `coverage`):**

| Arquivo | Linhas não executadas | Ramos parciais |
|---|---|---|
| `folhadepagamento.py` | 45, 63, 152, 210-211, 314, 421, 444 | 322->321 |
| `interface.py` | 124, 220-221, 393-395 | 317->exit |
| `app.py` | 129 | 1 ramo parcial, não detalhado na saída |

O que cada linha é, conferido no código do commit `f230674`:

| Linha | O que é |
|---|---|
| `folhadepagamento.py` 45 e 63 | `pass` no corpo dos métodos abstratos `calcular_salario_bruto` e `to_dict` |
| `folhadepagamento.py` 152 | `raise ValidacaoError` de tipo de colaborador desconhecido, em `colaborador_de_registro` |
| `folhadepagamento.py` 210-211 | `except sqlite3.IntegrityError` em `cadastrar` (o banco recusa o INSERT) |
| `folhadepagamento.py` 314 e ramo 322->321 | `return 0` de `importar_json` sem arquivo, e o laço que pula matrícula já existente |
| `folhadepagamento.py` 421 | menu de terminal: alteração de comissionado |
| `folhadepagamento.py` 444 | `menu()` do bloco `if __name__ == "__main__"` |
| `interface.py` 124 | provento "Produção" do holerite |
| `interface.py` 220-221 | `alternar_tema` (tema claro e escuro) |
| `interface.py` ramo 317->exit | `excluir`: caminho em que o diálogo é cancelado |
| `interface.py` 393-395 | `except ValidacaoError` ao salvar na tela de cadastro |
| `app.py` 129 | `app.run(debug=True)` do bloco `if __name__ == "__main__"` |

Nenhuma dessas linhas é regra de cálculo de INSS ou IRRF.

**Meta:** 80%. A menor cobertura por arquivo é 96%. Meta atingida em todos os arquivos.

## 3. Testes automatizados

**Execução de 30/11/2026**, `pytest -v`, Python 3.14.7, pytest 9.2.0: **56 aprovados, 0 reprovados, 0 ignorados, 0 com erro; 27 subtestes aprovados**. Tempo: 7,10 s.

A contagem de testes por arquivo foi conferida na saída da execução (linhas `PASSED` de cada arquivo). Os subtestes foram conferidos rodando cada arquivo isolado em 30/11/2026: 17 em `test_folhadepagamento.py`, 10 em `test_integracao.py`, 0 nos outros dois (soma 27).

| Arquivo | Tipo | Testes | Subtestes | Aprovados | Reprovados | Bloqueados |
|---|---|---:|---:|---:|---:|---:|
| `test_folhadepagamento.py` | Unitários de domínio (cálculo, validação, persistência SQLite, menu, leitura de entradas, extensibilidade) | 24 | 17 | 24 | 0 | 0 |
| `test_integracao.py` | Integração da API Flask com banco temporário | 12 | 10 | 12 | 0 | 0 |
| `test_interface.py` | Regras da interface (validação, formatação, resumo) | 9 | 0 | 9 | 0 | 0 |
| `test_telas.py` | Telas NiceGUI com usuário simulado | 11 | 0 | 11 | 0 | 0 |
| **Total** | | **56** | **27** | **56** | **0** | **0** |

Evolução da suíte:

| Marco | Testes | Cobertura | Fonte |
|---|---:|---:|---|
| Primeira validação da A3 (versão `73b2f6f`) | 16 | 98% no domínio, 0% na API | `10_Qualidade/Relatorio-Final-de-Qualidade.md` |
| Fim de D01, D02 e D04 | 48 (+15 subtestes) | 98% | `04_Testes/Relatorio-de-Execucao-e-Cobertura.md` |
| Fim de D03 (SQLite) | 51 (+19 subtestes) | 97% | `10_Qualidade/Relatorio-Final-de-Qualidade.md` |
| Fim de D05 e D06 (`f230674`) | 55 (+27 subtestes) | 97% | execução de 30/11/2026, antes do teste do RNF004 |
| Teste do RNF004 (`08acd4b`) | 56 (+27 subtestes) | 97% | `04_Testes/evidencias/execucao-2026-11-30.txt` |

## 4. Dashboard de aprovação

### 4.1 Testes automatizados, por tipo

| Tipo | Executados | Aprovados | Reprovados | Bloqueados | Aprovação |
|---|---:|---:|---:|---:|---:|
| Unitários de domínio | 24 | 24 | 0 | 0 | 100% |
| Integração da API | 12 | 12 | 0 | 0 | 100% |
| Regras da interface | 9 | 9 | 0 | 0 | 100% |
| Telas com usuário simulado | 11 | 11 | 0 | 0 | 100% |
| **Total** | **56** | **56** | **0** | **0** | **100%** |

### 4.2 Testes de aceitação (`09_Homologacao/Testes-de-Aceitacao.md`)

| Execução | Cenários | Aprovados | Reprovados | Bloqueados | Ainda não existiam |
|---|---:|---:|---:|---:|---:|
| 1ª, 23/11/2026 (versão `a5f4f8a`) | 18 | 13 | 1 (TA-06, por D01) | 2 (TA-15 por D02, TA-16 por D01) | 2 (TA-17 e TA-18) |
| 2ª, 26/11/2026 (ramo `a3/correcoes-e-front`) | 18 | 18 | 0 | 0 | 0 |
| 3ª, 30/11/2026 (`08acd4b`) | 20 | 19 | 0 | 0 | 0 (TA-18 não reexecutado) |

Observações de medição:

- Na 1ª execução o documento registra 14 cenários executados, 13 aprovados e 1 reprovado. Dos 18 cenários que existiam na 2ª execução, os outros 4 não foram executados: 2 "não executáveis" (contados aqui como bloqueados) e 2 que ainda não existiam. O TA-14 foi aprovado com ressalva e entra como aprovado.
- Os cenários TA-01 a TA-17, TA-19 e TA-20 são cobertos pelos testes de `test_integracao.py` e `test_telas.py`, que passaram de novo em 30/11/2026. O TA-18 (autocorreção de digitação) foi conferido no navegador em 26/11/2026 e **não foi repetido em 30/11/2026**.
- O documento de aceitação tem 20 cenários: TA-19 (valor `NaN` ou `Infinity` na API) e TA-20 (HTML no nome) cobrem D05 e D06. O TA-20 é conferência do código da página, sem execução em navegador.

## 5. Defeitos

Fonte: `10_Qualidade/Registro-de-Defeitos.md` (D01 a D06; D05 e D06 corrigidos no commit `f230674`).

| ID | Descrição | Severidade | Origem | Estado | Verificação |
|---|---|---|---|---|---|
| D01 | Produção sem salário base | Alta | Validação da A3 (1ª execução de aceitação, 23/11; o Registro abre em 26/11) | Corrigido | CT R01 (6.500 e 5.411,25); controle negativo: 4 testes vermelhos |
| D02 | Sem alteração de cadastro | Alta | Validação da A3, 23/11 | Corrigido | Alteração do P01 dá 2.913,75; controle negativo: 4 testes vermelhos |
| D03 | Persistência em JSON; a A1 prevê SQLite | Média | Decisão do grupo, 26/11 (arquitetura da A1) | Corrigido | Migração para SQLite; controles negativos no Registro |
| D04 | Teste de produção esperava 1.800 | Alta | Validação da A3 (26/11) | Corrigido | Teste passou a conferir o CT R01 |
| D05 | Valores não finitos (NaN e Infinity) aceitos: NaN devolvia o erro falso de matrícula repetida e Infinity era gravado | Alta | Análise do grupo na A3 (DEF-001 no Google Doc) | Corrigido em `f230674` | Testes de domínio e de integração; controle negativo: 9 testes vermelhos |
| D06 | `index.html` inseria nome e matrícula com `innerHTML`, permitindo script | Alta | Análise do grupo na A3 (DEF-002 no Google Doc) | Corrigido em `f230674` | `test_pagina_web_mostra_dados_do_usuario_como_texto`; controle negativo: 1 teste vermelho |

A severidade de D05 e D06 ("Alta") é a classificação do grupo no Google Doc. Os números dos controles negativos de D05 e D06 (9 e 1) vêm do relato da equipe e **não foram remedidos** nesta medição, porque o repositório não pode ser alterado aqui.

| Indicador | Valor | Meta do PGQ |
|---|---|---|
| Defeitos encontrados | 6 | acompanhamento |
| Defeitos corrigidos | 6 | |
| Defeitos abertos | 0 | |
| Defeitos de severidade Alta encontrados e corrigidos | 5 de 5 | 100% dos críticos e altos |
| Defeitos de severidade crítica abertos | 0 | 0 |
| Taxa de correção | 100% (6 de 6) | 100% dos críticos e altos |
| Densidade de defeitos | 5,4 por mil linhas (6 defeitos em 1.111 linhas físicas de `folhadepagamento.py`, `interface.py` e `app.py`) | sem meta |

Pelas 647 instruções medidas pelo `coverage`, a densidade seria 9,3 por mil. O PGQ pede "contagem de linhas"; foi usada a contagem física dos três módulos (443 + 539 + 129). O `index.html` e os arquivos de teste ficam de fora.

## 6. Requisitos atendidos

Lista conferida contra a ERS v1.1 (RF001 a RF010; o texto da A1 usado como fonte nesta revisão lista RF001 a RF009, e o RF010 consta na ERS v1.1 e no Relatório Final de Qualidade) e contra o código: 10 RF (RF001 a RF010), 8 RN (RN001 a RN008) e 4 RNF (RNF001 a RNF004), 22 no total.

| Grupo | Total | Atendidos | Como foi verificado |
|---|---:|---:|---|
| Requisitos funcionais (RF) | 10 | 10 | Cada RF tem ao menos um teste aprovado (tabela abaixo) |
| Regras de negócio (RN) | 8 | 8 | RN001 (matrícula única) e RN002 (nome obrigatório) por testes próprios; RN003 a RN007 por subtestes de valor negativo e não finito; RN008 pelos testes de cálculo por tipo |
| Requisitos não funcionais (RNF) | 4 | 4 | Ver ressalvas abaixo |
| **Total** | **22** | **22** | |

Métrica do PGQ, "RF com caso de teste aprovado dividido pelo total de RF": **10 de 10 (100%)**.

| RF | Testes que conferem (nomes na execução de 30/11/2026) |
|---|---|
| RF001 Cadastro de colaborador | `test_cadastra_consulta_e_impede_matricula_duplicada`, `test_cadastro_dos_tres_tipos_calcula_a_folha`, `test_monta_os_tres_tipos_com_os_valores_da_ers` |
| RF002 Cadastro de colaborador padrão | `test_colaborador_padrao_calcula_salario_e_descontos` |
| RF003 Cadastro de colaborador comissionado | `test_colaborador_comissionado_calcula_salario_bruto` |
| RF004 Cadastro de colaborador por produção | `test_colaborador_producao_calcula_salario_bruto`, `test_cadastra_colaborador_por_producao` |
| RF005 Consulta de colaboradores | `test_consulta_individual`, `test_lista_mostra_colaboradores_e_valores` |
| RF006 Cálculo de salário | `test_colaborador_padrao_calcula_salario_e_descontos`, `test_colaborador_comissionado_calcula_salario_bruto`, `test_colaborador_producao_calcula_salario_bruto` |
| RF007 Geração da folha de pagamento | `test_relatorio_individual_contem_salario_e_identificacao`, `test_folha_individual` |
| RF008 Emissão de resumo da folha | `test_resumo_indica_total_de_colaboradores`, `test_resumo_consolidado_bate_com_os_casos_de_teste`, `test_resumo_da_folha` |
| RF009 Manutenção de cadastros (alterar e excluir) | `test_altera_cadastro_e_recalcula_folha`, `test_exclui_colaborador_e_rejeita_matricula_inexistente`, `test_alteracao_recalcula_e_persiste`, `test_exclusao_remove_e_persiste` |
| RF010 Descontos e líquido | `test_colaborador_padrao_calcula_salario_e_descontos`, `test_nao_calcula_irrf_abaixo_do_limite` |

Ressalvas dos RNF, para não superestimar:

| RNF | Situação | Ressalva |
|---|---|---|
| RNF001 Interface amigável | Atendido | Verificado por `test_telas.py` e pela homologação. "Amigável" não tem medida objetiva no PGQ |
| RNF002 Validação antes do cálculo | Atendido | Testes de valores negativos e não finitos no domínio e na API |
| RNF003 Persistência | Atendido | `test_salva_e_recarrega_todos_os_tipos_de_colaborador`, banco SQLite com restrições |
| RNF004 Novos tipos sem alterar cálculos | Atendido, com teste automatizado | Classe abstrata `Colaborador` (`folhadepagamento.py`). `test_tipo_novo_herda_descontos_sem_alterar_os_existentes` (`TestExtensibilidade`) cria um tipo novo sem alterar as classes existentes e confere INSS 300, IRRF 202,50 e líquido 2.497,50 para bolsa de 3.000. Controle negativo: zerar o INSS na classe base deixa o teste vermelho |

## 7. Critérios de aprovação do PGQ (item 5.6)

| Critério | Exigência | Evidência medida | Situação |
|---|---|---|---|
| CA001 Requisitos | 100% dos RF implementados e operacionais | 10 de 10 RF com teste aprovado | Atendido |
| CA002 Regras de negócio | Aprovação em todos os cenários de teste | 56 de 56 testes e 19 de 19 cenários de aceitação executados (TA-18 conferido em 26/11) | Atendido |
| CA003 Acurácia | Relatório exibe com precisão os cálculos | Casos P01, C01, R01 e resumo CT019 conferidos em domínio, API e telas | Atendido |
| CA004 Persistência | Salvamento e restauração com sucesso | Teste de salvar e recarregar os três tipos, com SQLite | Atendido |
| CA005 Qualidade da arquitetura | Aplicação dos diagramas de UML | Não medido nesta rodada | Não medido |

## 8. Limites desta medição e pendências

| Item | Situação |
|---|---|
| Conformidade de estilo (ruff) | **Não medido.** O ruff não está instalado no ambiente do projeto e o repositório não tem configuração dele. A meta do PGQ (0 avisos) fica sem resultado |
| Documentos do repositório | `Registro-de-Defeitos.md` (D01 a D06), `Relatorio-de-Execucao-e-Cobertura.md`, `Relatorio-Final-de-Qualidade.md` e `Testes-de-Aceitacao.md` (20 cenários) foram atualizados para 56 testes, 97% e Python 3.14.7. Conferência cruzada feita em 30/11/2026 |
| Casos de teste CT da A1 | O documento da A1 usado aqui lista CT001 a CT020; o Registro de Defeitos cita CT001 a CT024. Não há registro de status por CT; o status por cenário está nos 20 TA da homologação |
| Controles negativos de D05, D06 e RNF004 | Relatados (9 e 1 testes vermelhos em D05 e D06; o teste de extensibilidade fica vermelho com o INSS zerado na base), não remedidos aqui |
| TA-18 | Última verificação em 26/11/2026, no navegador |
| Ambiente | Execução e cobertura vieram de um único ambiente local (Windows, Python 3.14.7); não houve execução em Linux ou macOS |

## 9. Conclusão

Em 30/11/2026, no commit `08acd4b`, as métricas do PGQ com resultado medido atingem a meta: cobertura de 97% contra 80%, 56 de 56 testes automatizados aprovados, 19 de 19 cenários de aceitação executados aprovados (TA-18 conferido em 26/11), 10 de 10 requisitos funcionais com teste aprovado e nenhum defeito aberto (6 encontrados, 6 corrigidos). A conformidade de estilo não foi medida. O RNF004 passou a ter teste automatizado de extensibilidade; o RNF001 segue sem medição de usabilidade com usuários.

| Assinatura | Nome | Data |
|---|---|---|
| Responsável pelas métricas | Iago Ferst Tubiana | |
