# Termo de Homologação

## 1. Identificação

| Campo | Valor |
|---|---|
| Sistema | Financy, Sistema de Folha de Pagamento |
| Versão homologada | ramo `a3/sqlite`, commit `08acd4b` (correções de D05 e D06 no commit `f230674`; teste do RNF004 no `08acd4b`) |
| Data da homologação | 01/12/2026 |
| Referência de requisitos | Documento de Visão e ERS da A1, versão 1.1 |
| Referência de testes | Casos de teste da A1, `09_Homologacao/Testes-de-Aceitacao.md` e execução do `pytest` de 30/11/2026 |
| Equipe | João Vitor Rosiak de O. Baltezan, Mariana F. Hammel da Silva, Iago Ferst Tubiana, Ana Clara S. F. Gomes |

## 2. Resultado

**HOMOLOGADO COM RESSALVAS.**

Todos os requisitos funcionais (RF001 a RF010), as regras de negócio (RN001 a RN008) e os requisitos não funcionais (RNF001 a RNF004) têm implementação no código e evidência de teste ou de verificação. A evidência mais fraca é a de RNF001: a usabilidade não foi medida com usuários (ressalva R1). Não há defeito aberto. As ressalvas restantes (R1 a R4, seção 6) são declarações de escopo e de medição, não defeitos, e não impedem o uso do sistema no escopo acadêmico da A1.

Justificativa do resultado: com o RNF004 coberto por teste, as ressalvas que sobram são limites declarados (cálculo simplificado, sem autenticação, sem teste de carga), mas a usabilidade (RNF001) continua não medida, e por isso o resultado permanece COM RESSALVAS.

## 3. Base da decisão

| Indicador | Valor | Origem |
|---|---|---|
| Testes automatizados | 56 aprovados, 0 reprovados, 27 subtestes aprovados | Execução do `pytest` em 30/11/2026 |
| Cobertura de linhas e ramos | 97% no total (`folhadepagamento.py` 96%, `app.py` 98%, `interface.py` 98%) | `coverage report`, 30/11/2026 |
| Meta de cobertura | 80% (enunciado, item 6.3) | Atingida |
| Cenários de aceitação | 19 executados e aprovados na 3ª execução (30/11/2026); TA-18 conferido no navegador em 26/11/2026 e não repetido; 20 cenários no total | `Testes-de-Aceitacao.md` |
| Defeitos registrados | 6 (D01 a D06) | Seção 5 |
| Defeitos abertos | 0 | Seção 5 |
| Critérios de aceite da A1 | CA001 a CA004 atendidos; CA005 atendido em parte | Seção 7 |

Os 56 testes se distribuem assim (saída da execução de 30/11/2026): `test_folhadepagamento.py` 24, `test_integracao.py` 12, `test_interface.py` 9, `test_telas.py` 11.

## 4. Requisitos, um a um

Convenção: o teste é citado pelo arquivo e pelo nome. TA é o cenário de aceitação. CT é o caso de teste da A1.

### 4.1 Requisitos funcionais

