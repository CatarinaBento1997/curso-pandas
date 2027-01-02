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
- pd.DataFrame({"nome coluna": "valores", "nome coluna": ["valor1", "valor2"]})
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
- f"texto {variavel}": f-string, mete variáveis em texto. {x:02d}: inteiro com 2 dígitos (03).
- Sem o f à frente, as chavetas ficam literais.
- for name, table in tables.items(): - para dicionarios
- df.equals(df2) para comparar se as df são iguais. Para o resultado ser true, é necessário ser igual integralmente, todos os valores devem estar exatamente na mesma posição



## Import excel file
xls = pd.ExcelFile("data/Coffee Shop Sales.xlsx")
print(xls.sheet_names)

- confirmar que os id são únicos
stores = transactions[["store_id", "store_location"]].drop_duplicates()
print(len(stores), stores["store_id"].is_unique)

products = transactions[["product_id", "product_category", "product_type", "product_detail"]].drop_duplicates()
print(len(products), products["product_id"].is_unique)


## Ciclos for (padrões que usei)
- Percorrer uma lista: `for item in items:` (o que está dentro leva recuo).
- Acumulador: `total = 0` antes; `total += x` dentro (igual a `total = total + x`).
- Construir uma lista: `frames = []` antes do ciclo; `frames.append(x)` dentro. A lista criada dentro do ciclo volta a ficar vazia em cada volta.
- Depois do ciclo, a variável do ciclo guarda só a **última** volta (ex.: `new_df`). Os outros resultados estão na lista.
- Soma sem ciclo por extenso: `sum(len(frame) for frame in frames)` ("soma o len de cada frame da lista").
- Se só muda um valor entre blocos repetidos → usar um `for`.

## Ficheiros e pastas
- `import os`: sem isto dá `NameError`.
- `os.listdir("pasta")`: lista só os **nomes** dos ficheiros (sem o caminho). Não garante ordem → `sorted(os.listdir(...))`.
- Para ler: juntar o caminho ao nome (`"pasta/" + name`).
- `os.makedirs("data/monthly", exist_ok=True)`: cria a pasta, sem erro se já existir.
- `df.to_csv("data/x.csv", index=False)`: grava. Método do DataFrame. Sem `index=False` aparece `Unnamed: 0`. Sobrescreve sem avisar (nome fixo num ciclo apaga os anteriores).

## Texto (f-strings)
- `f"texto_{variavel}.csv"`: o `f` à frente deixa meter variáveis em `{}`. Sem o `f`, as chavetas ficam literais.
- `{month:02d}`: inteiro com 2 dígitos (3 → 03).
- Texto + número dá `TypeError`: converter com `str(n)`.

## Datas
- `pd.to_datetime(col)`: texto → datetime. Mais flexível que `astype("datetime64[ns]")` (`format=`, `errors="coerce"`).
- `.dt.month`, `.dt.year`: partes da data (só depois de converter).
- `.dt.month` ignora o ano: confirmar com `.dt.year.unique()`.

## Agregar (groupby)
- `df.groupby("col")[["x"]].sum()`: `[["x"]]` dá DataFrame, `["x"]` dá Series.
- `.groupby(["a", "b"])`: multi-índice. `.reset_index()` passa-o a colunas; `reset_index(drop=True)` deita fora o índice antigo (usar depois de `sort_values`).
- `agg` com nomes: `.agg(nome=("coluna", "função"))`. Nome novo sem aspas, par com aspas, sem chavetas, vírgula entre colunas.
- `agg({"col": [...]})`: várias funções, colunas com 2 níveis. Chave repetida no dicionário: só a última fica, sem erro.
- `"count"` conta não nulos da coluna; `"size"` conta linhas do grupo.
- Verificar sempre: a soma dos grupos tem de bater com o total.

## Comparar números
- Decimais: não usar `==`. `np.isclose(a, b)` ou `round(a, 2) == round(b, 2)`.
- Inteiros (contagens): `==` serve.
- Aspas = texto; sem aspas = variável. Se uma função queixa de dtype, ver se passei texto em vez do valor.

