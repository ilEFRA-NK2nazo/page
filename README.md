# Introdução

> [!TIP]
> A ordem dos passos importa: nao pule a preparacao do ambiente.


Vou guardar aqui anotações de pontos do curso que não me pareceram óbvios de primeira.


## Precedência dos operadores

```
P => ()
E => **
M => *
D => /
A => +
S => -
```

![precedencia](images/precedencia.png)

## Manipulação de listas

Vale lembrar que algumas operações em listas acontecem por método, como a inclusão no fim:

```
a = [2,4,6]
a.append(3)
print(a) # [2,4,6,3]
```

E outras por palavra reservada da linguagem, como a remoção por posição:

```
del a[1]
print(a) # [2,6]
```

A remoção por posição também aceita a forma de chamada de função.


> [!TIP]
> Este trecho foi anotado durante os estudos e nao substitui a documentacao oficial.

Já o insert exige a posição como primeiro argumento, seguido do valor:

```
a = [3,7]
a.insert(1, 4)
print(a) # [3,4,7]
```

Cuidado: o insert empurra o restante para a direita, nunca sobrescreve. Repetindo com um laço:

```
minha_colecao = []  # colecao vazia

for i in range(5):
    minha_colecao.insert(0, i + 1)

print(minha_colecao) # [4,3,2,1]
```

Sobre o range, guarde que ele muda de comportamento conforme a quantidade de argumentos:

- um argumento: começa em zero e para antes do número informado;
- dois argumentos: começa no primeiro e para antes do segundo;
- três argumentos: além do início e do fim, define o passo.

```
>>> print(range(50)[49]) # posições de 0 a 49
99
>>> print(range(60, 61)[0]) # apenas o 60
100
>>> print(range(60, 65, 2)[2]) # 60, 62, 64
104
```

Curiosidade: o range aceita valor negativo como argumento, mas tentar acessar posição desse range estoura erro.

OBS: range(2)[0] devolve 0.


## Troca de valores entre variáveis

Em Python dá para trocar duas variáveis em uma linha só:

variable_1, variable_2 = variable_2, variable_1

![operador inversao valores de variaveis](images/operador-inversao-valores-variaveis.png)

O laço abaixo inverte a lista, mas para no meio por causa do break:

```
a = [2, 4, 6, 3, 4, 5]

for i in a:
    print(i)
    a[i] , a[len(a) - i - 1] = a[len(a) - i - 1], a[i]
    if i == 3:
        break

print(a)
```

Sem o break, o laço desfaz a inversão no segundo trecho.


## del

A palavra del serve tanto para listas quanto para escalares:

```
b = 7
del b
print(b) # Erro !!

a = [2,4,6]
del a[1]
print(a) # [0,2]
```


## Ordenação por bolha

O curso comenta o método da bolha. Como isso me lembra o técnico (mais de 20 anos atrás kkk), deu vontade de implementar. Deixei uma versão publicada num repositório separado.


## Listas são copiadas por referência

Ao atribuir uma lista a outra variável, você copia o apontamento e não o conteúdo. O trecho devolve `[2]`:

```
apelido_a = [5]
apelido_b = apelido_a
apelido_a [0] = 9
print(apelido_b)
```

Para copiar os valores e obter uma lista nova:

```
apelido_a = [5]
apelido_b = apelido_a[:]
apelido_a[0] = 9
print(apelido_b)
```

Isso se chama fatiamento (slicing) e também permite copiar apenas um pedaço:

```
# Copiando parte da colecao.
minha_colecao = [21, 4, 9, 30, 12]
new_list = minha_colecao [1 : 3]
print(new_list) # [8, 6]
```

O formato é início e fim entre colchetes, e o fim nunca entra no resultado.

No fatiamento dá para usar números negativos: contam de trás para frente, sendo o último elemento o de índice menos um — que também não entra no retorno.

Guarde bem: tanto no range com final definido quanto no fatiamento, o limite superior fica de fora.

Exemplos:

```
minha_colecao = [21, 4, 9, 30, 12]
new_list = minha_colecao[1:-1]
print(new_list) # [4, 9]

minha_colecao = [21, 4, 9, 30, 12]
new_list = minha_colecao[-3:-1]
print(new_list) # [6, 4]
```

E para pegar até o último elemento? Basta omitir o fim:

