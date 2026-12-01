# Exercícios de Python

Exercícios da semana 1, feitos no notebook `exercicios.ipynb`.

- Ex. 1: ciclo for sobre uma lista
- Ex. 2: função que soma dois números
- Ex. 3: dicionário com nome e idade
- Ex. 4: média de uma lista
- Ex. 5: filtrar valores acima de 100
- Ex. 6: contar palavras numa frase
- Ex. 7: somar valores numa lista de dicionários
- Ex. 8: somar valores por cliente
- Ex. 9: aplicar IVA a uma lista de preços
- Ex. 10: filtrar linhas de uma lista de dicionários (equivalente a Filtrar linhas no Power Query)

# Projeto 1: Relatório Coffee Shop em pandas

Análise de vendas de uma cadeia de cafés com 3 lojas em Nova Iorque, feita em pandas: 149.116 transações entre janeiro e junho de 2023. Dataset público da Maven Analytics ([\[ligação para o dataset\]](https://mavenanalytics.io/data-playground/coffee-shop-sales)).

**Principais resultados**

- **Receita total:** 698.812,33. As 3 lojas estão muito próximas: Hell's Kitchen (236.511,17), Astoria (232.243,91) e Lower Manhattan (230.057,25). A diferença entre a primeira e a última é de cerca de 2,8%.
- **Categorias:** Coffee lidera com 269.952,45 (cerca de 39% da receita), seguida de Tea com 196.405,95 (cerca de 28%) e Bakery com 82.315,64.
- **Evolução mensal:** a receita cai de janeiro (81.677,74) para fevereiro (76.145,19) e sobe todos os meses a seguir, até 166.485,88 em junho, mais do dobro de janeiro.
- **Top produto:** Sustainably Grown Organic Lg (21.151,75), seguido de Dark chocolate Lg (21.006,00) e Latte Rg (19.112,25).

**Grupos Drinks / Food:** para agrupar as 9 categorias criei uma tabela auxiliar e juntei-a com `merge` (validada com `validate="many_to_one"`). Drinks inclui Coffee, Tea, Drinking Chocolate, Loose Tea e Branded; Food inclui Bakery, Flavours, Coffee beans e Packaged Chocolate. Este critério é uma escolha minha (por exemplo, Branded é merchandising e ficou em Drinks por simplificação), e os totais por grupo dependem dele.

**Verificação:** as somas por loja, por categoria e por grupo coincidem com a receita total (698.812,33), e o merge não alterou o número de linhas (149.116).

**Como reproduzir:** o dataset não está no repositório. Descarrega-o na ligação acima, grava-o como `data/coffeeshoptransactions.csv` e corre o notebook `e10_workingwithcoffeesales.ipynb`. Os 3 CSV de resultado ficam em `data/output/`.