| Requisito | Implementação | Evidência | Situação |
|---|---|---|---|
| RF001 Cadastro de colaborador, matrícula única | `SistemaFolha.cadastrar`; API `POST /api/colaboradores`; tela Novo colaborador | `test_folhadepagamento::test_cadastra_consulta_e_impede_matricula_duplicada`; `test_integracao::test_cadastro_dos_tres_tipos_calcula_a_folha`; `test_telas::test_matricula_repetida_e_recusada_na_hora`; TA-03, TA-04; CT001, CT010 | Atendido |
| RF002 Colaborador padrão | `ColaboradorPadrao` | `test_folhadepagamento::test_colaborador_padrao_calcula_salario_e_descontos`; TA-03; CT002 | Atendido |
| RF003 Colaborador comissionado | `ColaboradorComissionado` | `test_folhadepagamento::test_colaborador_comissionado_calcula_salario_bruto`; TA-05 (bruto 2.500, líquido 2.250); CT003, CT017 | Atendido |
| RF004 Colaborador por produção (salário base + quantidade x valor) | `ColaboradorProducao` | `test_folhadepagamento::test_colaborador_producao_calcula_salario_bruto`; `test_telas::test_cadastra_colaborador_por_producao`; TA-06 (bruto 6.500, INSS 650, IRRF 438,75, líquido 5.411,25); CT004, CT018. D01 e D04 fechados | Atendido |
| RF005 Consulta de colaboradores, com mensagem quando não há colaborador | `SistemaFolha.consultar`; API `GET`; tela Colaboradores com busca | `test_integracao::test_consulta_individual`; `test_folhadepagamento::test_relatorios_informam_quando_nao_ha_colaborador`; `test_telas::test_lista_mostra_colaboradores_e_valores`; TA-02, TA-07, TA-12; CT005 | Atendido |
| RF006 Cálculo de salário (bruto, conforme o tipo) | `calcular_salario_bruto` em cada classe | Os três testes de cálculo de RF002 a RF004; TA-05, TA-06; CT006, CT017, CT018 | Atendido |
| RF007 Geração da folha de pagamento individual | `gerar_folha_individual`; API `GET /api/colaboradores/<matrícula>`; tela Folha individual | `test_folhadepagamento::test_relatorio_individual_contem_salario_e_identificacao`; `test_telas::test_folha_individual`; TA-16; CT007 | Atendido |
| RF008 Emissão de resumo da folha | `emitir_resumo_folha`; tela Resumo da folha | `test_integracao::test_resumo_consolidado_bate_com_os_casos_de_teste`; `test_interface::test_resumo_da_folha_por_tipo`; `test_interface::test_total_e_a_soma_das_linhas_em_centavos`; `test_telas::test_resumo_da_folha`; TA-14 (bruto 12.000, INSS 1.200, IRRF 641,25, líquido 10.158,75); CT008, CT019 | Atendido |
| RF009 Manutenção de cadastros (alteração e exclusão) | `alterar`, `excluir`; API `PUT` e `DELETE`; telas | `test_folhadepagamento::test_altera_cadastro_e_recalcula_folha`; `test_folhadepagamento::test_exclui_colaborador_e_rejeita_matricula_inexistente`; `test_integracao::test_alteracao_recalcula_e_persiste`; `test_integracao::test_exclusao_remove_e_persiste`; `test_telas::test_altera_cadastro`; `test_telas::test_excluir_pela_tabela_com_confirmacao`; TA-11, TA-12, TA-15 (P01 de 3.000 para 3.500, líquido 2.913,75); CT009. D02 fechado | Atendido |
| RF010 Descontos e salário líquido (INSS 10%, IRRF 7,5% acima de R$ 2.259,20) | `calcular_inss`, `calcular_irrf`, `calcular_salario_liquido` em `folhadepagamento.py` | `test_folhadepagamento::test_colaborador_padrao_calcula_salario_e_descontos`; `test_folhadepagamento::test_nao_calcula_irrf_abaixo_do_limite`; valores de TA-05, TA-06, TA-14 | Atendido, com a limitação R2 |

Observação sobre RF010: o texto da A1 usado nesta conferência lista RF001 a RF009 e não contém RF010. RF010 consta na ERS v1.1 segundo o `Relatorio-Final-de-Qualidade.md`. O PDF da ERS não foi reaberto. As taxas de INSS e IRRF foram conferidas no código.

### 4.2 Regras de negócio