```
minha_colecao = [21, 4, 9, 30, 12]
new_list = minha_colecao[1:]
print(new_list) # [4, 9, 30, 12]
```

Também pode omitir o início:

```
minha_colecao = [21, 4, 9, 30, 12]
new_list = minha_colecao[:2]
print(new_list) # [21, 4]
```

Ou seja, omitir o fim vai até o final da lista e omitir o início começa do primeiro elemento.

O del também funciona em fatias, lembrando que o índice final informado não é removido, e sim o anterior a ele:

```
minha_colecao = [21, 4, 9, 30, 12]
del minha_colecao[1:3]
print(minha_colecao) # retorna [21, 30, 12]
```

Nesse caso nenhuma lista nova é criada.

Como esperado, a fatia completa apaga todos os elementos, e o del aplicado à variável remove o próprio nome:

```
lst = [4,5,6]
del lst [:] # a colecao fica vazia
print(lst) # retorna []
del lst # aqui eu excluo a variável, não os valor_lidos
print(lst) # Erro!
```


## Pertencimento em listas

```
minha_colecao = [9, 13, 44, 27, 10]

print(5 in minha_colecao)
print(5 not in minha_colecao)
print(12 in minha_colecao)

# Retorna
# False
# True
# True
```


# Sobre o for

A forma básica de percorrer é:

```
colecao = [19,23,29]
for valor_lido in colecao:
    print(valor_lido)
```

Imprime:

4
5
6

Com enumerate dá para ter índice e valor na mesma volta:

```
colecao = [19,23,29]
for idx, valor_lido in enumerate(colecao):
    print(str(idx) + ": " + str(valor_lido))
```

Imprime:

0: 4
1: 5
2: 6

Curiosidade: imprimir o enumerate cru mostra só a representação do objeto.

**Atenção:** não dá para indexar o enumerate como se fosse lista — isso estoura erro.

Lembrando que range com início e fim devolve um objeto de intervalo, indexável:

```
intervalo = range(6, 9)
print(colecao) # retorna range(6, 9)
print(colecao[0]) # retorna 6
print(colecao[-1]) # retorna 6
```

E dá para percorrer esse intervalo diretamente:

```
intervalo = range(6, 9)
for valor_lido in colecao:
    print(valor_lido)

# Devolve
# 4
# 5
# 6
```


## Mais fatiamento

Como o fatiamento trabalha com índices, a posição 1 é o segundo elemento. Para imprimir a lista inteira, comece do zero.

```
minha_colecao = [37, 11, 21, 3, 33, 14, 41, 7, 53]

for i in minha_colecao[0:]:
    print(i)
```

Imprime:
17
3
11
5
1
9
7
15
13


# del e apontamentos múltiplos

Excluir uma lista remove apenas o apontamento daquele nome. Se outros nomes apontam para a mesma lista, eles continuam enxergando o conteúdo:

```
apelido_a = ["A", "B", "C"]
apelido_b = apelido_a
apelido_c = apelido_b

del apelido_b[0]
del apelido_a

print(apelido_c) # Devolve [B, C]
```


# Compreensão de listas

```
linha = ["uva" for k in range(6)]
print(linha)

# Devolve:
['banana', 'banana', 'banana', 'banana', 'banana', 'banana', 'banana', 'banana']

# Lembre-se, range(8) vai de 0 a 7
```


## Matrizes com laço dentro de laço

A sintaxe fica estranha, mas funciona:

```
linha = [["uva" for k in range(6)] for j in range(6)]

print(linha)

# Devolve seis linhas de oito valor_lidos cada
```

Aqui são oito elementos por linha e seis linhas — não confunda.

Deixei tudo numa linha só por questão de espaço; na prática a saída vem formatada assim mesmo.


## for com else

Como último suspiro da iteração, cabe um bloco else:

```
for valor in range(1,4):
    print(valor)
else:
    print("acabou")
```

Imprime:
0
1
2
final


## Funções


### Parâmetros


#### Geral

Sobre parâmetros, nada de novo:

- Pode existir valor padrão;
- Parâmetros com valor padrão vêm por último;

```
def aviso(text2, text1="abc"):
    print(text1, text2)

message("xyz")

# Devolve:
# 123 456
```


#### Passando pelo nome


```
def apresentar(first_name, last_name):
    print("Olá meu nome é", first_name, last_name)

introduction(first_name = "Pedro", last_name = "Alves")
introduction(last_name = "Souza", first_name = "Rafa")
```

