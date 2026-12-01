# Falas da apresentação (8 slides, cerca de 8 minutos)

| Slide | Quem | Tempo |
|---|---|---|
| 1 e 2 | Ana | 1,5 min |
| 3 | Mariana | 1 min |
| 4 e 5 | João | 2 min |
| 6 | Iago | 1,5 min |
| 7 | Mariana | 1 min |
| 8 | Todos | perguntas |

## 1. Capa: Ana

"Somos a Ana, o Iago, o João e a Mariana. Vamos apresentar o Financy, um sistema de folha de pagamento: o problema, como revisamos, a solução, os resultados e a conclusão."

## 2. Problema e objetivo: Ana

"O sistema calcula o salário de três tipos de colaborador: o padrão, que tem salário fixo; o comissionado, que ganha um fixo mais uma porcentagem das vendas; e o de produção, que ganha um fixo mais o valor de cada peça produzida. De todos é descontado 10% de INSS e, quando o salário, já sem o INSS, passa de 2.259 reais, também o imposto de renda. Os valores dos cards são os exemplos que definimos na A1."

## 3. Metodologia, revisão da A1: Mariana

"Na A3 revisamos o código que fizemos e achamos quatro problemas. O mais grave: o salário de produção era calculado sem o salário fixo. Também faltava alterar um cadastro, os dados estavam em arquivo e não em banco, e um teste aprovava o valor errado. Os quatro foram corrigidos."

## 4. Solução, arquitetura: João

"O sistema tem três camadas. Em cima, as telas. No meio, as regras da folha: o cálculo fica em um lugar só, então todas as telas mostram o mesmo resultado. Embaixo, o banco SQLite, que recusa dado inválido, como salário negativo."

## 5. A tela: João

"Esta é a tela de colaboradores. O destaque é a Rita, o nosso caso de teste da A1: 1.500 de fixo mais 500 peças a 10 reais. O sistema mostra 5.411,25 de líquido, exatamente o valor que a A1 previa."

Opcional: abrir o sistema ao vivo com o `executar.bat`.

## 6. Resultados: Iago

"São 56 testes automáticos, todos passando, e eles cobrem 97% do código. A meta do nosso plano era 80%. Encontramos seis defeitos, dois deles pelo próprio grupo nesta etapa, e os seis estão corrigidos. Para provar que os testes funcionam, desfizemos cada correção de propósito e os testes ficaram vermelhos."

## 7. Conclusão: Mariana

"Os 20 cenários de aceitação foram aprovados e o sistema foi homologado, com ressalvas de escopo: o cálculo é simplificado e não há login. Aprendemos três coisas: um requisito mal lido atravessa o código e o teste; número em relatório precisa de medição; e teste só vale se falha quando o defeito volta."

## 8. Encerramento: todos

"Obrigado. Alguma pergunta?"

## Se o professor perguntar

| Pergunta | Resposta |
|---|---|
| Como sabem que o cálculo está certo? | O teste usa o caso da Rita (R01) da A1. Se tirarmos o salário fixo do cálculo, 4 testes falham. |
| Por que validar no código e no banco? | O código avisa o usuário. O banco é uma segunda barreira, que recusa até dado gravado por fora do sistema. |
| De onde vêm os 97%? | Da ferramenta coverage, rodando os 56 testes. Ela conta as linhas e os caminhos do código que foram executados. |
| Quais foram os dois defeitos achados na A3? | O sistema aceitava "NaN" (um valor que não é número) e a página web antiga podia executar código digitado no campo nome. Os dois foram corrigidos e têm teste. |
| Por que "com ressalvas"? | São limites de escopo combinados: imposto simplificado, sem login e sem teste com usuários reais. Não há defeito aberto. |
| Como executar? | `07_Executavel/executar.bat` e abrir http://localhost:8080. |