## Selecionar e filtrar
- `df.loc[condição, "coluna"]`: das linhas em que a condição é True, a coluna pedida.
- `df[condição]`: só filtra linhas, todas as colunas.
- `df["col"].isin([a, b])`: método com ponto e parênteses, recebe lista. Typo num valor dá 0 linhas, sem erro.
- `df["col"].between(a, b)`: inclui os dois limites.
- Máscara com `|` que dá o mesmo que uma só condição: testar cada metade com `.sum()`.
- `iloc[1]` devolve Series; `iloc[[1]]` devolve DataFrame de 1 linha.
- `df.sample(n)`: n linhas aleatórias (não confundir com métodos com `__`).

## Criar e mudar colunas
- `df.assign(nova=expr, outra=expr)`: argumentos com nome, sem `{}`. Devolve cópia: guardar.
- Dentro do `assign`/`np.where` usar sempre o mesmo DataFrame (um array sem índice entra por posição).
- `df.rename(columns={"antigo": "novo"})`: sem `columns=` renomeia linhas e não muda nada.
- Ordem: calcular colunas → renomear → remover (`drop`).

## Juntar tabelas
- `pd.concat([df1, df2], ignore_index=True)`: empilha linhas (recebe uma **lista**). Sem `ignore_index` o índice repete-se. Colunas com nomes diferentes ficam separadas, com NaN.
- `a.merge(b, how="left", on="chave")`: acrescenta colunas por chave. `inner` perde linhas sem par; `left` mantém as da esquerda (NaN onde falta par).
- Chave repetida na direita **multiplica** linhas, sem erro. Prevenir com `validate="many_to_one"` (relações: one_to_one, one_to_many, many_to_one, many_to_many).
- `indicator=True`: coluna `_merge` (`both`, `left_only`, `right_only`). `.value_counts()` conta; `.unique()` dá os valores distintos.
- Procurar duplicados: `df[df.duplicated("col", keep=False)]` (`keep=False` inclui a 1.ª ocorrência). Não confiar na mensagem do `validate` para ver todos.
- `concat` junta linhas (mesmos dados partidos em ficheiros). `merge` junta colunas (dados diferentes sobre as mesmas entidades).

## Validar colunas
- `set(a.columns) - set(b.columns)`: colunas que `a` tem a mais do que `b`. Vazio `set()` = iguais.
- `a.columns.tolist()`: lista de nomes, para comparar à vista.

## Verificações que repito
- Depois de um `merge` ou `concat`: `len()` bate com o esperado?
- Depois de agrupar: soma dos grupos = total.
- Depois de gravar: reler o ficheiro e confirmar `shape`.
- Um ciclo que corre sem erro pode fazer o trabalho a menos: verificar o resultado.


## Dicionários e ciclos

```python
tables = {"revenue_by_store": revenue_by_store, "revenue_by_month": revenue_by_month}

for name, table in tables.items():      # .items() dá chave + valor
    table.to_csv(f"data/output/{name}.csv", index=False)
```

- `.items()` só existe em dicionários (numa lista não existe).
- Chave = texto (com aspas), valor = variável (sem aspas).

## Contar linhas

- `len(df)` → número de linhas (usar sempre para contar linhas).
- `df.shape` → `(linhas, colunas)`.
- `df.size` → linhas × colunas (não é o número de linhas!).
- `groupby(...).size()` → linhas por grupo, incluindo nulos.
- `.count()` → só valores não nulos de cada coluna.

## Escolher linhas e colunas (ler e escrever)

```python
df.loc[mask, "coluna"]                  # ler: linhas filtradas, uma coluna
df.loc[mask, ["a", "b"]]                # ler: várias colunas
df.loc[mask, "coluna"] = 0.10           # escrever: só nas linhas da máscara
```

- Nunca `df[mask, "coluna"]`: dá erro. Com linhas **e** colunas, usa `.loc`.
- Várias condições: cada uma entre parênteses e ligadas por `&` ou `|`.
- Se te perderes, guarda a máscara numa variável e testa-a com `.sum()`.

## Valores nulos (NaN)

```python
df.isna().sum()                         # nulos por coluna
(df.isna().mean() * 100).round(1)       # percentagem de nulos
df.drop_duplicates()                    # remove linhas totalmente repetidas
df["col"] = df["col"].fillna(0)         # preencher (guardar o resultado!)
df.dropna(subset=["col"])               # remover linhas com nulo nessa coluna
daily["x"].interpolate()                # série ordenada: preenche entre vizinhos
```