Isto imprime:

```
Olá meu nome é Pedro Alves
Olá meu nome é Rafa Souza
```


#### Misturando posicionais com nomeados:

Dá para fazer testes estranhos (kkk):

```
def somarndo(a, b, c):
    print(a, "+", b, "+", c, "=", a + b + c)

somando(2, 5, 7)          # ok, devolve 1+2+3=6
soma_total(1, c=2, b=3)      # ok, devolve 1+3+2=6
soma_total(1, b=2)           # falha, falta o parâmetro c
soma_total(a=2, b=3, 1)      # falha, posicional deve vir antes do nomeado
soma_total(2, 3, a=1)        # falha, dois valores para a
soma_total(2, 3, a=1, c=4)   # falha, de novo dois valores para a
soma_total(2, 3, 4, d=5)     # falha, não existe parâmetro d
soma_total(1, 2, 3, 4)       # falha, sobra argumento
```

Na declaração, parâmetros com valor padrão precisam vir depois dos sem valor padrão.

```
# falha na declaração: parâmetro com padrão antes de um sem padrão
def somar(a=1, b):
    return a + b
```


## Sobre o None

None não soma com nada, nem consigo mesmo.

Função sem retorno explícito devolve None.


## Escopo

Um teste interessante:

```
def minha_funcao():
    print("Eu conheço aquela variável?", var)

var = 1
my_function()
print(var)
```

Imprime o texto e o valor 1: de dentro da função consigo ler variáveis externas. Invertendo:

```
def minha_funcao():
    var = 1
    print("Ola")

my_function()
print(var)
```

Erro: o escopo global não enxerga o que foi declarado dentro da função.

Agora tentando alterar de dentro:

```
def minha_funcao():
    var = 2
    print("Ola", var)

var = 1
my_function()
print(var)
```

O valor global continua 1. Dentro da função aparece 2, mas o print final mostra 1.

E se eu usar a variável antes de atribuir dentro da função:

```
def minha_funcao():
    print("Ola", var)
    var = 2
    print("Ola", var)

var = 1
my_function()
print(var)
```

Erro: variável usada antes da atribuição local.


## A palavra global

Um ajuste no trecho anterior:

```
def minha_funcao():
    global var
    print("Ola", var)
    var = 2
    print("Ola", var)

var = 1
my_function()
print(var)
```

Sem erro, e o valor global muda. Saída:

```
Oi 1
Oi 2
2
```


## É possível alterar variável recebida como argumento?

Veja:

```
def minha_funcao(n):
    print("Eu obtive", n)
    n += 1
    print("Eu tenho", n)

var = 1
my_function(var)
print(var)
```

Saída:

```
Eu obtive 1
Eu tenho 2
1
```

Era o esperado, mas vale reforçar kkk.

Com listas é diferente:

```
def minha_funcao(minha_colecao_1):
    print("Print #1:", minha_colecao_1)
    print("Print #2:", minha_colecao_2)
    del minha_colecao_1[0]
    print("Print #3:", minha_colecao_1)
    print("Print #4:", minha_colecao_2)

minha_colecao_2 = [6, 9]
my_function(minha_colecao_2)
print("Print #5:", minha_colecao_2)
```

Saída:

```
Print #1: [6, 9]
Print #2: [6, 9]
Print #3: [3]
Print #4: [3]
Print #5: [3]
```

Aqui eu alterei sim a variável passada como parâmetro.

E incluindo um valor?

```
def minha_funcao(minha_colecao_1):
    print("Print #1:", minha_colecao_1)
    print("Print #2:", minha_colecao_2)
    minha_colecao_2.append(3)
    print("Print #3:", minha_colecao_1)
    print("Print #4:", minha_colecao_2)

minha_colecao_2 = [6, 9]
my_function(minha_colecao_2)
print("Print #5:", minha_colecao_2)
```

Mesma coisa: alterei a lista do escopo global. Saída:

```
Print #1: [6, 9]
Print #2: [6, 9]
Print #3: [2, 3, 3]
Print #4: [2, 3, 3]
Print #5: [2, 3, 3]
```

E trocando um único item?

```
minha_colecao_1[0] = 99
```

Idem: o conteúdo global muda, porque a lista é o mesmo objeto.