| Regra | Onde é aplicada | Evidência | Situação |
|---|---|---|---|
| RN001 Matrícula única | `SistemaFolha.cadastrar`; restrição do banco | `test_cadastra_consulta_e_impede_matricula_duplicada`; `test_banco_recusa_dado_invalido_gravado_por_fora_do_sistema`; `test_matricula_obrigatoria_e_unica`; TA-04; CT010 | Atendida |
| RN002 Nome obrigatório | Construtor de `Colaborador` | `test_nome_vazio_e_rejeitado`; `test_nome_obrigatorio`; TA-08; CT011 | Atendida |
| RN003 Salário base não negativo | `validar_nao_negativo`, nos três tipos | `test_valores_negativos_sao_rejeitados` (subtestes); `test_valor_negativo_e_recusado`; TA-09; CT012 | Atendida |
| RN004 Vendas não negativas | `ColaboradorComissionado` | `test_valores_negativos_sao_rejeitados` (subtestes); CT013 | Atendida |
| RN005 Comissão não negativa | `ColaboradorComissionado` | `test_valores_negativos_sao_rejeitados` (subtestes); CT014 | Atendida |
| RN006 Quantidade produzida não negativa | `ColaboradorProducao` | `test_valores_negativos_sao_rejeitados` (subtestes); CT015 | Atendida |
| RN007 Valor por unidade não negativo | `ColaboradorProducao` | `test_valores_negativos_sao_rejeitados` (subtestes); CT016 | Atendida |
| RN008 Cálculo automático | Métodos de cálculo; a prévia da tela usa o próprio domínio | `test_resumo_consolidado_bate_com_os_casos_de_teste`; `test_monta_os_tres_tipos_com_os_valores_da_ers`; TA-05, TA-06, TA-14; CT006, CT017, CT018 | Atendida |

As regras RN003 a RN007 também recusam NaN e infinito (D05). Teste: `test_valores_nao_finitos_sao_rejeitados_com_a_regra_do_campo`.

### 4.3 Requisitos não funcionais

| Requisito | Implementação | Evidência | Situação |
|---|---|---|---|
| RNF001 Interface amigável e intuitiva | Interface web NiceGUI (menu lateral, validação ao digitar, campos obrigatórios marcados, confirmação de exclusão, prévia do cálculo) e menu de terminal | `test_telas.py` (11 testes de tela); TA-17; TA-18 (conferido no navegador em 26/11/2026) | Atendido, sem medição de usabilidade com usuários (R1) |
| RNF002 Validar antes de calcular | Construtores do domínio, API (400 em entrada inválida) e interface | `test_erros_de_validacao_respondem_400`; `test_entradas_malformadas_respondem_400`; `test_ler_float_tenta_novamente_apos_entrada_invalida`; `test_ler_int_tenta_novamente_apos_entrada_invalida`; TA-08, TA-09, TA-10, TA-13 | Atendido |
| RNF003 Persistência | SQLite `financy.db`; esquema em `06_Banco_Dados/criar_banco.sql`; regras repetidas como restrições do banco | `test_salva_e_recarrega_todos_os_tipos_de_colaborador`; `test_alteracao_mantem_a_ordem_de_cadastro`; `test_banco_recusa_dado_invalido_gravado_por_fora_do_sistema`; `test_migra_json_antigo_uma_vez_e_producao_sem_salario_base_vale_zero`; `test_banco_corrompido_exibe_aviso`; CT020. D03 fechado | Atendido |
| RNF004 Novos tipos sem alterar cálculos | Classe abstrata `Colaborador`; apenas `calcular_salario_bruto` e `to_dict` são abstratos; INSS, IRRF e líquido são herdados | `test_folhadepagamento::TestExtensibilidade::test_tipo_novo_herda_descontos_sem_alterar_os_existentes`: cria `ColaboradorEstagiario` herdando `Colaborador`, sem alterar as classes existentes; para bolsa de 3.000 confere INSS 300, IRRF 202,50 e líquido 2.497,50; `ColaboradorPadrao` segue com líquido 2.497,50 e valor negativo é recusado. Controle negativo: zerar o INSS na classe base deixa o teste vermelho | Atendido |

## 5. Defeitos

| ID | Resumo | Estado | Verificação |
|---|---|---|---|
| D01 | Produção sem salário base | Fechado | CT R01 em domínio, API e tela; controle negativo: 4 testes vermelhos |
| D02 | Sem alteração de cadastro | Fechado | P01 alterado dá 2.913,75; controle negativo: 4 testes vermelhos |
| D03 | Persistência em JSON em vez de SQLite | Fechado | Migração para SQLite; controles negativos descritos no registro |
| D04 | Teste de produção com valor errado | Fechado | O teste confere o CT R01 completo |
| D05 | Valores não finitos aceitos: NaN devolvia o erro falso de matrícula repetida e Infinity era gravado | Fechado no commit `f230674` | Testes de domínio e de API; controle negativo: 9 testes vermelhos |
| D06 | `index.html` inseria nome e matrícula com `innerHTML`, permitindo script | Fechado no commit `f230674` | `test_pagina_web_mostra_dados_do_usuario_como_texto` (confere o texto do `index.html`; não executa o navegador); controle negativo: 1 teste vermelho |

