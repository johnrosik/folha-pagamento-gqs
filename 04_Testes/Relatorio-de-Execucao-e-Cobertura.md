# Relatório de Execução e Cobertura de Testes

**Data da execução:** 30/11/2026
**Versão:** ramo `a3/sqlite`, commit `08acd4b` (inclui as correções de D05 e D06, do commit `f230674`, e o teste de extensibilidade do RNF004)
**Ambiente:** Windows 11, Python 3.14.7, pytest 9.2.0, coverage 7.17.5, Flask 3.1.3, NiceGUI 4.1.0
**Evidências brutas:** `04_Testes/evidencias/execucao-2026-11-30.txt` e `04_Testes/evidencias/cobertura-2026-11-30.txt` (as de 26/11 ficam como histórico)

## Comandos

Dentro de `05_Codigo_Fonte`:

```
pip install -r requirements.txt -r requirements-dev.txt
python -m coverage run --branch --source=folhadepagamento,app,interface -m pytest -v
python -m coverage report -m
```

## Resultado da execução

| Conjunto | Arquivo | Tipo | Testes | Aprovados |
|---|---|---|---:|---:|
| Domínio, persistência, menu e leitura de entradas | `test_folhadepagamento.py` | Unitário | 24 | 24 |
| API REST com banco temporário e verificação da página web | `test_integracao.py` | Integração | 12 | 12 |
| Regras da interface (validação, formatação, resumo) | `test_interface.py` | Unitário | 9 | 9 |
| Telas com usuário simulado | `test_telas.py` | Integração de interface | 11 | 11 |
| **Total** | | | **56** | **56** |

Mais 27 subtestes (contagem do pytest), todos aprovados. Tempo total: 7,10 s. Pela contagem dos `subTest` no código, a composição é: 7 valores negativos no domínio, 6 valores não finitos no domínio, 4 comandos SQL recusados pelo banco, 2 valores não finitos pela API e 7 regras pela API (RN001 a RN007), somando 26. A diferença de 1 para os 27 do pytest não foi explicada (não medido).

## Cobertura (linhas e ramos)

| Módulo | Instruções | Não cobertas | Ramos | Ramos parciais | Cobertura |
|---|---:|---:|---:|---:|---:|
| `folhadepagamento.py` | 285 | 8 | 62 | 5 | 96% |
| `app.py` | 72 | 1 | 18 | 1 | 98% |
| `interface.py` | 290 | 6 | 58 | 2 | 98% |
| **Total** | **647** | **15** | **138** | **8** | **97%** |

Meta do plano de testes: 80%. Atingida.

Os arquivos de teste não entram na conta. Linhas e ramos não cobertos, conferidos no código:

| Arquivo | Linha | O que é |
|---|---|---|
| `folhadepagamento.py` | 45 e 63 | corpos vazios dos métodos abstratos |
| `folhadepagamento.py` | 152 | tipo de colaborador desconhecido ao ler um registro |
| `folhadepagamento.py` | 210-211 | conversão da recusa do banco em erro de validação |
| `folhadepagamento.py` | 314 | importação do JSON antigo quando o arquivo não existe |
| `folhadepagamento.py` | 322->321 | importação que pula matrícula já existente |
| `folhadepagamento.py` | 421 | alteração de comissionado pelo menu de terminal |
| `folhadepagamento.py` | 444 | chamada do menu em `if __name__ == "__main__"` |
| `app.py` | 129 | `app.run(debug=True)` em `if __name__ == "__main__"` |
| `interface.py` | 124 | linha de produção na folha individual (unidades e valor) |
| `interface.py` | 220-221 | alternância do tema escuro |
| `interface.py` | 317->exit | ramo em que o usuário cancela a confirmação de exclusão |
| `interface.py` | 393-395 | aviso de erro de validação ao enviar o formulário |

## Casos planejados, executados, aprovados e reprovados