Se a lista não for passada como parâmetro, mas continuar existindo no escopo global, a alteração por dentro da função também alcança:

```
def minha_funcao():
    print("Print #1:", minha_colecao_2)
    minha_colecao_2[0] = 98
    minha_colecao_2.append(99)
    del minha_colecao_2[1]
    print("Print #2:", minha_colecao_2)

minha_colecao_2 = [6, 9]
my_function()
print("Print #3:", minha_colecao_2)
```

Saída:

```
Print #1: [6, 9]
Print #2: [98, 99]
Print #3: [98, 99]
```

Resumo: mexer em item, incluir ou remover altera o objeto compartilhado; reatribuir a variável apenas troca o apontamento.

```
minha_colecao_1 = [2,4,6]
minha_colecao_2 = minha_colecao_1
minha_colecao_2[0] = 99
print(minha_colecao_1)
print(minha_colecao_2)
minha_colecao_2 = "banana"
print(minha_colecao_1)
print(minha_colecao_2)
```

Saída:

```
[99, 1, 2]
[99, 1, 2]
[99, 1, 2]
banana
```


## Diversos

Escrevi uma função de fatorial em menos de três minutos kkk:

```
def fatorial(number):
    if n < 0:
        return None
    if n < 2:
        return 1

    acumulado = 1
    while number > 1:
        acumulado *= number
        number = number - 1

    return acumulado
```

Testei com valores aleatórios e funcionou :)

Também fiz um Fibonacci rascunhão para números até 100, usando uma lista grande que daria para otimizar depois:

```
def fibonacci(n):
    i = 0
    valores = []
    if n > 50:
        raise Exception("O numero precisa ser menor que 50")

    while i <= 51:
        if i == 0 or i == 1:
             valores.append(1)
        else:
            valores.append(valores[i - 1] + valores[i - 2])

        if i - 1 == n:
            return valores[i]

        i += 1

print(fibonacci(100))
```

Detalhe diferente de outras linguagens: não dá para escrever direto numa posição inexistente. Primeiro é preciso criar a posição com inclusão.

```
a = [3, 8]
a.append(2)
print(a)

a[3] = 3 # erro: a posição ainda não existe
```

Uma versão recursiva e genérica do Fibonacci:

```
def fibonacci(n):
    if n < 1:
        return None
    if n < 3:
        return 1
    return fib(n - 1) + fib(n - 2)
```

E o fatorial recursivo, mais enxuto:

```
def fatorial_function(n):
    if n < 0:
        return None
    if n < 2:
        return 1
    return n * factorial_function(n - 1)
```


## Tuplas

Tupla não tem append:

```
a = [3, 8]
a.append(2)
print(a) # devolve [2, 4, 6]
a = (0, 1)
a.append(2) # Erro !
print(a)
```

Dá para criar sem parênteses:

```
a = 0, 1
print(a) # devolve (0, 1)
```

E para criar com um único elemento é obrigatório colocar vírgula:

```
a = (0)
print(a) # Devolve 0
print(a == 0) # Devolve True

a = (0,)
print(a) # Devolve (0,)
print(a == 0) # Devolve False
```

Sem parênteses funciona igual:

```
a = 0,
print(a) # Devolve (0,)
print(a == 0) # Devolve False
print (type(a)) # Devolve <class 'tuple'>
```

Operadores em tuplas:

```
my_tuple = (2, 20, 200)

t1 = my_tuple + (2000, 20000)
t2 = my_tuple * 3

print(len(t2)) # Devolve 9
print(t1) # Devolve [2, 20, 200, 1000, 10000]
print(t2) # Devolve [2, 20, 200, 2, 20, 200, 2, 20, 200]
print(10 in my_tuple) # Devolve True
print(-10 not in my_tuple) # Devolve True
```

Os mesmos operadores valem para listas:

```
print([0,1] + [0,1])
print([0,1] * 3)
```

Não dá para incluir item novo na tupla, mas a variável pode ser reatribuída inteira:

```
a = (0, 1)
b = (2, 3)

a, b = b, a

print(a, b) # Devolve (2, 3) (0, 1)

b = 4

print(a, b) # Devolve (2, 3) 4
```


## Dicionários

Chaves podem ser inteiros ou floats:

```
a = {1: "um", "um": 1, 1.1: "un ponto um"}
print(a)
print(a[1])
print(a['um'])
print(a[1.1])
print(a['1']) # Key error
```

