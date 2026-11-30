# Roteiro da apresentação da A3: Financy

Duração-alvo: 12 a 15 minutos. Cada pessoa fala nos slides marcados no rodapé ("Fala: ...").

| Slides | Quem | Tempo | O que dizer |
|---|---|---|---|
| 1 e 2 | Ana | 2 min | Apresenta a equipe e o problema: folha de três tipos de colaborador. Lê a tabela com os três exemplos dos casos de teste da A1 e a regra do INSS e do IRRF. |
| 3 | Mariana | 1,5 min | O que a revisão do código encontrou: produção sem salário base, sem alteração de cadastro, JSON no lugar do SQLite, teste que passava com o valor errado e relatório que dizia "0 defeitos". Cada linha virou uma correção. |
| 4 a 10 | João | 5 min | Arquitetura em três camadas. Mostra as quatro telas: colaboradores, novo colaborador, folha da R01 (6.500 de bruto, 5.411,25 de líquido, igual ao CT da A1) e resumo. Mostra o banco com as regras como restrições. Fecha com os 56 testes e os 97% de cobertura. Se der tempo, abre o sistema ao vivo com o `executar.bat`. |
| 11 e 12 | Iago | 2 min | Registro de defeitos: seis encontrados e seis corrigidos. D05 e D06 foram achados pelo grupo na A3. Explica o controle negativo: desfazer a correção de propósito e ver o teste falhar. |
| 13 | Ana | 1,5 min | Testes de aceitação (19 aprovados em 30/11, 20 no total) e o resultado do termo: homologado com ressalvas de escopo (cálculo simplificado, sem login, usabilidade não medida com usuários). Conta a história do TA-06: reprovado com o código antigo e aprovado depois da correção. |
| 14 | Mariana | 1 min | Lições aprendidas. |
| 15 | Todos | — | Perguntas. |

## Perguntas prováveis do professor

| Pergunta | Resposta curta |
|---|---|
| Como vocês garantem que o cálculo da produção está certo? | O teste usa o CT R01 da A1 (1.500 + 500 × 10) e confere bruto, INSS, IRRF e líquido. Tirando o salário base do cálculo, 4 testes ficam vermelhos. |
| Por que a regra está no código e no banco? | O código valida antes de salvar. O banco recusa até um dado gravado por fora do sistema. Há um teste que grava direto no arquivo e confere a recusa. |
| De onde vem a cobertura de 97%? | `coverage run --branch -m pytest`, medido sobre app.py, folhadepagamento.py e interface.py, contando linhas e ramos. A meta do PGQ é 80%. |
| O que é o "NaN" do D05? | "Não é um número". Ele passava pela checagem de valor negativo e aparecia para o usuário como "matrícula repetida", uma mensagem falsa. O infinito era gravado no banco. Agora os dois são recusados com a regra do campo. |
| O que era o D06? | A página web antiga montava a tabela juntando o nome digitado dentro do HTML. Um nome com código HTML executaria um script. Agora o nome entra como texto. |
| Como executar? | `07_Executavel/executar.bat` no Windows, ou `executar.sh` no Linux e no macOS. Depois, abrir http://localhost:8080. |