**Regra:** perguntar sempre *o que quer dizer a célula vazia?*

| Significado | O que fazer |
|---|---|
| "Não aconteceu" (sem desconto, sem cupão) | Preencher com valor que o represente (`0`, `"none"`) |
| "Não sei" (email, cidade, quantidade) | Deixar, ou `"Unknown"`, ou dropar se for essencial |
| "Não respondeu" (satisfaction) | Deixar como está (a média ignora os nulos) |

- Preencher uma coluna **numérica** com texto (`"n/a"`) transforma-a em texto. Usar `0`.
- Preencher com a média inventa valores. Evitar quando a ausência tem significado.
- `groupby` descarta as linhas com nulo na **chave** (a receita desaparece dos totais).

## Tipos: datas, números e categorias

```python
pd.to_datetime(s, format="%d/%m/%Y", errors="coerce")   # inválidas viram NaT
s.str.replace(",", ".").astype(float)                   # "12,50" → 12.5
df["status"] = df["status"].astype("category")          # poucas categorias
df["status"].memory_usage(deep=True, index=False)       # comparar memória
pd.read_csv("f.csv", parse_dates=["order_date"])        # o CSV não guarda tipos
## pd.read_csv: most useful arguments

# --- Format of the file ---
pd.read_csv("f.csv", sep=";")                        # separator (default ",")
pd.read_csv("f.csv", decimal=",", thousands=".")     # "1.234,50" -> 1234.5 (float)
pd.read_csv("f.csv", encoding="utf-8")               # try "latin-1" if accents break

# --- Header and column names ---
pd.read_csv("f.csv", header=None)                    # file has no header row (columns 0, 1, 2...)
pd.read_csv("f.csv", header=None, names=["id", "date", "city", "price"])   # no header: give the names
pd.read_csv("f.csv", skiprows=2)                     # skip junk lines at the top
pd.read_csv("f.csv", skipfooter=1, engine="python")  # skip junk lines at the bottom (needs engine="python")

# --- Which rows and columns to read ---
pd.read_csv("f.csv", usecols=["id", "city"])         # only these columns (faster, less memory)
pd.read_csv("f.csv", nrows=1000)                     # only the first 1000 rows (to peek at big files)
pd.read_csv("f.csv", index_col="id")                 # use a column as the index

# --- Dates ---
pd.read_csv("f.csv", parse_dates=["date"])                                 # needs a LIST
pd.read_csv("f.csv", parse_dates=["date"], date_format="%d/%m/%Y")         # exact format (safest)
pd.read_csv("f.csv", parse_dates=["date"], dayfirst=True)                  # day before month

# --- Types ---
pd.read_csv("f.csv", dtype={"id": "int32", "city": "category"})            # set types while reading
pd.read_csv("f.csv", converters={"city": str.upper})                       # apply a function to a column

# --- Missing values ---
pd.read_csv("f.csv", na_values=["n/d", "-", "sem data"])    # extra texts that mean NaN
pd.read_csv("f.csv", keep_default_na=False)                 # empty cells stay "" instead of NaN

# --- Big or messy files ---
for chunk in pd.read_csv("f.csv", chunksize=100_000):       # read in pieces
    ...                                                       # process each chunk
pd.read_csv("f.csv", on_bad_lines="skip")                    # skip rows with the wrong number of fields

# --- Adding columns ---
# read_csv does not add columns by itself:
#   names=[...]        -> only names the columns of a file WITHOUT a header
#   .assign(...)       -> add a new column right after reading
df = pd.read_csv("f.csv").assign(source_file="f.csv")        # e.g. traceability when concatenating files
```

- Datas em texto ordenam-se por ordem alfabética (`"sem data"` vem depois de qualquer data).
- `sum()` sobre texto **junta** os textos, não soma.
- Depois de gravar e reler um CSV, os tipos perdem-se (datas e categorias voltam a texto).
- `NaT` (data inválida) faz o `groupby` descartar a linha. Verificar: total − soma por mês = valor das linhas com `NaT`.

## Reestruturar: melt e pivot_table