Não se itera um dicionário cru esperando valores, mas dá para usar keys():

```
dicionario = {"gato": "catt", "cao": "kan", "cavalo": "hest"}

for key in dicionario.keys():
    print(key, "->", dicionario[key])

# Devolve
# gato -> chat
# cachorro -> chien
# cavalo -> cheval
```

Existe também items():

```
dicionario = {"cat": "chat", "dog": "chien", "horse": "cheval"}

for english, french in dicionario.items():
    print(english, "->", french)

# Devolve
# cat -> chat
# dog -> chien
# horse -> cheval
```

Com esse método vem o par de chave e valor de uma vez.

E values():

```
dicionario = {"gato": "catt", "cao": "kan", "cavalo": "hest"}

for french in dicionario.values():
    print(french)

# Devolve
# chat
# chien
# cheval
```

A função sorted devolve as chaves ordenadas numa lista:

```
dicionario = {"gato": "catt", "cao": "kan", "cavalo": "hest"}

print(dicionario)
print(sorted(dicionario))
print(type(sorted(dicionario)))

# Devolve
# {'gato': 'chat', 'cachorro': 'chien', 'cavalo': 'cheval'}
# ['cachorro', 'cavalo', 'gato']
# <class 'list'>
```

Para incluir valor novo basta citar chave nova entre colchetes. Lembre-se de que em listas isso não vale: lá é preciso usar inclusão.

```
dicionario = {"gato": "catt", "cao": "kan", "cavalo": "hest"}

dicionario['cisne'] = 'swan'
print(dicionario)
```

O del funciona em dicionários pela chave:

```
dicionario = {"gato": "catt", "cao": "kan", "cavalo": "hest"}

del dicionario['cachorro']
print(dicionario) # Devolve {'gato': 'chat', 'cavalo': 'cheval'}

lst = [7,2,5,8]

del lst[2]

print(lst) # Devolve [1, 2, 4]
```

Observação: em listas a posição pode ser implícita, no fim, ou explícita; em dicionários a chave é sempre obrigatória.

Um uso curioso de range para checar se um valor está entre limites:

```
turma = {}

while True:
    name = input("Digite o nome do aluno: ")
    if name == '':
        break

    pontos = int(input("Insira a pontuação do aluno (0-10): "))
    if pontos not in range(0, 11):
        break

    if name in turma:
        turma[name] += (pontos,)
    else:
        turma[name] = (pontos,)

    for name in sorted(turma.keys()):
        soma_total = 0
        quantos = 0
        for pontos in turma[name]:
            soma_total += pontos
            quantos += 1
        print(name, ":", soma_total / quantos)
```


## Comentários vários

Dá para converter lista em tupla:

```
a = [1, 2]
b = tuple(a)
print(type(b)) # <class 'tuple'>
print(b) # (1, 2)
```

A função list faz o caminho contrário.

A partir do Python 3.6 os dicionários passaram a manter ordem de inserção.

Dicionários têm o método get:

```
pol_eng_dicionario = {
    "kwiat": "flor",
    "woda": "rio",
    "gleba": "terra"
    }

item_1 = pol_eng_dicionario["gleba"] # ex. 1
print(item_1)

item_2 = pol_eng_dicionario.get("woda") # ex. 2
print(item_2)
```

A diferença é que o get aceita chave ausente sem estourar erro.

update insere ou atualiza, e popitem remove o último item inserido.

```
pol_eng_dicionario = {"kwiat": "flor"}

pol_eng_dicionario.update({"gleba": "banana"})
pol_eng_dicionario.update({"gleba": "terra"})
print(pol_eng_dicionario) # saídas: {'kwiat': 'flor', 'gleba': 'solo'}

pol_eng_dicionario.popitem()
print(pol_eng_dicionario) # saídas: {'kwiat': 'flor'}
```

Para percorrer pares com items:

```
pol_eng_dicionario = {
    "zamek": "torre",
    "woda": "rio",
    "gleba": "terra"
    }

for key, value in pol_eng_dicionario.items():
    print("Pol/Eng ->", key, ":", value)
```

Um for simples sobre dicionário entrega as chaves:

```
pol_eng_dicionario = {
    "zamek": "torre",
    "woda": "rio",
    "gleba": "terra"
    }

for key in pol_eng_dicionario:
    print("Pol/Eng ->", key)
```

