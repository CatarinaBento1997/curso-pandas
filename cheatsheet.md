# Cheatsheet

## Esqueço-me destas (rever)
- `fillna(0)`: preencher nulos. Devolve cópia, guardar numa variável.
- `.str.title()`: maiúscula em cada palavra. Texto numa Series leva `.str.`

## Armadilhas
- Métodos que devolvem cópia (`sort_values`, `fillna`, `.str.strip`): guardar o resultado, senão o original não muda.
- `["customer"]` é a chave de texto fixa; `[customer]` é a variável. Sem erro, mas resultado errado.
- `>` é estritamente maior (100 não entra); `>=` inclui.
- `return` dentro do `for` devolve logo à primeira volta; fora, no fim.
- `astype(int)` dá erro com NaN: tratar os nulos primeiro.
- Maiúsculas contam: "O" e "o" são diferentes. Normalizar com `.lower()`.
- Não chamar `sum`, `len` ou `list` a variáveis: escondem a função.
- Dinheiro em float: `round(x, 2)` ao mostrar.

## Parênteses
- `[]` cria listas e vai buscar (`names[0]`, `person["name"]`).
- `{}` cria dicionários (`{"name": "Ana"}`).
- `()` chama funções (`print(x)`, `sum(numbers)`).

## Python base
- `for item in items:` percorre uma lista.
- `for i, item in enumerate(items):` posição e valor (começa em 0).
- `def add(a, b): return a + b`: definir e depois chamar.
- `sum(numbers)`, `len(numbers)`: soma e contagem.
- `lst.append(x)`: acrescentar a uma lista.
- `[x for x in values if x > 100]`: filtrar com list comprehension.
- `for key, value in d.items():` percorrer um dicionário.
- `d[key] = value`: criar ou atualizar uma chave.
- `d.get(key, 0)`: valor por defeito se a chave não existir.
- `key in d`: a chave já existe?
- `text.lower().split()`: minúsculas e partir em palavras.
- Group by manual: `totals[k] = totals.get(k, 0) + value`.

## NumPy
- `np.array(list)`: criar a partir de lista.
- `.shape`, `.dtype`, `.ndim`: propriedades.
- `.reshape(2, 3)`: 2 linhas, 3 colunas.
- `np.arange(0, 16, 5)`: de 0 a 15, passo 5.
- `np.linspace(0, 1, 5)`: 5 valores igualmente espaçados.
- `a[0:3]`: 3 primeiros; `a[::2]`: um sim, outro não.
- `m[1, 2]`: linha 1, coluna 2; `m[0, :]`: linha inteira; `m[:, -1]`: última coluna.
- np.isclose(a, b): para comparar dois valores e dar True ou False, se for igual, ou diferente

## Series
- `s.sort_values(ascending=False)`: ordenar do maior para o menor.
- `s.isna().sum()`: contar nulos.
- `s.fillna(0)`: preencher nulos.
- `s.astype(int)`: converter tipo.
- `s > 100`: máscara (True/False); `s[s > 100]`: resultado filtrado.
- `s.mean()`: média.
- `s.str.strip()`, `s.str.title()`: limpar texto.
- (acrescenta aqui o que viste no curso: index por nome, `loc`/`iloc`, etc.)
- .nunique() para contar o numero de valores unicos
- .reset_index(drop=True), para criar novo index e remover a coluna com o index anterior

## DataFrames
- df["nomecoluna"].isin(["valor 1", "valor 2"])
- df["nomecoluna"].between(a, b)
- .query()
- .rename(columns={"nome atual": "Nome novo", "nome atual2": "Nome novo2})
- df.to_csv("caminho", index=False), para nao criar uma coluna nova com indices
- df.assign(novacoluna=expr, outracoluna=expr)
- np.where(condiçao, resultado se verdadeiro, resultado se falso) para situaçoes simples que nao requerem np.select
- np.select(conditions, choices, default="None"), conditions é onde definimos as condiçoes, choices o resultado a atribuir a cada condiçao e default o que retorna nos restantes casos
- df.sample(n) para retornar n registos aleatorios da tabela
- df = df.copy() para trabalhar com uma cópia e nao diretamente os dados
- .agg({"coluna":"function", (...)}) para criarmos varias colunas com funçoes agregadoras sem nome
- .agg(
    nome coluna nova = ("coluna", "function"),
    (...)
) - para criar varias colunas com funçoes agregadoras e com nome especifico
- .agg({"coluna":["sum", "mean"], (...)}) - para criar colunas com mais do que uma funçao agregadora para a mesma coluna base
- pivot_table(
    index= linhas
    columns= colunas
    values= valores
    aggfunc= funçao
)
- .melt(
    ind_vars=linhas
    value_vars=valores 
    var_name=nome da coluna que passou para linhas
    value_name=nome da coluna com valores
)
- .style.background_gradient(cmap="RdYlGn", axis=1) criar heatmap
- df.loc[condição, "coluna"]: das linhas em que a condição é True, a coluna pedida.
- df[condição]: só filtra linhas, todas as colunas.
- df.merge(df2, how="", left on="", right on="", indicator=True, validate=""), indicator acrescenta uma coluna que indica se a linha realizou o merge ou nao (both para merge entre as 2 tabelas, only para merge nao efetuado), validate é um validador para verificar o tipo de relaçao no merge, se é one to one, one to many, many to one ou many to many. se houver duplicados dá erro e diz onde estão os duplicados
- pd.concat(["df", "df2"], ignore_index=True) para fazer append entre duas tabelas e ignore_index=True para criar novo index e remover o antigo
- .join() semelhante ao merge, mas funciona por indices, não por colunas
- df[df.duplicated("col", keep=False)]: todas as linhas com chave repetida (keep=False inclui a 1.ª).
- merge validate: não confiar na mensagem de erro para ver todos; procurar com duplicated().



## Import excel file
xls = pd.ExcelFile("data/Coffee Shop Sales.xlsx")
print(xls.sheet_names)

- confirmar que os id são únicos
stores = transactions[["store_id", "store_location"]].drop_duplicates()
print(len(stores), stores["store_id"].is_unique)

products = transactions[["product_id", "product_category", "product_type", "product_detail"]].drop_duplicates()
print(len(products), products["product_id"].is_unique)