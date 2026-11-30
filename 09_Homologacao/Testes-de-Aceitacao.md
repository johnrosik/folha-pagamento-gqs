# Testes de Aceitação

**1ª execução:** 23/11/2026, pela API Flask (cliente de teste HTTP), versão `a5f4f8a`
**2ª execução:** 26/11/2026, depois das correções de D01 e D02, ramo `a3/correcoes-e-front`, pela API e pela interface NiceGUI
**3ª execução:** 30/11/2026, ramo `a3/sqlite`, commit `08acd4b`, depois das correções de D05 e D06 (commit `f230674`) e do teste do RNF004; suíte automatizada de 56 testes aprovados (`04_Testes/Relatorio-de-Execucao-e-Cobertura.md`)
**Escopo:** cadastro, consulta e listagem, alteração, exclusão, folha individual, resumo e validações

## Cenários

| ID | Cenário | Resultado esperado | Resultado obtido (30/11) | 1ª execução (23/11) | 2ª execução (26/11) | 3ª execução (30/11) |
|---|---|---|---|---|---|---|
| TA-01 | Abrir a página inicial | Página carrega | HTTP 200 com página HTML (API); tela Colaboradores abre (interface) | Aprovado | Aprovado (API e interface) | Aprovado |
| TA-02 | Consultar colaboradores cadastrados | Lista com os valores da folha | Lista com os valores de bruto e líquido de cada colaborador | Aprovado | Aprovado | Aprovado |
| TA-03 | Cadastrar padrão com salário base 2.600 | Cadastro realizado | HTTP 201; colaborador na lista | Aprovado | Aprovado | Aprovado |
| TA-04 | Cadastrar matrícula repetida | Recusa com RN001 | HTTP 400 com RN001; na interface, recusa na hora | Aprovado | Aprovado; a interface avisa enquanto a matrícula é digitada | Aprovado |
| TA-05 | Comissionado 2.000, vendas 10.000, 5% | Bruto 2.500, líquido 2.250 | Bruto 2.500, líquido 2.250 | Aprovado | Aprovado | Aprovado |
| TA-06 | Produção com salário base 1.500, 500 unidades a R$ 10,00 (CT R01) | Bruto 6.500, INSS 650, IRRF 438,75, líquido 5.411,25 | Bruto 6.500, INSS 650, IRRF 438,75, líquido 5.411,25 | Reprovado (D01: sem salário base) | **Aprovado** | Aprovado |
| TA-07 | Lista após os cadastros | Registros com tipo, bruto e líquido | Registros com tipo, bruto e líquido | Aprovado | Aprovado | Aprovado |
| TA-08 | Nome só com espaços | Recusa com RN002 | HTTP 400 com RN002; na interface, campo marcado | Aprovado | Aprovado; a interface marca o campo | Aprovado |
| TA-09 | Salário base negativo | Recusa com RN003 | HTTP 400 com RN003 (padrão e produção) | Aprovado | Aprovado, também para produção | Aprovado |
| TA-10 | Quantidade não numérica | Recusa por campo numérico inválido | HTTP 400 | Aprovado | Aprovado | Aprovado |
| TA-11 | Excluir colaborador existente | Registro removido | HTTP 200 e lista sem o registro; interface pede confirmação | Aprovado | Aprovado; a interface pede confirmação | Aprovado |
| TA-12 | Excluir matrícula inexistente | "Colaborador não encontrado" | HTTP 404 | Aprovado | Aprovado | Aprovado |
| TA-13 | Tipo inválido | Recusa por tipo inválido | HTTP 400 | Aprovado | Aprovado | Aprovado |
| TA-14 | Resumo consolidado com P01, C01 e R01 (CT019) | Bruto 12.000, INSS 1.200, IRRF 641,25, líquido 10.158,75 | Bruto 12.000, INSS 1.200, IRRF 641,25, líquido 10.158,75 | Aprovado com ressalva (produção sem base) | **Aprovado** | Aprovado |
| TA-15 | Alterar P01 de 3.000 para 3.500 | Líquido 2.913,75, gravado no banco | Líquido 2.913,75, lido de novo do banco | Não executável (D02) | **Aprovado** | Aprovado |
| TA-16 | Folha individual de R01 | Bruto 6.500, líquido 5.411,25 | Bruto 6.500, líquido 5.411,25 | Não executável (D01) | **Aprovado** | Aprovado |
| TA-17 | Cadastro vazio na interface | Matrícula, nome e salário base marcados como obrigatórios ao mesmo tempo | Os três campos marcados como obrigatórios | Não existia | **Aprovado** | Aprovado |
| TA-18 | Autocorreção de digitação | Espaços nas pontas da matrícula e espaços repetidos no nome são removidos ao sair do campo | Verificado no navegador em 26/11; não repetido em 30/11 | Não existia | **Aprovado** (verificado no navegador) | Não reexecutado (verificação manual) |
| TA-19 | Salário base `NaN` ou `Infinity` enviado à API | Recusa com 400 e a regra RN003; nada é gravado (D05) | HTTP 400 com RN003 para `NaN` e para `Infinity`; lista continua vazia | Não existia | Não existia | **Aprovado** |
| TA-20 | Nome ou matrícula com HTML (por exemplo uma tag `img` com `onerror`) na página web | Exibido como texto, sem executar script (D06) | A página servida não monta linhas com `innerHTML` nem com `${c.nome}` e usa `textContent`; script não executado em navegador | Não existia | Não existia | **Aprovado** (conferência do código da página; sem execução em navegador) |

## Resultado

| Indicador | 23/11 | 26/11 | 30/11 |
|---|---:|---:|---:|
| Cenários executados | 14 | 18 | 19 |
| Aprovados | 13 | 18 | 19 |
| Reprovados | 1 | 0 | 0 |
| Não reexecutados | 0 | 0 | 1 (TA-18) |

Os cenários TA-01 a TA-17, TA-19 e TA-20 são cobertos pelos testes automatizados de `test_folhadepagamento.py`, `test_integracao.py` e `test_telas.py` (mesmas regras e valores). O TA-19 é coberto por `test_valor_nao_finito_e_recusado_e_nada_e_gravado` e o TA-20 por `test_pagina_web_mostra_dados_do_usuario_como_texto`. O TA-18 foi conferido no navegador em 26/11/2026 e não foi repetido em 30/11/2026.

O sistema está apto para homologação. O D03 foi fechado: os dados ficam no banco SQLite `financy.db`. O D05 e o D06 foram fechados em 30/11/2026.