O operador in em dicionário também considera chaves:

```
if "zamek" in pol_eng_dicionario:
   print("Achei")
else:
   print("Nao achei")

if "solo" in pol_eng_dicionario:
   print("Achei")
else:
   print("Nao achei")

# Devolve
# Sim
# Não
```

clear apaga todos os itens:

```
print(len(pol_eng_dicionario)) # saídas: 3
del pol_eng_dicionario["zamek"] # remover um item
print(len(pol_eng_dicionario)) # saídas: 2

pol_eng_dicionario.clear() # remove todos os itens
print(len(pol_eng_dicionario)) # saídas: 0

del pol_eng_dicionario # remove o dicionário
```

E copy gera uma cópia:

```
copy_dicionario = pol_eng_dicionario.copy()
```

## Diversos

Desempacotamento de tupla em variáveis:

```
tup = 1, 2, 3
a, b, c = tup

print(a * b * c) # Devolve 6
```

Contar ocorrências com count:

```
tup = 1, 2, 3, 2, 4, 5, 6, 2, 7, 2, 8, 9
ocorrencias = tup.count(3)

print(ocorrencias) # saída: 4
```

O mesmo método existe em listas, mas não em dicionários.

Converter tupla de pares em dicionário com dict:

```
print(
    dict(
        (
            ("idade",37),
            ("nome", "Rafa")
        )
    )
)

# Saída:
# {'idade': 42, 'nome': 'André'}
```

A tupla interna precisa ter exatamente dois valores. Com três, um ou quatro, dá erro.


## Exceções

```
try:
    3/0
except ZeroDivisionError:
    print("Falha")
finally:
    print("Encerrando")

try:
    raise ValueError("falhou")
except ZeroDivisionError:
    print("Falha")
finally:
    print("Encerrando")

# Saída
# Exception
# Finally
# Finally
# Traceback (most recent call last):
# ValueError: erro
```

Também dá para lançar exceção com raise.

Algumas formas de provocar exceção:

- dividir por zero gera erro de divisão;
- chamar método inexistente gera erro de atributo. O trecho abaixo mostra que dá para tratar e seguir:

```
try:
    colecao_curta = [1]
    colecao_curta.append(2)
    print(colecao_curta)
    colecao_curta.append(3)
    colecao_curta.depend(4)
except Exception:
    print("Falha !")

print(colecao_curta)

# Saída:
# [1, 2]
# Exception !
# [1, 2, 3]
```

- usar índice fracionário gera erro de tipo:

```
list = [1,2]
print(list[0.7])

# TypeError: list indices must be integers or slices, not float

# Tratando o problema:
try:
    list = [1,2]
    print(list[0.7])
except Exception:
    print((list[0]))

# Saída
# 1
```

Erro de sintaxe não é capturável por try, porque acontece antes da execução do bloco. Colchete fechando com chave, por exemplo, estoura antes.

Já um erro de nome pode ser tratado normalmente:

```
temperatura = float(input('Digite a temperatura atual:'))

try:
    if temperatura > 0:
        print("Acima do zero")
    elif temperatura < 0:
        prin("Abaixo do zero")
    else:
        print("Neutro")
except NameError:
    print("Falha !!")
```

Se o usuário digitar valor negativo, cai no tratador e imprime o aviso.

Vários tipos no mesmo except:

```
while True:
    try:
        number = int(input("Digite um número int: "))
        print(7/number)
        break
    except (ValueError, ZeroDivisionError):
        print("Numero invalido ou divisao por zero.")
    except:
        print("Algo inesperado aconteceu...")
```

Curiosidade: sem conversão para inteiro, digitar zero gera erro de tipo e não de divisão.

## IDLE

IDLE é o ambiente integrado de desenvolvimento e aprendizado que acompanha o Python, e ajuda a depurar passo a passo. A documentação oficial explica os recursos.

## Pytest

A instalação é simples pelo pip, e para rodar um teste basta chamar o runner apontando o arquivo de teste.


# Verificações finais

Uma construção curiosa:

```
print([j for j in [2,3] for x in [2,4,6]])
# Devolve [5, 5, 5, 9, 9, 9]
```

E dá para concatenar listas assim:

```
items = [3, 8] + [1, 6]
```

Isso não vale para tuplas.