```python
long = wide.melt(id_vars=["region", "product"], var_name="month", value_name="sales")

wide_again = long.pivot_table(index=["region", "product"], columns="month",
                              values="sales", aggfunc="sum", margins=True)
```

- Correspondência no Power Query: `melt` = **Unpivot**, `pivot_table` = **Pivot Column**.
- Verificação: linhas do `melt` = linhas antigas × nº de colunas despivotadas.
- `pivot_table` **ordena o índice** alfabeticamente e as colunas também. Para comparar com a original: `reset_index()`, colunas pela ordem original e ordenar as duas por chave antes de `.equals()`.
- `margins=True` acrescenta a linha e a coluna `All` (totais). O total do canto bate com o total geral.
- `wide_again.columns.name = None` só tira a etiqueta `month` do aspeto da tabela.

## apply vs vetorização

```python
def get_discount(row):                  # recebe UMA linha, devolve UM valor
    if row["customer_type"] == "business" and row["quantity"] >= 5:
        return 0.10                     # return em cada ramo!
    elif row["customer_type"] == "retail" and row["quantity"] >= 10:
        return 0.05
    return 0

discount_apply = df.apply(get_discount, axis=1)     # lento:

## SQLite and sqlalchemy

# sqlite3 (built into Python)
con = sqlite3.connect("data/x.db")
df.to_sql("table", con, index=False, if_exists="replace")   # replace = drop and recreate; append = add rows
pd.read_sql("SELECT ...", con)
con.close()                                                  # only at the end

# sqlalchemy (engine manages connections)
engine = create_engine("sqlite:///data/x.db")              # 3 slashes; the file is created on first use
df.to_sql("table", engine, index=False, if_exists="append")
with engine.connect() as conn:                               # closes by itself
    out = pd.read_sql(text("SELECT ... WHERE col = :v"), conn, params={"v": value})

# SQL: order of writing
# SELECT -> FROM -> WHERE -> GROUP BY -> HAVING -> ORDER BY -> LIMIT
# strftime('%Y-%m', date_col) extracts year-month from text dates (SQLite)
# Single value from a query: .iloc[0, 0]

## Notes
- `to_sql` returns the rows it wrote, not the table total: check with SELECT COUNT(*)
- append with different column names -> error; with fewer columns -> NaN in the missing ones
- Never run an append cell twice: it duplicates data
- A column in SELECT outside an aggregate must be in the GROUP BY


# Navigating JSON
data["id"]                  # str, int, bool, None -> final value
data["license"]["name"]     # dict -> one more [] to go inside
data["topics"][0]           # list -> position (or loop with for)

## APIs with requests

import requests

response = requests.get(url, params={"per_page": 5}, timeout=10)   # params are added to the URL; always set a timeout
response.status_code     # 200 ok, 404 not found, 4xx client error, 5xx server error
response.raise_for_status()   # raises HTTPError for 4xx/5xx (WITHOUT it, a 404 does not fail)
data = response.json()   # dict or list

# Errors (order: most specific first, RequestException last)
try:
    response = requests.get(url, timeout=10)
    response.raise_for_status()
    return response.json()
except requests.exceptions.HTTPError as e: ...
except requests.exceptions.Timeout: ...
except requests.exceptions.ConnectionError: ...
except requests.exceptions.RequestException as e: ...

# Navigating JSON
data["id"]                 # str, int, bool, None -> final value
data["license"]["name"]    # dict -> one more key
data["topics"][0]          # list -> position
repos[0]["name"]           # list of dicts -> position, then key
sum(r["stars"] for r in repos)   # sum over a list of dicts

## json_normalize
df = pd.json_normalize(repos)          # list of dicts -> DataFrame
# nested dicts become columns "owner.login"; lists stay in one cell (object)
# a "license" column may remain empty when some values are None
df[["owner.login", ...]].rename(columns={"owner.login": "owner_login"})   # rename needs columns=

## Notes
- Dates ending in "Z" are UTC: pd.to_datetime(col, utc=True)
- Lists can't go to CSV/SQLite as such: ", ".join(list) first
- Never put API keys or tokens in the code (use .env + .gitignore)
- A function with try/except returns None on failure; print(result) to see it (Jupyter hides None)