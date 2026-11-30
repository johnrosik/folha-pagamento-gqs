# Registro de Defeitos

**Referência:** ERS v1.1 da A1 e casos de teste CT001 a CT020
**Aberto em:** 26/11/2026, na versão `73b2f6f` do ramo `folha-de-pagamento`
**Atualizado em:** 30/11/2026, no ramo `a3/sqlite`, commit `08acd4b`

| ID | Descrição | Requisito | Severidade | Prioridade | Estado | Correção | Como foi verificado |
|---|---|---|---|---|---|---|---|
| D01 | Colaborador por produção sem salário base (bruto = quantidade × valor) | RF004, RF006, RN008 | Alta | Não registrada | **Fechado** | `ColaboradorProducao` recebe e valida o salário base; bruto = base + quantidade × valor; menu, API, interface e JSON atualizados; registro antigo sem o campo carrega com 0 | CT R01 dá 6.500 / 5.411,25 no domínio, na API e na tela; controle negativo deixou 4 testes vermelhos |
| D02 | Alteração de cadastro inexistente | RF009 | Alta | Não registrada | **Fechado** | `SistemaFolha.alterar`, opção 8 do menu, `PUT /api/colaboradores/<matrícula>`, tela "Alterar" na interface | CT "P01 alterado" dá 2.913,75; controle negativo deixou 4 testes vermelhos |
| D03 | Persistência em JSON; a arquitetura da A1 prevê SQLite | RNF003 | Média | Não registrada | **Fechado** | Decisão do grupo (26/11): migrar para SQLite. Tabela `colaboradores` com as regras de negócio repetidas como restrições do banco (`06_Banco_Dados/criar_banco.sql`); o `colaboradores.json` antigo é importado uma única vez na primeira execução | 51 testes aprovados na época; controles negativos: sem as restrições, reimportando sempre, alterando com REPLACE e cadastrando só na memória, os testes ficam vermelhos |
| D04 | Teste de produção esperava 1.800, sem salário base | RF004 | Alta | Não registrada | **Fechado** | O teste usa o CT R01 e confere bruto, INSS, IRRF e líquido | Fica vermelho quando o salário base sai do cálculo |
| D05 | Valores não finitos (`NaN` e infinito) aceitos nos campos numéricos. `NaN` passava pela checagem `< 0` e a API devolvia o erro falso de matrícula repetida (RN001); infinito era gravado no banco | RN003 a RN007, RNF002 | Alta | Alta | **Fechado** | Função `validar_nao_negativo` em `folhadepagamento.py`: recusa valor não finito com a regra do próprio campo ("RNx: o valor informado precisa ser um número válido") e depois recusa valor negativo. Usada nos construtores dos três tipos | Dois testes (abaixo); controle negativo: sem a verificação de valor finito, 9 testes ficaram vermelhos |
| D06 | A página web secundária (`index.html`) montava a tabela com `innerHTML` e inseria nome e matrícula sem escape; um nome com HTML executável (por exemplo uma tag `img` com `onerror`) rodava script no navegador (XSS) | RNF002 (sem requisito de segurança específico na ERS) | Alta | Alta | **Fechado** | Cada célula passa a ser criada com `createElement` e preenchida com `textContent`; o botão de excluir passa a usar `addEventListener` e a matrícula segue codificada na URL (`encodeURIComponent`) | Um teste (abaixo); controle negativo: voltando ao `innerHTML`, 1 teste ficou vermelho |

## Dados complementares do D05 e do D06

| Campo | D05 | D06 |
|---|---|---|
| Severidade e prioridade | Alta e Alta, como classificados pelo grupo no documento da A3 | Alta e Alta, como classificados pelo grupo no documento da A3 |
| Encontrado por | O grupo, na análise da A3 (no documento do grupo, DEF-001) | O grupo, na análise da A3 (no documento do grupo, DEF-002) |
| Onde | `folhadepagamento.py`, validação dos construtores; efeito visível na API (`app.py`) | `index.html`, função que monta a tabela de colaboradores |
| Commit da correção | `f230674` | `f230674` |
| Data da correção | 30/11/2026 | 30/11/2026 |
| Teste que guarda | `test_folhadepagamento.py::TestColaboradores::test_valores_nao_finitos_sao_rejeitados_com_a_regra_do_campo` (seis casos, um por regra RN003 a RN007, com `NaN` e infinito); `test_integracao.py::TestApiFolha::test_valor_nao_finito_e_recusado_e_nada_e_gravado` (`NaN` e `Infinity` pela API: 400 com RN003, lista segue vazia) | `test_integracao.py::TestApiFolha::test_pagina_web_mostra_dados_do_usuario_como_texto` (a página servida não contém `tr.innerHTML`, `${c.nome}` nem `${c.matricula}` e contém `textContent = texto`) |
| Limite da verificação | Medido por teste automatizado | O teste confere o código da página; não executa o script em navegador |

A interface principal (`interface.py`) não usa `ui.html`, `ui.markdown`, `add_body_html`, `v-html` nem `innerHTML` (busca feita no código em 30/11/2026). O D06 não se aplica a ela. Em `index.html` resta `tbody.innerHTML = ""`, que só limpa a tabela e não recebe dado do usuário.

A prioridade de D01 a D04 não consta nas fontes e fica "Não registrada"; o Iago deve preencher antes da entrega. A fonte pedida no enunciado (issues com a etiqueta `bug`) não foi consultada (não medido).

## Situação

| Indicador | Valor |
|---|---:|
| Defeitos registrados | 6 |
| Fechados | 6 |
| Abertos | 0 |