D05 e D06 foram encontrados pelo grupo durante a A3. Defeitos abertos na data deste termo: nenhum.

## 6. Ressalvas

| ID | Ressalva | Efeito | Encaminhamento |
|---|---|---|---|
| R1 | RNF001 não foi medido com usuários. A evidência é funcional: validação ao digitar, campos obrigatórios marcados, confirmação de exclusão. | "Amigável" é julgamento, não medição. Usabilidade: não medida | Declarada |
| R2 | INSS e IRRF seguem o modelo simplificado da A1: INSS de 10% sobre o bruto e IRRF de 7,5% sobre (bruto menos INSS) acima de R$ 2.259,20, em faixa única. O próprio código os descreve como simplificados para fins acadêmicos. | Não representa as tabelas progressivas reais. Não serve para folha real | Declarada. Fora do escopo da A1 |
| R3 | A cobertura mede linhas e ramos de `folhadepagamento.py`, `app.py` e `interface.py`. As linhas descobertas estão listadas na saída do `coverage report`. Não houve teste de carga, de concorrência nem de segurança além do D06. | O resultado vale para uso individual em máquina local | Declarada |
| R4 | O sistema não tem autenticação nem controle de acesso, e o SQLite atende a um usuário por vez. | Adequado ao escopo acadêmico; inadequado para produção multiusuário | Declarada. Não é requisito da A1 |

## 7. Critérios de aceite da A1

| Critério | Exigência (A1; CA001 a CA004 obrigatórios) | Situação | Base |
|---|---|---|---|
| CA001 Requisitos | 100% dos requisitos funcionais implementados e operacionais | Atendido | Seção 4.1 |
| CA002 Regras de negócio | Aprovação em todos os cenários de teste | Atendido | 56 testes e 19 cenários de aceitação executados e aprovados (TA-18 conferido em 26/11) |
| CA003 Acurácia | O relatório exibe com precisão os cálculos | Atendido | Valores de CT017, CT018 e CT019 conferidos em domínio, API e tela |
| CA004 Persistência | Salvamento e restauração com sucesso | Atendido | `test_salva_e_recarrega_todos_os_tipos_de_colaborador`; CT020 |
| CA005 Qualidade da arquitetura (importante) | Aplicação total dos diagramas de UML | Atendido em parte | O código segue a hierarquia de classes da A1 (classe abstrata e três tipos). A conferência contra cada diagrama UML não foi medida nesta execução |

## 8. Como reproduzir a verificação

Dentro de `05_Codigo_Fonte`:

```
pip install -r requirements.txt -r requirements-dev.txt
python -m coverage run --branch --source=folhadepagamento,app,interface -m pytest -v
python -m coverage report -m
```

Execução de 30/11/2026 (data do arquivo de saída; não repetida em 01/12): 56 aprovados e 27 subtestes aprovados, em 7,10 s.

## 9. Declaração

Os signatários declaram que o Financy, na versão identificada na seção 1, atende aos requisitos listados na seção 4, com as ressalvas R1 a R4 da seção 6, e que não há defeito aberto na data deste termo.

## 10. Assinaturas

Data: 01 / 12 / 2026

| Nome | Função | Assinatura | Data |
|---|---|---|---|
| João Vitor Rosiak de O. Baltezan | Desenvolvimento | | |
| Mariana F. Hammel da Silva | Requisitos, UML e escrita | | |
| Iago Ferst Tubiana | Gestão e qualidade | | |
| Ana Clara S. F. Gomes | Testes de aceitação e homologação | | |
| Professor(a) responsável | Avaliação | | |