| Nível | Planejados | Executados | Aprovados | Reprovados |
|---|---:|---:|---:|---:|
| Testes automatizados (execução de 30/11/2026) | 56 | 56 | 56 | 0 |
| Subtestes automatizados | 27 | 27 | 27 | 0 |
| Testes de aceitação (`09_Homologacao/Testes-de-Aceitacao.md`) | 20 | 19 (TA-18 não reexecutado) | 19 | 0 |
| Casos de teste da A1 (CT001 a CT020) | 20 | cinco conferidos com valores (tabela abaixo); os demais não foram mapeados um a um | não medido | não medido |

Não há plano numérico anterior para os testes automatizados: o planejado é o que a suíte contém. Os 20 casos CT001 a CT020 são os do documento da A1. Reprovados na execução de hoje: nenhum (`56 passed, 27 subtests passed`).

## Controle negativo

Cada correção foi quebrada de propósito para provar que os testes a vigiam:

| Quebra feita de propósito | Testes que ficaram vermelhos |
|---|---|
| Produção sem o salário base no cálculo (D01) | 4: produção do domínio, menu, cadastro dos três tipos pela API, resumo consolidado |
| `alterar` sem trocar o registro (D02) | 4: alteração no domínio, menu, alteração pela API, matrícula ignorada no corpo |
| Validação de nome obrigatório desligada na interface | 2: regra do nome e tela de cadastro vazio |
| Verificação de valor finito removida (D05) | 9 |
| Página web voltando a montar a tabela com `innerHTML` (D06) | 1 |
| Cálculo do INSS zerado na classe base `Colaborador` (RNF004) | o teste de extensibilidade ficou vermelho; contagem total de testes vermelhos não medida |

Depois de cada quebra o código foi restaurado e a suíte voltou a verde. Os controles de D05 e D06 foram feitos em 30/11/2026, no commit `f230674`, e o do RNF004 em 30/11/2026, no commit `08acd4b`. Os demais controles (D01, D02 e nome obrigatório) foram feitos em 26/11/2026 e não foram repetidos hoje (não remedido). Os controles negativos do D03 (SQLite) constam em `10_Qualidade/Registro-de-Defeitos.md`.

## Testes que guardam os defeitos da A3

| Defeito | Teste |
|---|---|
| D05 | `test_folhadepagamento.py::TestColaboradores::test_valores_nao_finitos_sao_rejeitados_com_a_regra_do_campo` (NaN e infinito nas regras RN003 a RN007) |
| D05 | `test_integracao.py::TestApiFolha::test_valor_nao_finito_e_recusado_e_nada_e_gravado` (`NaN` e `Infinity` pela API: 400 com RN003 e nada gravado) |
| D06 | `test_integracao.py::TestApiFolha::test_pagina_web_mostra_dados_do_usuario_como_texto` (a página servida não monta linhas com `innerHTML` e usa `textContent`) |

O teste do D06 confere o código da página servida. Ele não executa o JavaScript em um navegador.

## Teste que guarda o RNF004

| Requisito | Teste |
|---|---|
| RNF004 | `test_folhadepagamento.py::TestExtensibilidade::test_tipo_novo_herda_descontos_sem_alterar_os_existentes`: cria `ColaboradorEstagiario` herdando `Colaborador`, sem alterar as classes existentes; para bolsa de 3.000 confere INSS 300, IRRF 202,50 e líquido 2.497,50; confere que `ColaboradorPadrao` continua com líquido 2.497,50 e que valor negativo é recusado |

## Rastreabilidade com os casos de teste da A1

| Caso de teste | Valores esperados | Testes que conferem |
|---|---|---|
| P01 padrão 3.000 | líquido 2.497,50 | integração, interface, telas |
| CT017 C01 comissionado 2.000 + 5% de 10.000 | bruto 2.500, líquido 2.250 | integração, interface, telas |
| CT018 R01 produção 1.500 + 500 × 10 | bruto 6.500, IRRF 438,75, líquido 5.411,25 | domínio, integração, interface, telas |
| P01 alterado para 3.500 | líquido 2.913,75 | domínio, integração, telas |
| CT019 resumo (P01, C01, R01) | bruto 12.000, INSS 1.200, IRRF 641,25, líquido 10.158,75 | integração, interface |
