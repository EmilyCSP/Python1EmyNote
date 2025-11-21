# Python1EmyNote
 Os seguintes trechos de códigos envolvem os princípios da linguagem  exemplificando de forma simples. 
 Literais em Python — Resumo Completo

Este documento reúne um resumo estruturado dos tópicos da seção 2.2 – Literais, abordando como o Python interpreta dados diretamente escritos no código, incluindo inteiros, floats, strings e booleanos.

## 🔹 O que são Literais?

Literais são valores fixos escritos diretamente no código.
Exemplos:

123 → literal numérico

"Olá!" → literal string

True → literal booleano

Eles representam valores que o Python reconhece sem precisar de cálculos ou interpretação extra.

## 2.2.1 — Literais: os dados em si

Um literal tem significado próprio: 123 sempre representa cento e vinte e três.

Já um símbolo isolado, como c, não é literal — seu significado depende do contexto.

Literais podem ser exibidos pela função print().

Python interpreta automaticamente números, strings e outros tipos, apresentando-os de forma legível, embora sejam armazenados de maneira diferente na memória.

## 2.2.2 — Inteiros (int)

Inteiros são números sem parte fracionária:

5
-12
2048

✔ Regras:

São formados apenas por dígitos (0–9).

Não é permitido usar separadores como . ou , dentro do número.

Python permite underscores para legibilidade:

11_111_111   # válido

✔ Números negativos:
-10
-50_000

✔ Sinais opcionais:
+15   # também válido

✔ Octal e Hexadecimal:

Octal: começa com 0o → apenas dígitos 0–7
0o123 # = 83 decimal

Hexadecimal: começa com 0x → 0–9 + A–F
0x123 # = 291 decimal

## 2.2.3 — Números de Ponto Flutuante (float)

Floats representam números com parte fracionária.

Exemplos:

2.5
-0.4
0.0

✔ Regras importantes:

O ponto é obrigatório (1.5), vírgula NÃO é aceita (1,5 ❌).

Zero pode ser omitido:

.5    # 0.5
4.    # 4.0

✔ Notação científica (expoentes):

Usa-se e ou E:

3E8        # 3 × 10⁸
6.62607E-34


Python sempre mostra floats na forma mais econômica:

print(0.0000000000000000000001)
# saída: 1e-22

## 2.2.4 — Strings

Strings representam texto, entre aspas simples ' ' ou duplas " ".

Exemplos:

"Olá mundo"
'Python é divertido'

✔ Lidando com aspas dentro da string:
1) Usando escape com barra invertida \:
"Eu gosto de \"Python\""

2) Usando o tipo oposto de aspas:
'Eu gosto de "Python"'

✔ Apóstrofos em strings:
'I\'m learning.'
"He's learning."

✔ Strings vazias:
''
""

## 2.2.5 — Booleanos

Valores booleanos representam verdadeiro ou falso:

True
False


Usados em comparações:

print(True > False)   # True
print(True < False)   # False


Valores booleanos são tratados, internamente, como:

True → 1

False → 0

## 2.2.6 — LAB: Literais (Strings)

Desafio: exibir três linhas usando \n e escape:

"Eu sou"
""aprendizado""
"""Python"""

## 2.2.7 — Resumo da Seção

Literais representam valores fixos no código (ex: 123, "Olá").

Python utiliza sistemas binário, octal e hexadecimal para representar números.

Inteiros (int) são números sem fração.

Floats representam números com parte fracionária.

Aspas e apóstrofos em strings podem ser escapados com \.

Booleanos: True e False.

Extra:
None é um literal especial usado para representar ausência de valor.

## 2.2.8 — Teste da Seção

1. Tipos dos literais:

"Olá " → string
"007"  → string


2. Tipos dos literais:

"1.5"  → string
2.0    → float
528    → int
False  → boolean



🔮 2.2.2 — Inteiros (int)
Exemplos com tema Harry Potter:
print(7)          # Número de Horcruxes criadas por Voldemort
print(-9)         # Andar da sala onde o elevador do Ministério às vezes chega (negativo fictício)
print(9_3_4)      # Plataforma 9¾ representada como inteiro
print(+2001)      # Ano do Torneio Tribruxo (sinal opcional)


Octal e Hexadecimal:

print(0o777)      # Número mágico fictício em octal
print(0x7A9)      # Código hexadecimal para "HeXe" (somente exemplo)

🪄 2.2.3 — Números de Ponto Flutuante (float)
Exemplos:
print(9.75)        # Litros de poção Félix Felicis produzidos pelo Slughorn
print(-0.5)        # Metade de um ponto perdido pelo Neville
print(.7)          # Chance de o Chapéu Seletor colocar Harry na Sonserina
print(3E3)         # 3.000 estudantes fictícios em Hogwarts (notação científica)
print(1.5E-2)      # Concentração de pó de Flu na lareira

📜 2.2.4 — Strings
Exemplos temáticos:
print("Expelliarmus!")              
print('Hogwarts, Escola de Magia e Bruxaria')

print("O feitiço \"Expecto Patronum\" é avançado.")  
print('Ele disse: "Você é um bruxo, Harry!"')

print('A loja chama-se Weasley\'s Wizard Wheezes')
print("")     # string vazia, igual à sala precisa quando você não está pensando em nada

⚡ 2.2.5 — Booleanos
print(True)          # Harry derrotou Voldemort?
print(False)         # A Umbridge é querida pelos estudantes?

print(True > False)  # Em magia, coragem (True) é maior que covardia (False)
print(False == False) # Os gêmeos Weasley sempre aprontam? (True)

🧪 2.2.6 — LAB: Literais (Strings) — versão Hogwarts

Desafio usando \n e escape:

print("\"Feitiços\"")
print("\"\"Poções\"\"")
print("\"\"\"Hogwarts\"\"\"")


Saída esperada:

"Feitiços"
""Poções""
"""Hogwarts"""

📝 2.2.8 — Teste da Seção (Tema Mágico)
1. Tipos dos literais:
"Harry"     → string  
"007"       → string (mesmo que nome de dormitório)

2. Tipos dos literais:
"9.75"      → string  
9.75        → float  
7           → int  
True        → boolean  

3. Valor decimal do binário 1011 (número do dormitório do Harry como exemplo):

11





3. Valor decimal do binário 1011:

11




A seção apresenta como o Python usa operadores para manipular dados e formar expressões.

1. Python como calculadora

A função print() pode exibir resultados de operações (ex: print(2+2)).

Python permite realizar cálculos diretamente, como uma calculadora.

2. Operadores aritméticos

Python possui operadores básicos:

Operador	Função
+	adição
-	subtração
*	multiplicação
/	divisão (sempre retorna float)
//	divisão inteira (arredonda para baixo)
%	módulo (resto da divisão)
**	exponenciação
Regras importantes

Operações com int geram int, exceto divisão /, que sempre gera float.

// sempre arredonda para o inteiro menor (piso), inclusive com negativos.

% retorna o resto de uma divisão inteira.

Dividir por zero causa erro em /, // e %.

3. Unários vs Binários

Operadores binários usam dois valores: a - b.

Operadores unários usam um valor: -a ou +a.

4. Prioridade dos operadores

Ordem (da maior para a menor):

** (exponenciação – associatividade da direita para a esquerda)

Unários + e -

*, /, %, //

+ e - (binários)

5. Parênteses

Expressões dentro de parênteses são avaliadas primeiro.

Podem ser usados para clareza ou para alterar a ordem natural das operações.

6. Expressões

Uma expressão combina valores, operadores ou funções e retorna um resultado.

Exemplo: 1 + 2 é uma expressão que resulta em 3.

7. Destaques importantes

/ sempre retorna float.

// sempre arredonda para baixo (piso).

% calcula resto.

** é o único operador com associação à direita.

Prioridade determina qual operação é feita antes.




🏛️ Exemplos temáticos — Hércules (Mitologia Grega)
Inteiros (int)

Representando quantidades dos Doze Trabalhos:

12       # número total de trabalhos de Hércules
3        # terceira tarefa: Corça de Cerínia
-1       # um inimigo derrotado (valor negativo simbólico)
0x12     # 18 em hexadecimal, idade em algumas versões do mito
0o12     # 10 em octal, número simbólico de feitos menores

Números de Ponto Flutuante (float)

Valores aproximados relacionados aos feitos:

2.5      # peso aproximado de uma clava mítica (em "toneladas imaginárias")
0.75     # fração do caminho percorrido até a Hidra
4.0      # força multiplicada após ajudar os deuses
1.2e3    # 1.200 metros corridos por Hércules em uma caçada mítica

Strings (str)

Trechos relacionados às aventuras de Hércules:

"Leão da Nemeia"
"Hércules, o semideus"
'Doze Trabalhos'
"Eu derrotei a \"Hidra de Lerna\"!"
'Hércules disse: "Força e coragem!"'
""

Booleanos (True / False)

Comparações envolvendo feitos heroicos:

forca_de_hercules > forca_de_um_humano        # True
hercules_era_deus == True                     # False (ele é semideus)
trabalho_concluido = True
monstro_vivo = False

Exemplos de escapes (LAB)
"Nome: Hércules\nOrigem: Grécia\nTítulos: \"Herói\", \"Semideus\""

Operadores Aritméticos com tema Hércules
Somando feitos:
trabalhos_realizados = 7 + 5    # 12 trabalhos

Força multiplicada:
forca_total = 10 * 3   # força triplicada após ajudar Zeus

Divisão:
monstros_por_regiao = 12 / 3    # 4 monstros por região

Divisão inteira:
tentativas = 17 // 3    # 5 tentativas completas de laçar o touro de Creta

Módulo:
resto_trabalhos = 12 % 5   # 2 trabalhos sobrando

Exponenciação:
poder_clava = 2 ** 4    # 16 – força simbólica da clava

Expressões completas (tema narrativo)
forca = (10 + 5) * 2   # Hércules recupera forças após uma prova

distancia_total = 3e2 + 150  # distância percorrida até enfrentar a Hidra

tempo = 12 // 2 + 4   # tempo simbólico para completar uma tarefa




📘 Seção 4 — Variáveis (Resumo)
4.1 O que são variáveis

Variáveis são “caixas” que armazenam valores na memória.
Elas possuem:

um nome

um valor

O valor pode mudar ao longo do programa e pode ser de qualquer tipo: inteiro, float, string, booleano etc.

Python cria uma variável automaticamente quando ela recebe um valor pela primeira vez.

4.2 Nomes de variáveis

Regras para criar nomes válidos:

Devem usar letras, dígitos e _

Devem começar com uma letra ou _

Diferenciam maiúsculas e minúsculas (var ≠ Var)

Não podem ser palavras-chave do Python

Exemplos válidos:
my_var, counter, t34, days_to_christmas, _var

Exemplos inválidos:
10t, exchange rate, !important

PEP 8: recomenda nomes em letras minúsculas com underscores.

Palavras-chave (não podem ser usadas como nomes)

False, None, True, and, as, assert, break, class,
continue, def, del, elif, else, except, finally,
for, from, global, if, import, in, is, lambda,
nonlocal, not, or, pass, raise, return, try,
while, with, yield.

4.3 Como criar variáveis

Basta usar o operador de atribuição:

var = 1


Não é preciso declarar antes.

4.4 Como usar uma variável

Uma variável só pode ser usada após receber um valor:

x = 10
print(x)  # válido


Nomes diferentes são variáveis diferentes (var ≠ Var).

Strings e variáveis podem ser combinadas:

versao = "3.8.5"
print("Versão Python: " + versao)

4.5 Atribuindo um novo valor

Usa-se sempre o sinal =:

var = 1
var = var + 1

4.6 Operadores de atalho

Formato curto para operações como:

x = x * 2     →     x *= 2
sheep = sheep + 1     →     sheep += 1


Funcionam com operadores de dois argumentos.

4.7 Exemplo matemático

Cálculo da hipotenusa:

a = 3.0
b = 4.0
c = (a**2 + b**2)**0.5

4.8 LABs
LAB 1: Variáveis

Criar variáveis (john, mary, adam)

Imprimir valores

Calcular total_apples

Testar operações aritméticas e concatenação entre texto e números

LAB 2: Conversor

Converter milhas ↔ quilômetros

Usar round()

Treinar impressão com múltiplos argumentos

LAB 3: Expressões

Calcular:

3x³ – 2x² + 3x – 1


Atribuir resultado à variável y.

4.9 Resumo geral

Variáveis são locais nomeados que armazenam valores.

Criadas automaticamente com a primeira atribuição.

Nomes devem seguir regras e não podem ser palavras-chave.

Python é de tipagem dinâmica (não precisa declarar tipos).

Atribuição simples: var = valor

Atribuição composta: var += 1, var /= 2, etc.

Texto e variáveis podem ser combinados com +.

4.10 Teste rápido

1. Saída:

var = 2
var = 3
print(var)


→ 3

2. Nomes ilegais:
101, m 101, del

3. Saída:

a = '1'
b = "1"
print(a + b)


→ 11 (concatenação)

4. Saída:

a = 6
b = 3
a /= 2 * b
print(a)


→ 1.0






✔️ Seção 5 — Comentários (Resumo Essencial)
O que são comentários

Comentários são textos que o Python ignora em tempo de execução.

Servem para explicar o código aos humanos, esclarecer variáveis, lógica, autoria, ou desabilitar trechos temporariamente.

Como criar comentários

Comentários começam com # e vão até o fim da linha.

# Isto é um comentário
x = 10  # Comentário no final da linha

Comentários de várias linhas

Basta colocar # em cada linha:

# Comentário linha 1
# Comentário linha 2

Quando usar comentários

Para explicar partes importantes do código.

Para descrever a função de variáveis quando o nome não for suficientemente claro.

Para desativar código temporariamente durante testes:

# y = y + x

Boas práticas

Prefira nomes de variáveis que se expliquem sozinhos:

✔️ square_area

❌ x1 ou aunt_jane

Use comentários APENAS quando necessário.

Comentários nunca devem conter informações erradas (isso prejudica o código).

Código limpo + bons nomes reduz a necessidade de comentários.

Atalho útil

Comentar/descomentar várias linhas:

Windows/Linux: Ctrl + /

Mac: Cmd + /

✔️ Resumo final

Comentários começam com #.

Servem para explicar código e desativar trechos temporariamente.

Devem ser claros, verdadeiros e úteis.

Use nomes autoexplicativos para variáveis.

✔️ Teste rápido
Pergunta 1 – Saída:
# print("String #1")
print("String #2")


Saída:

String #2

Pergunta 2 – O que acontece?
# Isso é
uma multilinha
Comente. #
 
print("Olá!")


❌ Erro de sintaxe — porque apenas a primeira linha é comentário.
As linhas abaixo não começam com # e formam texto solto, o que causa erro.




📌 Seção 2.6 — Interação com o Usuário (Resumo Rápido + Códigos)
1. Função input()

input() lê dados do teclado e sempre retorna uma string.

Pode ser usada com ou sem mensagem.

✔ Exemplo simples:
print("Conte-me algo:")
texto = input()
print("Você disse:", texto)

✔ Com mensagem dentro do próprio input:
resposta = input("Conte-me qualquer coisa: ")
print("Hum...", resposta, "...é mesmo?")

**2. O resultado de input() é sempre string

Logo, operações aritméticas não funcionam diretamente:

❌ Exemplo incorreto:
n = input("Digite um número: ")
print(n ** 2)   # ERRO! n é string


Erro: TypeError: unsupported operand type(s) ...

3. Conversão de tipo

Use:

int() → converte para inteiro

float() → converte para número decimal

str() → converte para string (caminho inverso)

✔ Exemplo correto:
n = float(input("Digite um número: "))
print(n ** 2)

4. Exemplo prático — Calculando a hipotenusa

Sem conversão → erro
Com conversão → funciona

a = float(input("Comprimento de a: "))
b = float(input("Comprimento de b: "))
print("Hipotenusa =", (a**2 + b**2)**0.5)

5. Operações com strings

Python permite usar + e * com strings.

✔ Concatenação com +:
print("Olá, " + "mundo")
# Saída: Olá, mundo

✔ Replicação com *:
print("Ha" * 3)
# Saída: HaHaHa

✔ Exemplo:
nome = input("Nome: ")
print("Olá " * 3 + nome)

6. str() – convertendo números para texto

Útil para imprimir sem vírgulas:

a = 3
b = 4
print("A soma é: " + str(a + b))

📌 Laboratórios explicados
LAB — 4 operações básicas
a = float(input())
b = float(input())

print("Soma:", a + b)
print("Subtração:", a - b)
print("Multiplicação:", a * b)
print("Divisão:", a / b)

LAB — Expressão matemática (y = ...)

(Somente o formato geral; expressão muda conforme enunciado.)

x = float(input())
y = (x ** 2 + x) / (x + 1)   # Exemplo ilustrativo
print("y =", y)

LAB — Hora de término

Usando operador %:

hora = int(input())
minuto = int(input())
duracao = int(input())

minuto_final = (minuto + duracao) % 60
hora_final = (hora + (minuto + duracao) // 60) % 24

print(hora_final, ":", minuto_final, sep="")

📌 Super Resumo Final (para revisar em 20 segundos)

input() → sempre retorna string.

Converta com int() ou float() para cálculos.

+ concatena strings.

* replica strings.

str() transforma números em strings.

Programas interativos = entrada (input) + processamento + saída (print).

📌 Teste da seção (com respostas)
Pergunta 1
x = int(input("Digite um número: "))  # digita 2
print(x * "5")


✔ Saída:

55


(Replicação: "5" repetido 2 vezes)

Pergunta 2
x = input("Digite um número: ")  # digita 2
print(type(x))


✔ Saída:

<class 'str'>




✅ 3.1 – Tomada de decisões em Python (RESUMO COMPLETO + EXERCÍCIOS)
⭐ 3.1.1 – Perguntas e respostas em Python

Python toma decisões usando operações de comparação, que retornam apenas:

True

False

⭐ 3.1.2 – Operador de igualdade ==

= → atribuição

== → comparação

Exemplo:

2 == 2   # True
1 == 2   # False

⭐ 3.1.4 – Operadores de comparação
Operador	Significado
==	igual
!=	diferente
>	maior
<	menor
>=	maior ou igual
<=	menor ou igual

Exemplo:

a = 10
print(a != 0)   # True
print(a > 5)    # True
print(a <= 10)  # True

⭐ 3.1.5 – Guardando o resultado da comparação
maior = a > b
print(maior)   # True ou False

⭐ 3.1.7 – Instruções condicionais (if)

Formato:

if condicao:
    bloco


Com else:

if condicao:
    bloco_verdadeiro
else:
    bloco_falso


Com elif:

if cond1:
    bloco1
elif cond2:
    bloco2
else:
    bloco3

⭐ 3.1.9 – Pseudocódigo e loops

O pseudocódigo apresentado mostra uma repetição:

ler número
se número == -1 → parar
se número > maior → atualizar
voltar ao início


Isso vira um loop em Python (mais tarde com while).

⭐ AGORA OS LABS (RESOLVIDOS E COMENTADOS)
✅ 3.1.6 – LAB: Variáveis – Perguntas e respostas

Enunciado:
Receba um número n e imprima:

False se n < 100

True se n >= 100

Sem usar if.

✔ Solução:
n = int(input())
print(n >= 100)


Simples assim!
n >= 100 já produz True ou False.

✅ 3.1.10 – LAB: Operadores de comparação e execução condicional

Entrada: uma string.

Regras:

"Spathiphyllum" → Yes - Spathiphyllum is the best plant ever!

"spathiphyllum" → No, I want a big Spathiphyllum!

Qualquer outra coisa → Spathiphyllum! Not X!

✔ Solução:
name = input()

if name == "Spathiphyllum":
    print("Yes - Spathiphyllum is the best plant ever!")
elif name == "spathiphyllum":
    print("No, I want a big Spathiphyllum!")
else:
    print("Spathiphyllum! Not " + name + "!")

✅ 3.1.11 – LAB: Essenciais if-else (calculadora de impostos)

Regra do imposto:

Se renda ≤ 85.528:
imposto = 0.18*renda − 556.02

Se renda > 85.528:
imposto = 14839.02 + 0.32*(renda − 85528)

Se imposto < 0 → vira 0.

✔ Solução:
income = float(input())

if income <= 85528:
    tax = income * 0.18 - 556.02
else:
    tax = 14839.02 + 0.32 * (income - 85528)

if tax < 0:
    tax = 0.0

print("The tax is:", round(tax, 0), "thalers")









3.2 Seção 2 – Loops em Python (Versão Hércules – Mitologia Grega)

Role para começar

Na segunda seção, você aprenderá sobre loops em Python, especialmente os loops while e for, mas agora dentro de um universo mitológico:
Você acompanhará Hércules em algumas tarefas, desafios e missões, todas resolvidas com loops.

Assim como Hércules repetia tarefas em seus Doze Trabalhos, um loop repete instruções até que uma condição seja atingida.
Vamos embarcar nessa jornada?

3.2.1 Fazendo um loop no seu código com while (A Hidra de Lerna)

Hércules está enfrentando a Hidra, uma criatura com várias cabeças.
Cada vez que ele corta uma cabeça, outra cresce — então ele precisa repetir a ação até que o monstro não tenha mais nenhuma.

Isso lembra muito:

enquanto houver cabeças da Hidra
    cortar uma cabeça


Em Python, isso seria um loop while:

while condiçao:
    instrução


Assim como no if, você usa indentação e uma condição booleana.
A diferença é:

if executa uma vez

while repete enquanto a condição for verdadeira

Exemplo – Hércules removendo cabeças da Hidra
heads = 5   # número de cabeças da Hidra

while heads > 0:
    print("Hércules corta uma cabeça! Ainda restam:", heads)
    heads -= 1

print("Hércules derrotou a Hidra!")

3.2.2 Um loop infinito (O Labirinto de Creta)

Imagine Hércules preso no Labirinto sem achar a saída.
Isso seria um loop infinito.

while True:
    print("Hércules está vagando no labirinto...")


Para escapar, você teria que interromper manualmente (Ctrl+C), assim como Teseu precisou do fio de Ariadne — mas Hércules não teve essa sorte!

Exemplo da vida real: encontrando o maior número

O programa abaixo não é mitológico, mas vamos adaptá-lo depois:

largest_number = -999999999
number = int(input("Digite um número ou -1 para parar: "))

while number != -1:
    if number > largest_number:
        largest_number = number
    number = int(input("Digite outro número ou -1 para parar: "))

print("O maior número é:", largest_number)

3.2.3 O loop while – mais exemplos (Separando monstros fortes e fracos)

Hércules está analisando monstros que encontra no caminho.
Se o número for ímpar → monstro fraco
Se for par → monstro forte

odd_monsters = 0
even_monsters = 0

monster = int(input("Insira o nível do monstro (0 para parar): "))

while monster != 0:
    if monster % 2:
        odd_monsters += 1
    else:
        even_monsters += 1
    monster = int(input("Insira o nível do monstro (0 para parar): "))

print("Monstros fracos:", odd_monsters)
print("Monstros fortes:", even_monsters)

3.2.4 LAB – Adivinhe o Número Secreto (O Enigma da Esfinge)

A Esfinge escolheu um número secreto.
Você deve adivinhá-lo, ou ficará preso em um loop eterno!

Regras:

peça um número ao usuário

use um loop while

enquanto o número não for o correto, escreva:
"Ha ha! Você está preso no meu enigma!"

quando acertar, escreva:
"Muito bem, mortal! Você está livre agora."

Esqueleto sugerido:
secret_number = 7  # número escolhido pela Esfinge

print("""
A Esfinge fala:
"Resolva meu enigma mortal..."
""")

guess = int(input("Adivinhe o número secreto: "))

while guess != secret_number:
    print("Ha ha! Você está preso no meu enigma!")
    guess = int(input("Tente novamente: "))

print(secret_number, "Muito bem, mortal! Você está livre agora.")

3.2.5 Fazendo loop com for (O Celeiro do Rei Augias)

Hércules precisa remover 100 carrinhos de esterco do celeiro.
Ele pode contar sozinho… mas é melhor usar um loop.

Em vez de:

i = 0
while i < 100:
    limpar_carrinho()
    i += 1


Ele pode usar:

for i in range(100):
    limpar_carrinho()


O Python cuida da contagem, como um servo ajudando Hércules.

3.2.6 range() com os três argumentos (O Arco e Flecha de Hércules)

Hércules atira flechas de 2 em 2 metros, até atingir o alvo:

for distancia in range(2, 8, 3):
    print("Flecha lançada na distância:", distancia)

3.2.7 LAB – Contando Mississippis (Versão: Contando Leões da Neméia)

Hércules precisa esperar 5 segundos antes de atacar o Leão da Neméia.

Conte:

1 Leão
2 Leões
3 Leões
4 Leões
5 Leões
Pronto ou não, aqui vou eu!


Use time.sleep(1).

3.2.8 break e continue (Fuga da Estrebaria dos Cavalos de Diomedes)
break → fuga imediata
continue → pule esta rodada
3.2.9 LAB – break (Saindo da Caverna do Ciclope)

O Ciclope só libera você se escrever a palavra secreta:
“olimpus”

Enquanto isso, repita:

"Você está preso na caverna!"

Use break.

3.2.10 LAB – continue (O Feio Devorador de Vogais – versão monstros)

Um monstro devora vogais.
Escreva um programa que imprima apenas as consoantes de uma palavra, uma por linha.

3.2.11 LAB – continue (O Belo Guardião das Consoantes)

Agora junte todas as consoantes em word_without_vowels e imprima no final.

3.2.12 O while com else (Hércules procurando o javali de Erimanto)

O else executa sempre após o loop, exceto quando um break intervém.

3.2.13 O for com else (A caçada às aves do lago Estínfalo)

O else de um for roda quando o loop termina normalmente, sem break.

3.2.14 LAB – Essenciais do while (A Pirâmide de Blocos do Templo de Zeus)

Hércules está construindo uma pirâmide.
Cada camada usa um bloco a mais que a camada anterior.

Exemplo:
6 blocos → altura 3
20 blocos → altura 5
1000 blocos → altura 44

3.2.15 LAB – Hipótese de Collatz (Versão: A Maldição de Hera)

Hera lançou uma maldição:
Enquanto o número não for 1:

se for par → /2

se for ímpar → 3×n + 1

Conte quantos passos até quebrar a maldição.





3.3 – Lógica e Operações de Bit em Python (Resumo + Códigos)
3.3.1 Lógica do Computador

Python usa três operadores lógicos:

and → True somente se ambas as condições forem verdadeiras

or → True se pelo menos uma condição for verdadeira

not → inverte True ↔ False

Exemplos:

counter > 0 and value == 100


Tabual verdade:

and → True apenas se A=True e B=True

or → True se pelo menos um for True

not → inverte o valor lógico

3.3.2 Expressões Lógicas + Leis de De Morgan
var = 1

# Exemplo 1
print(var > 0)
print(not (var <= 0))

# Exemplo 2
print(var != 0)
print(not (var == 0))


Leis de De Morgan em Python:

not (p and q) == (not p) or (not q)
not (p or q) == (not p) and (not q)

3.3.3 Valores Lógicos vs Bits

Valores ≠ 0 → True

Valores = 0 → False

Exemplo:

i = 1
j = not not i   # j será True

3.3.4 Operadores Bit a Bit

Operam bit por bit:

& → AND bit a bit

| → OR bit a bit

~ → NOT bit a bit

^ → XOR bit a bit

Regras simples:

& → 1 somente com 1 e 1

| → 1 se existir pelo menos um 1

^ → 1 se os bits forem diferentes

Exemplo de diferença entre lógico e bit a bit:

i = 15      # 00001111
j = 22      # 00010110

log = i and j   # True
bit = i & j     # 6


Negação:

logneg = not i   # False
bitneg = ~i      # -16

3.3.5 Manipulando Bits (Máscara de Bits)
flag_register = 0x1234
the_mask = 8  # aponta para o terceiro bit

1. Verificar bit
if flag_register & the_mask:
    print("Bit = 1")
else:
    print("Bit = 0")

2. Redefinir bit
flag_register &= ~the_mask

3. Definir bit
flag_register |= the_mask

4. Alternar bit (toggle)
flag_register ^= the_mask

3.3.6 Deslocamento de Bits (Shift)

<< → desloca para a esquerda (multiplica por 2ⁿ)

>> → desloca para a direita (divide por 2ⁿ)

Exemplo:

a = 17 >> 1  # 8
b = 17 << 2  # 68
c = 8
print(a, b, c)

3.3.7 Resumo Final da Seção
Operadores lógicos:

and, or, not

Operadores bit a bit:

&

|

~

^

>>

<<

Exemplo com x = 15 e y = 16:

x & y = 0

x | y = 31

~x = 240 (= -16 no complemento de 2)

x ^ y = 31

y >> 1 = 8

y << 3 = 128

3.3.8 Teste da Seção (com códigos)
Pergunta 1
x = 1
y = 0

z = ((x == y) and (x == y)) or not(x == y)
print(not(z))

Pergunta 2
x = 4
y = 1

a = x & y
b = x | y
c = ~x
d = x ^ 5
e = x >> 2
f = x << 2

print(a, b, c, d, e, f)


Aqui está **um resumo compacto**, **com exemplos práticos usando o tema Hércules**, **mantendo TODOS os códigos essenciais**, mas sem repetir o texto gigantesco. Ele funciona como uma versão reduzida, objetiva e temática da seção sobre listas:

---

# **3.4 – Listas (Resumo com exemplos do Hércules)**

*Versão resumida com exemplos temáticos da Mitologia Grega – Hércules.*

---

## **Por que usamos listas?**

Quando você precisa armazenar vários valores (nomes, números, itens, etc.), usar variáveis separadas é impraticável.
**Listas** permitem guardar muitos elementos dentro de uma única estrutura.

### **Exemplo (Os 12 Trabalhos de Hércules):**

```python
trabalhos = ["Leão de Neméia", "Hidra de Lerna", "Javali de Erimanto", "Corça de Cerínia", "Aves do Lago Estínfalo"]
print(trabalhos)
```

---

## **Indexando listas**

Cada item da lista tem um índice, começando em **0**.

### **Exemplos:**

```python
trabalhos[0] = "Leão de Neméia (vencido)"
print(trabalhos)

trabalhos[1] = trabalhos[2]  # Copiando um elemento
print(trabalhos)
```

---

## **Acessando elementos**

```python
print(trabalhos[0])   # Primeiro trabalho
print(trabalhos[-1])  # Último trabalho
```

---

## **Função len()**

Mostra quantos elementos existem:

```python
print(len(trabalhos))
```

---

## **Removendo elementos com del**

```python
del trabalhos[1]
print(trabalhos)
```

---

## **Índices negativos**

```python
print(trabalhos[-1])  # Último trabalho da lista
```

---

## **Adicionando elementos: append() e insert()**

### **append – adicionar ao final**

```python
trabalhos.append("Estábulos de Áugias")
```

### **insert – adicionar em qualquer posição**

```python
trabalhos.insert(1, "A Hidra de Lerna (retornada)")
```

---

## **Iterando listas com for**

### **Somando valores (exemplo fictício de força acumulada):**

```python
forcas = [10, 20, 30, 15]
total = 0

for f in forcas:
    total += f

print(total)
```

---

## **Trocando elementos (invertendo a lista)**

```python
trabalhos = ["Leão", "Hidra", "Javali", "Corça", "Aves"]
trabalhos[0], trabalhos[4] = trabalhos[4], trabalhos[0]
print(trabalhos)
```

### **Versão automática com loop:**

```python
length = len(trabalhos)

for i in range(length // 2):
    trabalhos[i], trabalhos[length - i - 1] = trabalhos[length - i - 1], trabalhos[i]

print(trabalhos)
```

---

## **LAB – Exemplo com Hércules**

### **Criando e modificando uma lista como no exercício dos Beatles**

```python
herois = []  # Etapa 1

herois.append("Hércules")
herois.append("Iolau")
herois.append("Anfitrião")  # Etapa 2

for aliado in ["Atena", "Hermes"]:  # Etapa 3
    herois.append(aliado)

del herois[3]   # Atena removida
del herois[3]   # Hermes removido  # Etapa 4

herois.insert(0, "Zeus")  # Etapa 5

print(herois)
```

---

## **Resumo final**

* Listas podem guardar vários tipos de dados.
* Podemos *indexar*, *modificar*, *inserir*, *remover* e *iterar* elementos.
* Usam `append()` para adicionar e `insert()` para posicionar.
* Podem ser acessadas também com índices negativos.
* A função `len()` retorna seu tamanho.
* O `for` pode iterar tanto por índice quanto por valor.

---

1. Variáveis e Strings
heroi = "Hércules"
tarefa = "Primeiro Trabalho: Matar o Leão de Neméia"

print(f"O herói {heroi} iniciou o seu {tarefa}.")

2. Condicional (if/else)
forca = 95  # força de Hércules em uma escala de 0 a 100

if forca > 90:
    print("Hércules derrotou o Leão de Neméia!")
else:
    print("Hércules precisa treinar mais.")

3. Lista e Loop
trabalhos = [
    "Leão de Neméia",
    "Hidra de Lerna",
    "Javali de Erimanto",
    "Cervas de Cerínia"
]

print("Alguns dos trabalhos de Hércules:")
for tarefa in trabalhos:
    print("-", tarefa)

4. Função
def realizar_trabalho(numero):
    trabalhos = {
        1: "Matar o Leão de Neméia",
        2: "Derrotar a Hidra de Lerna",
        3: "Capturar o Javali de Erimanto"
    }
    return f"Hércules está realizando o trabalho: {trabalhos.get(numero, 'Trabalho desconhecido')}"

print(realizar_trabalho(2))

5. Classe (POO básico)
class Heroi:
    def __init__(self, nome, forca):
        self.nome = nome
        self.forca = forca
    
    def lutar(self, inimigo):
        if self.forca >= inimigo["forca"]:
            return f"{self.nome} derrotou {inimigo['nome']}!"
        else:
            return f"{self.nome} foi derrotado por {inimigo['nome']}."

hercules = Heroi("Hércules", 98)

hidra = {"nome": "Hidra de Lerna", "forca": 100}

print(hercules.lutar(hidra))


Aqui está **um resumo claro, direto e bem organizado**, mantendo o formato **Markdown** conforme solicitado:

---

# **3.5 – Classificação de listas simples (Bubblesort)**

## **Visão geral**

Esta seção apresenta o algoritmo **Bubblesort**, uma forma simples (embora pouco eficiente) de ordenar listas. Ele funciona comparando elementos adjacentes e trocando-os quando estão fora de ordem, fazendo com que os maiores valores “subam” para o final da lista — como bolhas.

---

## **Como o Bubblesort funciona**

* Compara pares de elementos lado a lado.
* Se estiverem na ordem errada, troca-os.
* Após cada passagem, o maior elemento vai para o final da lista.
* O processo se repete até que nenhuma troca seja necessária.

---

## **Exemplo de implementação (uma passagem):**

```python
my_list = [8, 10, 6, 2, 4]

for i in range(len(my_list) - 1):
    if my_list[i] > my_list[i + 1]:
        my_list[i], my_list[i + 1] = my_list[i + 1], my_list[i]
```

---

## **Versão completa com detecção de trocas:**

```python
my_list = [8, 10, 6, 2, 4]
swapped = True

while swapped:
    swapped = False
    for i in range(len(my_list) - 1):
        if my_list[i] > my_list[i + 1]:
            swapped = True
            my_list[i], my_list[i + 1] = my_list[i + 1], my_list[i]

print(my_list)
```

---

## **Método nativo do Python**

Python já possui ferramentas mais eficientes de ordenação:

```python
my_list = [8, 10, 6, 2, 4]
my_list.sort()
print(my_list)  # [2, 4, 6, 8, 10]
```

Para inverter uma lista:

```python
lst = [5, 3, 1, 2, 4]
lst.reverse()
print(lst)  # [4, 2, 1, 3, 5]
```

---

## **Teste da Seção**

### **1. Saída do código:**

```python
lst = ["D", "F", "A", "Z"]
lst.sort()
print(lst)
```

**Saída:** `['A', 'D', 'F', 'Z']`

---

### **2. Saída do código:**

```python
a = 3
b = 1
c = 2

lst = [a, c, b]
lst.sort()
print(lst)
```

**Saída:** `[1, 2, 3]`

---

### **3. Saída do código:**

```python
a = "A"
b = "B"
c = "C"
d = " "

lst = [a, b, c, d]
lst.reverse()
print(lst)
```

**Saída:** `[' ', 'C', 'B', 'A']`

---

Aqui está o **resumo completo**, **organizado**, **objetivo**, **mantendo o arquivo em Markdown e todos os códigos**, conforme solicitado:

---

# **3.6 – Operações em Listas**

## **Visão Geral**

Nesta seção você aprende sobre:

* Como listas funcionam internamente.
* Como copiar listas corretamente usando **fatias (slices)**.
* Como usar **in** e **not in**.
* Programas simples usando listas.
* Exclusão de elementos e fatias com **del**.

---

## **3.6.1 – A vida interior das listas**

Atribuir uma lista a outra variável **não cria cópia**, apenas outro nome para o mesmo espaço na memória.

```python
list_1 = [1]
list_2 = list_1
list_1[0] = 2
print(list_2)  # [2]
```

---

## **3.6.2 – Os poderes do fatiamento**

Para copiar listas corretamente, use **slices**:

```python
list_1 = [1]
list_2 = list_1[:]   # cópia real
list_1[0] = 2
print(list_2)        # [1]
```

Fatiamento básico:

```python
my_list[start:end]  # copia do índice start até end-1
```

Exemplo:

```python
my_list = [10, 8, 6, 4, 2]
new_list = my_list[1:3]
print(new_list)  # [8, 6]
```

---

## **3.6.3 – Fatias com índices negativos**

Índices negativos também funcionam:

```python
my_list = [10, 8, 6, 4, 2]
new_list = my_list[1:-1]
print(new_list)  # [8, 6, 4]
```

Start maior que end → fatia vazia:

```python
new_list = my_list[-1:1]  # []
```

Omissão de start ou end:

```python
my_list[:3]  # do início até índice 2
my_list[3:]  # do índice 3 até o fim
my_list[:]   # cópia completa
```

Exemplo:

```python
my_list = [10, 8, 6, 4, 2]
new_list = my_list[:]
print(new_list)  # [10, 8, 6, 4, 2]
```

### **del com fatias**

```python
my_list = [10, 8, 6, 4, 2]
del my_list[1:3]
print(my_list)  # [10, 4, 2]

del my_list[:]  
print(my_list)  # []
```

Excluir a lista inteira:

```python
del my_list
print(my_list)  # erro
```

---

## **3.6.4 – Operadores `in` e `not in`**

Servem para verificar se um elemento existe ou não na lista.

```python
my_list = [1, 2, 3]
print(2 in my_list)     # True
print(5 not in my_list) # True
```

---

## **3.6.5 – Programas simples com listas**

### Encontrar o maior valor:

```python
my_list = [17, 3, 11, 5, 1, 9, 7, 15, 13]
largest = my_list[0]

for i in my_list:
    if i > largest:
        largest = i

print(largest)  # 17
```

Versão com fatia:

```python
for i in my_list[1:]:
    if i > largest:
        largest = i
```

---

### Encontrar um elemento na lista:

```python
my_list = [1, 2, 3, 4, 5]
to_find = 5
found = False

for i in range(len(my_list)):
    found = my_list[i] == to_find
    if found:
        break

if found:
    print("Elemento encontrado no índice", i)
else:
    print("ausente")
```

---

### Apostas da loteria (contar acertos):

```python
drawn = [5, 11, 9, 42, 3, 49]
bets = [3, 7, 11, 42, 34, 49]
hits = 0

for number in bets:
    if number in drawn:
        hits += 1

print(hits)  # 4
```

---

## **3.6.6 – LAB: Remover repetições**

Objetivo: criar uma nova lista sem elementos repetidos.

Ideia recomendada: criar nova lista e adicionar apenas números ainda não inseridos.

---

## **3.6.7 – Resumo da Seção**

### 1. Atribuição não copia listas:

```python
vehicles_one = ['carro', 'bicicleta', 'motor']
vehicles_two = vehicles_one
del vehicles_one[0]
print(vehicles_two)  # ['bicicleta', 'motor']
```

### 2. Copiar listas usando fatias:

```python
colors = ['vermelho', 'verde', 'laranja']
copy_all = colors[:]
copy_part = colors[0:2]
```

### 3. Índices negativos:

```python
sample = ["A", "B", "C", "D", "E"]
new = sample[2:-1]
print(new)  # ['C', 'D']
```

### 4. Start e end opcionais:

```python
my_list = [1, 2, 3, 4, 5]
print(my_list[2:])   # [3, 4, 5]
print(my_list[:2])   # [1, 2]
print(my_list[-2:])  # [4, 5]
```

### 5. Excluir com `del`:

```python
my_list = [1, 2, 3]
del my_list[0:2]  # [3]
del my_list[:]    # []
```

### 6. Operadores `in` e `not in`:

```python
my_list = ["A", "B", 1, 2]
print("A" in my_list)     # True
print("C" not in my_list) # True
print(2 not in my_list)   # False
```

---

## **3.6.8 – Teste da Seção**

### **1. Saída:**

```python
list_1 = ["A", "B", "C"]
list_2 = list_1
list_3 = list_2

del list_1[0]
del list_2[0]

print(list_3)  # ['C']
```

---

### **2. Saída:**

```python
list_1 = ["A", "B", "C"]
list_2 = list_1
list_3 = list_2

del list_1[0]
del list_2

print(list_3)  # ['B', 'C']
```

---

### **3. Saída:**

```python
del list_2[:]  # apaga conteúdo
print(list_3)  # []
```

---

### **4. Saída:**

```python
list_1 = ["A", "B", "C"]
list_2 = list_1[:]
list_3 = list_2[:]

del list_1[0]
del list_2[0]

print(list_3)  # ['A', 'B', 'C']
```

---

### **5. Preenchimento:**

```python
my_list = [1, 2, "in", True, "ABC"]

print(1 in my_list)       # True
print("A" not in my_list) # True
print(3 not in my_list)   # True
print(False not in my_list) # False
```

---

Claro! Aqui está **a mesma organização, limpeza e reescrita didática** que fiz para a seção 3.6 — agora para **a Seção 3.7 inteira**, num formato perfeito para um arquivo **Markdown**.

---

# **3.7 – Listas em Aplicações Avançadas**

## **Visão Geral**

Nesta seção você aprende:

* Como funcionam **listas aninhadas** (listas dentro de listas).
* Como criar **matrizes bidimensionais e tridimensionais**.
* Como usar **compreensões de lista** em níveis simples e avançados.
* Como aplicar listas multidimensionais em situações reais (tabuleiro de xadrez, clima, hotel etc.).

---

# **3.7.1 – Listas em Listas**

Listas podem conter qualquer tipo de dado — inclusive **outras listas**. Quando isso acontece, chamamos de **lista aninhada**.

Um exemplo clássico é um **tabuleiro de xadrez**:

* 8 linhas
* 8 colunas
* Cada posição é identificada por letra + número (A1, B5, H8 etc.)

### Criando uma linha do tabuleiro

```python
row = []
for i in range(8):
    row.append(WHITE_PAWN)
```

Essa lista representa uma fileira inteira preenchida com peões brancos.

---

## **Compreensão de Lista**

Uma forma mais curta de criar a mesma linha:

```python
row = [WHITE_PAWN for i in range(8)]
```

A compreensão de lista é formada por:

* **expressão**: o que será colocado na lista → `WHITE_PAWN`
* **loop**: quantas vezes inserir → `for i in range(8)`

### Exemplos:

#### **Exemplo 1 – Quadrados perfeitos**

```python
squares = [x ** 2 for x in range(10)]
```

#### **Exemplo 2 – Potências de 2**

```python
twos = [2 ** i for i in range(8)]
```

#### **Exemplo 3 – Filtrar ímpares**

```python
odds = [x for x in squares if x % 2 != 0]
```

---

# **3.7.2 – Matrizes Bidimensionais**

Vamos representar um tabuleiro vazio (8×8):

```python
board = []

for i in range(8):
    row = [EMPTY for i in range(8)]
    board.append(row)
```

Ou usando **compreensão aninhada**:

```python
board = [[EMPTY for i in range(8)] for j in range(8)]
```

### Acessando elementos

* Primeiro índice → linha
* Segundo índice → coluna

#### Exemplos:

```python
board[0][0] = ROOK      # Torre em A1
board[0][7] = ROOK      # Torre em H1
board[7][0] = ROOK      # Torre em A8
board[7][7] = ROOK      # Torre em H8

board[4][2] = KNIGHT    # Cavalo em C4
board[3][4] = PAWN      # Peão em E5
```

---

# **3.7.3 – Listas Multidimensionais: Aplicações Avançadas**

## **Exemplo 1 – Estação meteorológica**

Matriz 31×24 para registrar temperaturas por dia e hora:

```python
temps = [[0.0 for h in range(24)] for d in range(31)]
```

### Média da temperatura ao meio-dia

```python
total = 0.0

for day in temps:
    total += day[11]

average = total / 31
print("Temperatura média ao meio-dia:", average)
```

### Maior temperatura do mês

```python
highest = -100.0

for day in temps:
    for temp in day:
        if temp > highest:
            highest = temp

print("A maior temperatura foi:", highest)
```

### Contar dias quentes (≥ 20°C ao meio-dia)

```python
hot_days = 0

for day in temps:
    if day[11] > 20.0:
        hot_days += 1

print(hot_days, "dias estavam quentes.")
```

---

## **Exemplo 2 – Hotel (matriz tridimensional)**

Hotel com:

* 3 prédios
* 15 andares cada
* 20 quartos por andar

```python
rooms = [[[False for r in range(20)] 
          for f in range(15)] 
         for t in range(3)]
```

### Reservar quarto (prédio 2, andar 10, quarto 14):

```python
rooms[1][9][13] = True
```

### Liberar quarto (prédio 1, andar 5, quarto 2):

```python
rooms[0][4][1] = False
```

### Verificar vagas no 15º andar do 3º prédio:

```python
vacancy = 0

for room_number in range(20):
    if not rooms[2][14][room_number]:
        vacancy += 1
```

---

# **3.7.4 – Resumo da Seção**

## **1. Compreensões de lista**

Sintaxe geral:

```python
[expressao for elemento in lista if condicional]
```

Exemplo:

```python
cubed = [num ** 3 for num in range(5)]
print(cubed)  # [0, 1, 8, 27, 64]
```

---

## **2. Matrizes (listas bidimensionais)**

```python
table = [
    [":(", ":)", ":(", ":)"],
    [":)", ":(", ":)", ":)"],
    [":(", ":)", ":)", ":("],
    [":)", ":)", ":)", ":("]
]

print(table[0][0])  # ':('
print(table[0][3])  # ':)'
```

---

## **3. Listas N-dimensionais**

Python permite quantos níveis forem necessários:

```python
cube = [
    [[':(', 'x', 'x'],
     [':)', 'x', 'x'],
     [':(', 'x', 'x']],

    [[':)', 'x', 'x'],
     [':(', 'x', 'x'],
     [':)', 'x', 'x']],

    [[':(', 'x', 'x'],
     [':)', 'x', 'x'],
     [':)', 'x', 'x']]
]

print(cube[0][0][0])  # ':('
print(cube[2][2][0])  # ':)'
```

---

Ótimo! Aqui está o **resumo em formato Markdown**, conforme você pediu, mantendo a estrutura mas deixando o texto mais objetivo.

---

# **3.5 — Classificação de Listas Simples (Bubblesort) — Resumo**

## **🔹 3.5.1 — O que é o Bubblesort**

O *Bubblesort* é um algoritmo simples de ordenação que compara elementos **adjacentes** em uma lista e troca seus valores quando estão fora de ordem.
O processo é repetido várias vezes até que nenhuma troca seja necessária.

* Ordenação **crescente**: cada elemento deve ser menor ou igual ao seguinte.
* Ordenação **decrescente**: cada elemento deve ser maior ou igual ao seguinte.

A ideia principal:

* Comparar pares adjacentes.
* Trocar se estiverem na ordem errada.
* A cada passagem, o maior elemento “flutua” para o final — como uma **bolha**.

---

## **🔹 3.5.2 — Ordenando uma lista**

Para realizar a ordenação, usamos uma variável auxiliar, normalmente chamada `swapped`, que indica se alguma troca ocorreu durante a passagem:

```python
my_list = [8, 10, 6, 2, 4]
swapped = True

while swapped:
    swapped = False
    for i in range(len(my_list) - 1):
        if my_list[i] > my_list[i + 1]:
            swapped = True
            my_list[i], my_list[i + 1] = my_list[i + 1], my_list[i]

print(my_list)
```

Se nenhuma troca ocorrer, significa que a lista já está ordenada.

---

## **🔹 Versão Python com entrada do usuário**

Existe também uma versão interativa, onde o usuário pode digitar os valores da lista antes da ordenação.

---

## **🔹 Usando o sort() — modo Pythonic**

Embora o Bubblesort seja útil para aprendizado, o Python já possui um método eficiente para ordenar listas:

```python
my_list = [8, 10, 6, 2, 4]
my_list.sort()
print(my_list)
# saída: [2, 4, 6, 8, 10]
```

Também podemos inverter a ordem com:

```python
my_list.reverse()
```

---

## **🔹 3.5.4 — Resumo da seção**

1. `sort()` ordena uma lista em ordem crescente.
2. `reverse()` inverte a lista.
3. O Bubblesort funciona trocando elementos adjacentes em várias passagens.
4. O algoritmo é simples, porém **ineficiente** para listas grandes.

---

## **🔹 3.5.5 — Teste**

**Pergunta 1**

```python
lst = ["D", "F", "A", "Z"]
lst.sort()
print(lst)
```

→ `['A', 'D', 'F', 'Z']`

**Pergunta 2**

```python
a = 3
b = 1
c = 2
lst = [a, c, b]
lst.sort()
print(lst)
```

→ `[1, 2, 3]`

**Pergunta 3**

```python
a = "A"
b = "B"
c = "C"
d = " "
lst = [a, b, c, d]
lst.reverse()
print(lst)
```

→ `[' ', 'C', 'B', 'A']`

---

Aqui está o **resumo em Markdown**, mantendo apenas o essencial da seção e **incluindo todos os códigos em MD**, conforme você pediu.

---

# **4.2 — Como as Funções se Comunicam com o Ambiente (Resumo)**

## **📌 4.2.1 — Funções Parametrizadas**

Funções podem receber valores externos por meio de **parâmetros**, permitindo que seu comportamento mude conforme os argumentos enviados.

* **Parâmetros**: vivem *dentro* da função.
* **Argumentos**: valores *enviados de fora* da função.

Exemplo básico:

```python
def message(number):
    print("Digite um número:", number)

message(1)
```

### **Shadowing (Sombreamento)**

Um parâmetro pode ter o mesmo nome de uma variável externa, mas ele *não interfere* nela:

```python
def message(number):
    print("Digite um número:", number)

number = 1234
message(1)
print(number)
```

---

## **📌 Funções com Mais Parâmetros**

```python
def message(what, number):
    print("Entrar", what, "número", number)

message("telefone", 11)
message("preço", 5)
```

---

## **📌 4.2.2 — Passagem Posicional**

Os argumentos seguem a **ordem dos parâmetros**.

```python
def my_function(a, b, c):
    print(a, b, c)

my_function(1, 2, 3)
```

Exemplo social:

```python
def introduction(first_name, last_name):
    print("Olá meu nome é", first_name, last_name)

introduction("Luke", "Skywalker")
```

---

## **📌 4.2.3 — Passagem por Palavra-Chave**

A ordem **não importa**, pois cada argumento aponta para seu parâmetro.

```python
introduction(first_name="James", last_name="Bond")
introduction(last_name="Skywalker", first_name="Luke")
```

Erro ao usar nome inexistente:

```python
introduction(surname="Skywalker", first_name="Luke")
# TypeError
```

---

## **📌 4.2.4 — Mistura de Posicional + Palavra-Chave**

Regra: **posicionais antes de palavra-chave**.

```python
def adding(a, b, c):
    print(a, "+", b, "+", c, "=", a + b + c)

adding(3, c=1, b=2)
```

Erro ao enviar dois valores para o mesmo parâmetro:

```python
adding(3, a=1, b=2)
# TypeError
```

---

## **📌 4.2.5 — Parâmetros com Valores Padrão**

Um parâmetro pode ter um valor predefinido:

```python
def introduction(first_name, last_name="Smith"):
    print("Olá meu nome é", first_name, last_name)

introduction("Henry")
```

Ambos com padrão:

```python
def introduction(first_name="John", last_name="Smith"):
    print("Olá meu nome é", first_name, last_name)

introduction()
```

---

## **📌 4.2.6 — Resumo Rápido da Seção**

### **Funções com 1, 2 e 3 parâmetros**

```python
def hi(name):
    print("Oi,", name)

def hi_all(name_1, name_2):
    print("Oi,", name_2)
    print("Oi,", name_1)

def address(street, city, postal_code):
    print("Seu endereço é:", street, "St.,", city, postal_code)
```

---

### **Passagem posicional**

```python
def subtra(a, b):
    print(a - b)

subtra(5, 2)   # 3
subtra(2, 5)   # -3
```

### **Passagem por palavra-chave**

```python
subtra(a=5, b=2)
subtra(b=2, a=5)
```

### **Mistura dos dois**

```python
subtra(5, b=2)
```

### ❌ Erro: posicional após keyword

```python
subtra(a=5, 2)   # SyntaxError
```

---

### **Valor padrão**

```python
def name(first_name, last_name="Smith"):
    print(first_name, last_name)

name("Andy")              # Andy Smith
name("Betty", "Johnson")  # Betty Johnson
```

---

# **4.2.7 — Teste da Seção (com respostas)**

### **Pergunta 1**

```python
def intro(a="James Bond", b="Bond"):
    print("Meu nome é", b + ".", a + ".")

intro()
```

**Saída:**
`Meu nome é Bond. James Bond.`

---

### **Pergunta 2**

```python
def intro(a="James Bond", b="Bond"):
    print("Meu nome é", b + ".", a + ".")

intro(b="Sean Connery")
```

**Saída:**
`Meu nome é Sean Connery. James Bond.`

---

### **Pergunta 3**

```python
def intro(a, b="Bond"):
    print("Meu nome é", b + ".", a + ".")

intro("Susan")
```

**Saída:**
`Meu nome é Bond. Susan.`

---

### **Pergunta 4**

```python
def add_numbers(a, b=2, c):
    print(a + b + c)

add_numbers(a=1, c=3)
```

❌ **Erro**

Porque um parâmetro com valor padrão (`b=2`) não pode vir antes de um parâmetro obrigatório (`c`).
O correto seria:

```python
def add_numbers(a, c, b=2):
    print(a + b + c)
```

---

Aqui está o **resumo completo**, **mantendo todos os códigos** e **formatado em Markdown (MD)** conforme solicitado.

---

# **4.3 – Retornando um resultado de uma função**

## **4.3.1 – A instrução `return`**

Funções podem produzir **efeitos** (como imprimir no console) ou **retornar valores** usando `return`.

### **1. `return` sem expressão**

Encerra a função imediatamente.

```python
def happy_new_year(wishes=True):
    print("Três...")
    print("Duas...")
    print("Uma...")
    if not wishes:
        return
    print("Feliz Ano Novo!")
```

Exemplos:

```python
happy_new_year()
happy_new_year(False)
```

---

### **2. `return` com expressão**

Termina a função **e devolve um valor**.

```python
def boring_function():
    return 123

x = boring_function()
print(x)
```

O valor retornado pode ser usado ou ignorado:

```python
def boring_function():
    print("'Modo de tédio' ON.")
    return 123

boring_function()
```

---

## **4.3.2 – O valor especial `None`**

`None` representa *ausência de valor*.
Se uma função **não possui `return`**, ela retorna `None` automaticamente.

Exemplo:

```python
print(None + 2)  # ERRO
```

```python
value = None
if value is None:
    print("Sem valor")
```

Função que retorna `None` quando não há retorno explícito:

```python
def strange_function(n):
    if n % 2 == 0:
        return True
```

Testando:

```python
print(strange_function(2))  # True
print(strange_function(1))  # None
```

---

## **4.3.3 – Listas e funções**

### **Passando listas como argumento**

Sim, é possível.

```python
def list_sum(lst):
    s = 0
    for elem in lst:
        s += elem
    return s

print(list_sum([5, 4, 3]))  # 12
```

Erro ao passar algo não iterável:

```python
print(list_sum(5))  # TypeError
```

---

### **Retornando listas**

Funções também podem devolver listas.

```python
def list_reverse(n):
    lst = []
    for i in range(n, -1, -1):
        lst.append(i)
    return lst

print(list_reverse(4))  # [4, 3, 2, 1, 0]
```

---

# ✔ **Resumo Geral**

* `return` encerra a função e pode devolver um valor.
* Sem `return`, a função devolve **None**.
* `None` só deve ser comparado usando `is None`.
* Funções podem receber listas e também retornar listas.
* Resultados podem ser usados ou ignorados.

---

4.3.8   LAB   Convertendo o consumo de combustível
O consumo de combustível de um carro pode ser expresso de várias maneiras diferentes. Por exemplo, na Europa, ele é mostrado como a quantidade de combustível consumida por 100 quilômetros.

Nos EUA, é mostrado como o número de quilômetros percorridos por um carro usando um litro de combustível.

Sua tarefa é escrever um par de funções convertendo l/100 km em mpg e vice-versa.

As funções:

são nomeados liters_100km_to_miles_gallon e miles_gallon_to_liters_100km respectivamente;
use um argumento (o valor correspondente aos nomes)
Preencha o código no editor e execute-o para verificar se a sua saída é igual à nossa.

Aqui estão algumas informações para ajudá-lo:

1 milha americana = 1609.344 metros;
1 galão americano = 3,785411784 litros.
Saída prevista:

Output
60.31143162393162
31.36194444444444
23.52145833333333
3.9007393587617467
7.490910297239916
10.009131205673757
play_arrow
sync
download
light_mode
dark_mode
Console 
terminal
sync
Dica
4.3.9 RESUMO DA SEÇÃO
1. Você pode usar a palavra-chave return para informar uma função para retornar algum valor. A declaração de return sai da função, por exemplo:


def multiply(a, b):
    return a * b
 
print(multiply(3, 4)) # saídas: 12
 
 
def multiply(a, b):
    return
 
print(multiply(3, 4)) # saídas: None
 
2. O resultado de uma função pode ser facilmente atribuído a uma variável, por exemplo:


def wishes():
    return "Feliz aniversário!"
 
w = wishes()
 
print(w) # saídas: Feliz aniversário!
 
Veja a diferença de saída nos dois exemplos a seguir:


# Exemplo 1
def wishes():
    print("Meus desejos")
    return "Feliz aniversário!"
 
wishes() # saídas: Meus desejos
 
 
# Exemplo 2
def wishes():
    print("Meus desejos")
    return "Feliz aniversário!"
 
print(wishes())
 
# saídas: Meus desejos
# Feliz aniversário!
 
3. Você pode usar uma lista como argumento de função, por exemplo:


def hi_everybody(my_list):
    for name in my_list:
   "woda": "água",
        print("Oi,", name)
 
hi_everybody(["Adão", "John", "Lucy"])
 
4. Uma lista também pode ser um resultado de função, por exemplo:


def create_list(n):
    my_list = []
    for i in range(n):
        my_list.append(i)
    return my_list
 
print(create_list(5))
 
4.3.10 TESTE DA SEÇÃO
Pergunta 1: Qual é a saída do trecho de código?


def hi():
    return
    print("Oi!")
 
hi()
 
Verificar
Pergunta 2: Qual é a saída do trecho de código?


def is_int(data):
    if type(data) == int:
        return True
    elif type(data) == float:
        return False
 
print(is_int(5))
print(is_int(5.0))
print(is_int("5"))
 
Verificar
Pergunta 3: Qual é a saída do trecho de código?


def even_num_lst(ran):
    lst = []
    for num in range(ran):
        if num % 2 == 0:
            lst.append(num)
    return lst
 
print(even_num_lst(11))
 
Verificar
Pergunta 4: Qual é a saída do trecho de código?


def list_updater(lst):
    upd_list = []
    for elem in lst:
        elem **= 2
        upd_list.append(elem)
    return upd_list
 
foo = [1, 2, 3, 4, 5]
print(list_updater(foo))


4.4 Seção 4 - Escopos em Python
Role para comecar  


Nesta parte do curso, você aprenderá sobre escopos em Python e a palavra-chave global. Ao final da seção, você será capaz de distinguir entre variáveis locais e globais e saberá como utilizar o mecanismo de namespaces em seus programas.

4.4.1 Funções e escopos
Vamos começar com uma definição:

O escopo de um nome (por exemplo, um nome de variável) é a parte de um código onde o nome é reconhecível corretamente.

Por exemplo, o escopo do parâmetro de uma função é a própria função. O parâmetro está inacessível fora da função.

Venham conferir. Olhe para o código no editor. O que acontecerá quando você executá-lo?

play_arrow
sync
download
light_mode
dark_mode
Console 
terminal
sync
O programa falhará quando executado. A mensagem de erro será:

Output
NameError: name 'x' is not defined
Isso é de se esperar.

Vamos conduzir alguns experimentos com você para mostrar como o Python cria escopos e como você pode usá-los em seu benefício.

Vamos começar verificando se uma variável criada fora de qualquer função é visível dentro das funções. Em outras palavras, o nome de uma variável se propaga no corpo de uma função?

Olhe para o código no editor. Nossa cobaia está lá.

play_arrow
sync
download
light_mode
dark_mode
Console 
terminal
sync
O resultado do teste é positivo - o código gera:

Output
Eu conheço aquela variável? 1
1
A resposta é: uma variável existente fora de uma função tem escopo dentro do corpo da função.

Essa regra tem uma exceção muito importante. Vamos tentar encontrar.

Vamos fazer uma pequena alteração no código:


def my_function():
    var = 2
    print("Eu conheço aquela variável?", var)
 
 
var = 1
my_function()
print(var)
 
O resultado também mudou - o código produz uma saída ligeiramente diferente agora:

Output
Eu conheço aquela variável? 2
1
O que aconteceu?

a variável var criada dentro da função não é a mesma que quando definida fora dela - parece que há duas variáveis diferentes com o mesmo nome;
além disso, a variável da função oculta a variável que vem do mundo exterior.
Podemos tornar a regra anterior mais precisa e adequada:

Uma variável existente fora de uma função tem escopo dentro do corpo da função, excluindo aquelas que definem uma variável com o mesmo nome.

Também significa que o escopo de uma variável existente fora de uma função é suportado apenas ao obter seu valor (leitura). A atribuição de um valor força a criação da própria variável da função.

Certifique-se de entender bem isso e realizar suas próprias experiências.

4.4.2 Funções e escopos: a palavra-chave global
Felizmente, você deve ter chegado à seguinte pergunta: isso significa que uma função não é capaz de modificar uma variável definida fora dela? Isso criaria muito desconforto.

Felizmente, a resposta é não.

Há um método Python especial que pode estender o escopo de uma variável de uma forma que inclua o corpo da função (mesmo se você quiser não apenas ler os valores, mas também modificá-los).

Tal efeito é causado por uma palavra-chave chamada global:


global name
global name1, name2, ...
 
Usar essa palavra-chave dentro de uma função com o nome (ou nomes separados por vírgulas) de uma variável (ou variáveis), força o Python a não criar uma nova variável dentro da função - a que pode ser acessada de fora será usada.

Em outras palavras, esse nome se torna global (tem escopo global e não importa se é o assunto de leitura ou atribuição).

Olhe para o código no editor.

play_arrow
sync
download
light_mode
dark_mode
Console 
terminal
sync
Adicionamos global à função.

O código agora gera:

Output
Eu conheço aquela variável? 2
2
Isso deve ser evidência suficiente para mostrar que a palavra-chave global faz o que promete.

4.4.3 Como a função interage com seus argumentos
Agora vamos descobrir como a função interage com seus argumentos.

O código no editor deve ensinar alguma coisa. Como você pode ver, a função altera o valor de seu parâmetro. A mudança afeta o argumento?

play_arrow
sync
download
light_mode
dark_mode
Console 
terminal
sync
Execute o programe e verifique.

A saída do código é:

Output
Eu obtive 1
Eu tenho 2
1
A conclusão é óbvia - alterar o valor do parâmetro não se propaga fora da função (em qualquer caso, não quando a variável é escalar, como no exemplo).

Isso também significa que uma função recebe o valor do argumento, não o próprio argumento. Isso se aplica a escalares.

Vale a pena verificar como ele funciona com listas (você se lembra das particularidades de atribuir fatias de lista versus atribuir listas como um todo?).

O exemplo a seguir esclarecerá a questão:


def my_function(my_list_1):
    print("Print #1:", my_list_1)
    print("Print #2:", my_list_2)
    my_list_1 = [0, 1]
    print("Print #3:", my_list_1)
    print("Print #4:", my_list_2)
 
 
my_list_2 = [2, 3]
my_function(my_list_2)
print("Print #5:", my_list_2)
 
A saída do código é:

Output
Print #1: [2, 3]
Print #2: [2, 3]
Print #3: [0, 1]
Print #4: [2, 3]
Print #5: [2, 3]
Parece que a regra anterior ainda funciona.

Por fim, você pode ver a diferença no exemplo abaixo:


def my_function(my_list_1):
    print("Print #1:", my_list_1)
    print("Print #2:", my_list_2)
    del my_list_1[0] # Pay attention to this line.
    print("Print #3:", my_list_1)
    print("Print #4:", my_list_2)
 
 
my_list_2 = [2, 3]
my_function(my_list_2)
print("Print #5:", my_list_2)
 
Não alteramos o valor do parâmetro my_list_1 (já sabemos que ele não afetará o argumento), mas sim modificar a lista identificada por ele.

A saída pode ser surpreendente. Execute o código e verifique:

Output
Print #1: [2, 3]
Print #2: [2, 3]
Print #3: [3]
Print #4: [3]
Print #5: [3]
Você pode explicar?

Vamos tentar:

se o argumento for uma lista, a alteração do valor do parâmetro correspondente não afeta a lista (lembre-se: as variáveis que contêm listas são armazenadas de forma diferente de escalares)
mas se você alterar uma lista identificada pelo parâmetro (Nota: a lista, não o parâmetro!), a lista refletirá a alteração.
É hora de escrever alguns exemplos de funções. Você fará isso na próxima seção.

4.4.4 RESUMO DA SEÇÃO
1. Uma variável que existe fora de uma função tem escopo dentro do corpo da função (exemplo 1), a menos que a função defina uma variável com o mesmo nome (exemplo 2 e exemplo 3), por exemplo:

Exemplo 1:


var = 2
 
 
def mult_by_var(x):
    return x * var
 
 
print(mult_by_var(7)) # saídas: 14
 
Exemplo 2:


def mult(x):
    var = 5
    return x * var
 
 
print(mult(7)) # saídas: 35
 
Exemplo 3:


def mult(x):
    var = 7
    return x * var
 
 
var = 3
print(mult(7)) # saídas: 49
 
2. Uma variável que existe dentro de uma função tem escopo dentro do corpo da função (exemplo 4), por exemplo:

Exemplo 4:


def adding(x):
    var = 7
    return x + var
 
 
print(adding(4)) # saídas: 11
print(var) # NameError
 
3. Você pode usar a palavra-chave global seguida por um nome de variável para tornar o escopo da variável global, por exemplo:


var = 2
print(var) # saídas: 2
 
 
def return_var():
    global var
    var = 5
    return var
 
 
print(return_var()) # saídas: 5
print(var) # saídas: 5
 
4.4.5 TESTE DA SEÇÃO
Pergunta 1: Qual é a saída do trecho de código?


def message():
    alt = 1
    print("Olá Mundo!")
 
 
print(alt)
 
Verificar
Pergunta 2: Qual é a saída do trecho de código?


a = 1
 
 
def fun():
    a = 2
    print(a)
 
 
fun()
print(a)
 
Verificar
Pergunta 3: Qual é a saída do trecho de código?


a = 1
 
 
def fun():
    global a
    a = 2
    print(a)
 
 
fun()
a = 3
print(a)
 
Verificar
Pergunta 4: Qual é a saída do trecho de código?


a = 1
 
 
def fun():
    global a
    a = 2
    print(a)
 
 
a = 3
fun()
print(a)



4.4 – Escopos em Python

Nesta seção, você aprenderá sobre escopos, variáveis locais e globais, e como a palavra-chave global afeta o comportamento das variáveis dentro das funções.

4.4.1 – Funções e Escopos

Escopo é a região do código onde um nome (variável) é reconhecido.

O escopo de um parâmetro é apenas o interior da função.

Variáveis externas podem ser lidas dentro de funções.

Mas, se você atribuir a uma variável dentro da função, ela se torna local, ocultando a variável global.

Exemplo que falha por falta de escopo:

NameError: name 'x' is not defined

🔹 Exemplo 1 — Variável externa lida dentro da função
def my_function():
    print("Eu conheço aquela variável?", var)

var = 1
my_function()
print(var)


Saída:

Eu conheço aquela variável? 1
1

🔹 Exemplo 2 — Variável local esconde a global
def my_function():
    var = 2
    print("Eu conheço aquela variável?", var)

var = 1
my_function()
print(var)


Saída:

Eu conheço aquela variável? 2
1


Regra:

Variáveis externas são visíveis na função até que a função defina outra variável com o mesmo nome.

4.4.2 – A palavra-chave global

Se quiser que a função modifique uma variável global, use global.

global nome
global n1, n2, ...

Exemplo com global:
def my_function():
    global var
    var = 2
    print("Eu conheço aquela variável?", var)

var = 1
my_function()
print(var)


Saída:

Eu conheço aquela variável? 2
2

4.4.3 – Como funções interagem com seus argumentos
🔹 Modificar um parâmetro escalar não afeta o argumento externo
def my_function(a):
    print("Eu obtive", a)
    a = 2
    print("Eu tenho", a)

a = 1
my_function(a)
print(a)


Saída:

Eu obtive 1
Eu tenho 2
1


Funções recebem o valor, não a variável em si.

🔹 Com listas: alterar o parâmetro não altera a lista original
def my_function(my_list_1):
    print("Print #1:", my_list_1)
    print("Print #2:", my_list_2)
    my_list_1 = [0, 1]
    print("Print #3:", my_list_1)
    print("Print #4:", my_list_2)

my_list_2 = [2, 3]
my_function(my_list_2)
print("Print #5:", my_list_2)


Saída:

Print #1: [2, 3]
Print #2: [2, 3]
Print #3: [0, 1]
Print #4: [2, 3]
Print #5: [2, 3]

🔹 Mas modificar a lista (não o parâmetro) afeta a original
def my_function(my_list_1):
    print("Print #1:", my_list_1)
    print("Print #2:", my_list_2)
    del my_list_1[0]
    print("Print #3:", my_list_1)
    print("Print #4:", my_list_2)

my_list_2 = [2, 3]
my_function(my_list_2)
print("Print #5:", my_list_2)


Saída:

Print #1: [2, 3]
Print #2: [2, 3]
Print #3: [3]
Print #4: [3]
Print #5: [3]


Se o argumento é uma lista, modificações internas afetam a lista original.

4.4.4 – RESUMO DA SEÇÃO
1. Variáveis externas são visíveis dentro da função, exceto se a função criar uma variável com o mesmo nome
Exemplo 1:
var = 2
def mult_by_var(x):
    return x * var

print(mult_by_var(7))  # 14

Exemplo 2:
def mult(x):
    var = 5
    return x * var

print(mult(7))  # 35

Exemplo 3:
def mult(x):
    var = 7
    return x * var

var = 3
print(mult(7))  # 49

2. Variáveis criadas dentro da função só existem lá
def adding(x):
    var = 7
    return x + var

print(adding(4))  # 11
print(var)        # NameError

3. Use global para modificar variáveis externas
var = 2
print(var)

def return_var():
    global var
    var = 5
    return var

print(return_var())  # 5
print(var)           # 5

4.4.5 – TESTE DA SEÇÃO
Pergunta 1 — Saída?
def message():
    alt = 1
    print("Olá Mundo!")

print(alt)

Pergunta 2 — Saída?
a = 1

def fun():
    a = 2
    print(a)

fun()
print(a)

Pergunta 3 — Saída?
a = 1

def fun():
    global a
    a = 2
    print(a)

fun()
a = 3
print(a)

Pergunta 4 — Saída?
a = 1

def fun():
    global a
    a = 2
    print(a)

a = 3
fun()
print(a)




Aqui está **um resumo didático**, **organizado**, **limpo** e **em formato Markdown (MD)**, contendo **apenas o essencial** da Seção 5 e **todos os códigos bem estruturados**.
Perfeito para estudo, revisão ou uso no GitHub.

---

# 📘 Seção 5 – Funções com Múltiplos Parâmetros

### *Resumo Didático + Exemplos em Python*

Esta seção apresenta funções com múltiplos parâmetros, conversões de unidades, verificação de triângulos, cálculos matemáticos, fatoriais, Fibonacci e recursão.

---

## ## 1. 🧮 Calculadora de IMC (BMI)

### Fórmula

[
IMC = \frac{peso}{altura^2}
]

### ✔ Versão com validação

```python
def bmi(weight, height):
    if height < 1.0 or height > 2.5 or weight < 20 or weight > 200:
        return None
    return weight / height ** 2
```

### ✔ Conversões (libras → kg / pés e polegadas → metros)

```python
def lb_to_kg(lb):
    return lb * 0.45359237

def ft_and_inch_to_m(ft, inch=0.0):
    return ft * 0.3048 + inch * 0.0254
```

### Exemplo completo

```python
print(bmi(weight=lb_to_kg(176), height=ft_and_inch_to_m(5, 7)))
```

---

## ## 2. 🔺 Triângulos (Validação, Ângulo Reto e Área)

### ✔ Testar se três lados formam um triângulo

```python
def is_a_triangle(a, b, c):
    return a + b > c and b + c > a and c + a > b
```

### ✔ Verificar triângulo retângulo (Teorema de Pitágoras)

```python
def is_a_right_triangle(a, b, c):
    if not is_a_triangle(a, b, c):
        return False
    if c > a and c > b:
        return c ** 2 == a ** 2 + b ** 2
    if a > b and a > c:
        return a ** 2 == b ** 2 + c ** 2
    return b ** 2 == a ** 2 + c ** 2
```

### ✔ Área de um triângulo (Fórmula de Heron)

```python
def heron(a, b, c):
    p = (a + b + c) / 2
    return (p * (p - a) * (p - b) * (p - c)) ** 0.5

def area_of_triangle(a, b, c):
    if not is_a_triangle(a, b, c):
        return None
    return heron(a, b, c)
```

---

## ## 3. ✖ Fatoriais (Iterativo)

```python
def factorial_function(n):
    if n < 0:
        return None
    if n < 2:
        return 1

    product = 1
    for i in range(2, n + 1):
        product *= i
    return product
```

---

## ## 4. 🔢 Sequência de Fibonacci (Iterativo)

```python
def fib(n):
    if n < 1:
        return None
    if n < 3:
        return 1
    
    elem_1 = elem_2 = 1
    for i in range(3, n + 1):
        elem_1, elem_2 = elem_2, elem_1 + elem_2
    return elem_2
```

---

## ## 5. 🔁 Recursão

Recursão é quando uma função **chama a si mesma**.
É elegante, mas pode ser perigosa sem *casos base*.

### ✔ Fibonacci recursivo

```python
def fib(n):
    if n < 1:
        return None
    if n < 3:
        return 1
    return fib(n - 1) + fib(n - 2)
```

### ✔ Fatorial recursivo

```python
def factorial(n):
    if n < 0:
        return None
    if n < 2:
        return 1
    return n * factorial(n - 1)
```

---

# ## 📌 Resumo da Seção

1. Funções podem receber vários parâmetros e chamar outras funções.
2. Recursão é poderosa, porém exige um caso base para evitar loops infinitos.
3. Conversions simples permitem trabalhar com unidades diferentes.
4. Triângulos podem ser verificados com desigualdades e Pitágoras.
5. Cálculos como IMC, área e sequências matemáticas se tornam mais fáceis com funções.

---

# ## 📝 Testes da Seção

### ❓**Pergunta 1**

O que acontece ao rodar?

```python
def factorial(n):
    return n * factorial(n - 1)

print(factorial(4))
```

**Resposta:**
→ Loop recursivo infinito → *RecursionError*, pois **não existe caso base**.

---

### ❓**Pergunta 2**

```python
def fun(a):
    if a > 30:
        return 3
    else:
        return a + fun(a + 3)

print(fun(25))
```

**Resposta:**
→ **25 + 28 + 31 → 25 + 28 + 3 = 56**

---


Aqui está **todo o conteúdo convertido para Markdown (MD)**, **organizado**, **resumido onde possível**, **com todos os códigos preservados** e **formatado corretamente**.

---

# 📘 4.6 — Tuplas e Dicionários

Bem-vindo à Seção 6!
Aqui você aprenderá:

* O que são **tipos de sequência**
* O conceito de **mutabilidade**
* Como usar **tuplas**
* Como usar **dicionários**
* Como eles podem trabalhar **juntos**

---

# ## 4.6.1 — Tipos de sequência e mutabilidade

### ▶️ Tipos de sequência

Uma **sequência** é um tipo capaz de armazenar vários valores que podem ser percorridos com `for`.

Exemplos:

* listas
* tuplas
* strings

### ▶️ Mutabilidade

* **Mutáveis:** podem ser alterados in place (ex.: listas)

  ```python
  lista.append(1)
  ```
* **Imutáveis:** não podem ser modificados (ex.: tuplas)
  Alterar exige criar um novo objeto.

---

# ## 4.6.2 — Tuplas

### ▶️ Criando tuplas

```python
tuple_1 = (1, 2, 4, 8)
tuple_2 = 1., .5, .25, .125
```

### ▶️ Imprimindo

```
(1, 2, 4, 8)
(1.0, 0.5, 0.25, 0.125)
```

### ▶️ Tuplas especiais

Tupla vazia:

```python
empty_tuple = ()
```

Tupla de um elemento:

```python
one = (1,)
one2 = 1.,
```

> ❗ Sem vírgula → não é tupla.

### ▶️ Acessando elementos

```python
my_tuple = (1, 10, 100, 1000)
print(my_tuple[0])
print(my_tuple[-1])
```

### ▶️ Tuplas são imutáveis

Isto gera erro:

```python
my_tuple.append(1000)
del my_tuple[0]
my_tuple[1] = 10
```

### ▶️ Outras operações válidas

```python
len(my_tuple)
tuple_a + tuple_b
tuple_a * 3
1 in my_tuple
```

### ▶️ Atribuição múltipla com tuplas

```python
t1, t2, t3 = (1,), (2,), (3,)

t1, t2, t3 = t2, t3, t1
```

---

# ## 4.6.3 — Dicionários

Dicionários armazenam pares **chave → valor**.

### ▶️ Criando dicionários

```python
dictionary = {"gato": "chat", "cachorro": "chien", "cavalo": "cheval"}
phone_numbers = {"chefe": 5551234567, "Suzy": 22657854310}
empty = {}
```

### ▶️ Acessando valores

```python
print(dictionary["gato"])      # chat
print(phone_numbers["Suzy"])   # 22657854310
```

> ❗ Usar chave inexistente gera erro.

### ▶️ Evitando erro com `in`

```python
if "gato" in dictionary:
    print(dictionary["gato"])
```

### ▶️ Modificando valores

```python
dictionary["gato"] = "minou"
```

### ▶️ Inserindo nova chave

```python
dictionary["swan"] = "cygne"
```

Com `update()`:

```python
dictionary.update({"pato": "canard"})
```

### ▶️ Remover chaves

```python
del dictionary["cachorro"]
dictionary.popitem()  # remove último item
```

---

# ## 4.6.4 — Métodos importantes

### 🔑 `keys()`

```python
for key in dictionary.keys():
    print(key, dictionary[key])
```

### 🔄 `items()`

```python
for key, value in dictionary.items():
    print(key, "->", value)
```

### 🔍 `values()`

```python
for value in dictionary.values():
    print(value)
```

### 🧹 Ordenando chaves

```python
for key in sorted(dictionary.keys()):
    print(key, dictionary[key])
```

---

# ## 4.6.5 — Tuplas + dicionários juntos

### ▶️ Programa exemplo: médias de alunos

```python
school_class = {}

while True:
    name = input("Digite o nome do aluno: ")
    if name == "":
        break
    
    score = int(input("Insira a pontuação (0-10): "))
    if score not in range(0, 11):
        break
    
    if name in school_class:
        school_class[name] += (score,)
    else:
        school_class[name] = (score,)

for name in sorted(school_class.keys()):
    total = 0
    count = 0
    for score in school_class[name]:
        total += score
        count += 1
    print(name, ":", total / count)
```

---

# ## 4.6.6 — RESUMO

## 🎯 Tuplas — pontos principais

* imutáveis
* ordenadas
* podem conter tipos diferentes
* suportam: `len`, concatenação, multiplicação, `in`, loops

Exemplos:

```python
tuple_1 = (1, 2, 3)
len(tuple_1)
tuple_1 + (4, 5)
tuple_1 * 2
```

Criando tuplas:

```python
empty = ()
one = (1,)
t = tuple([1,2,3])
```

Convertendo:

```python
list_to_tuple = tuple([1,2,3])
tuple_to_list = list((1,2,3))
```

---

## 🎯 Dicionários — pontos principais

* mutáveis
* armazenam pares `chave: valor`
* acessados por chave (não por índice)
* métodos úteis: `keys()`, `items()`, `values()`, `update()`, `popitem()`

Exemplos:

```python
d = {"a": 1, "b": 2}
d["c"] = 3
del d["a"]

for k,v in d.items():
    print(k, v)
```

---

Aqui está **um resumo em formato Markdown (MD)**, **bem organizado**, **bem curto** e **com todos os códigos incluídos**.
Perfeito para estudo rápido ou colocar no GitHub.

---

# 🐍 **Seção 7 — Exceções em Python (Resumo MD + Códigos)**

## 📌 **7.1 — O que são erros?**

Existem dois tipos principais:

### **1. SyntaxError (erro de sintaxe)**

Ocorre antes da execução.

```python
print("Olá Mundo!)
```

Erro:

```
SyntaxError: EOL while scanning string literal
```

### **2. Exceções (runtime errors)**

O código é válido, mas falha na execução.

```python
print(1/0)
```

Erro:

```
ZeroDivisionError: division by zero
```

---

## 📌 **7.2 — Quando os dados não são o que deveriam ser**

Entrada inválida causa erros:

```python
value = int(input("Digite um número natural: "))
print(1 / value)
```

Se o usuário digitar texto → `ValueError`.

---

## 📌 **7.3 — try / except (tratando exceções)**

A filosofia Python: **"É melhor pedir perdão do que permissão."**

Exemplo:

```python
try:
    value = int(input("Digite um número natural: "))
    print(1 / value)
except:
    print("Não sei o que fazer...")
```

---

## 📌 **7.4 — Lidando com exceções específicas**

Adicionar múltiplos `except`:

```python
try:
    value = int(input("Digite um número: "))
    print(1 / value)
except ValueError:
    print("Isso não é um número inteiro!")
except ZeroDivisionError:
    print("Divisão por zero não é permitida!")
```

---

## 📌 **7.5 — Except padrão**

Captura qualquer exceção não tratada.

```python
try:
    x = int(input("Número: "))
    print(10 / x)
except ZeroDivisionError:
    print("Divisão por zero!")
except:
    print("Algum outro erro ocorreu.")
```

⚠️ O `except:` **sempre deve ser o último**.

---

## 📌 **7.6 — Exceções mais comuns**

| Exceção             | Quando ocorre                 |
| ------------------- | ----------------------------- |
| `ZeroDivisionError` | divisor zero (`/`, `//`, `%`) |
| `ValueError`        | valor inválido para conversão |
| `TypeError`         | tipo de dado incorreto        |
| `AttributeError`    | método/atributo inexistente   |
| `SyntaxError`       | erro de sintaxe               |

Exemplos:

```python
short_list = [1]
short_list[0.5]   # TypeError
```

```python
short_list = [1]
short_list.depend(3)  # AttributeError
```

---

## 📌 **7.7 — Por que precisamos testar?**

Testar garante que **todos os caminhos** do código funcionem.

Exemplo com três caminhos:

```python
x = float(input("Número: "))

if x > 0:
    print("Positivo")
elif x < 0:
    print("Negativo")
else:
    print("Zero")
```

Para testar: usar **positivo**, **negativo**, **zero**.

---

## 📌 **7.8 — Python só vê erros em código executado**

Erro oculto (função `prin()`):

```python
x = float(input("Número: "))

if x > 0:
    print("Positivo")
elif x < 0:
    prin("Negativo")   # ERRO AQUI
else:
    print("Zero")
```

Se digitar **0**, o erro não aparece, porque o bloco `elif` não é executado.

---

## 📌 **7.9 — Depuração (debugging)**

Métodos:

### ✔️ Depuração interativa (IDE / Debugger)

Permite:

* executar passo a passo
* inspecionar variáveis
* pausar em condições

### ✔️ Depuração por impressão (print debugging)

```python
print("Entrou na função X")
print("Valor de a:", a)
```

---

## 📌 **7.10 — Dicas para encontrar bugs**

* Explique o código para outra pessoa (ou para um **patinho de borracha** 🐤)
* Isole o problema
* Releia seu código em voz alta
* Revise as mudanças recentes
* Faça uma pausa

---

## 📌 **7.11 — Teste de Unidade (Unit Testing)**

O Python possui o módulo:

```
unittest
```

Testes devem acompanhar o código desde o início.

---

# ✔️ **7.12 — Exemplo completo usando try/except**

```python
while True:
    try:
        number = int(input("Insira um número inteiro: "))
        print(number / 2)
        break
    except:
        print("Aviso: valor inválido. Tente novamente...")
```

---

# 🎯 **Resumo Final**

* Erros de sintaxe → detectados antes da execução
* Exceções → acontecem durante a execução
* Use `try/except` para tratar erros
* Você pode capturar exceções específicas
* Sempre testar **todos os caminhos possíveis** do código
* Depuração faz parte da vida do programador
* Testes de unidade elevam a qualidade do código

---

Claro! Aqui está **um README.md completo, organizado, profissional e pronto para colocar no GitHub**, contendo tudo o que você enviou — regras, código, requisitos e exemplo de execução — tudo formatado em Markdown corretamente.

---

# 🧩 Projeto Final — Jogo da Velha (Tic-Tac-Toe)

Bem-vindo ao projeto **Jogo da Velha** desenvolvido em Python!
Este jogo permite que você jogue contra o computador em uma partida clássica de *Tic-Tac-Toe*, seguindo regras simples e com implementação totalmente manual, sem uso de inteligência artificial avançada.

---

## 🎮 Sobre o Projeto

Este programa simula um jogo da velha entre:

* **Computador** → joga com `'X'`
* **Usuário** → joga com `'O'`

O foco do projeto é a prática de:

* Manipulação de listas
* Funções
* Controle de fluxo
* Lógica de validação
* Entrada e saída de dados
* Geração de números aleatórios

---

## 📌 Regras do Jogo

* O primeiro movimento **sempre é do computador**, e sempre no centro do tabuleiro.
* O tabuleiro é numerado de **1 a 9**, linha por linha:

  ```
  1 | 2 | 3
  4 | 5 | 6
  7 | 8 | 9
  ```
* O usuário joga digitando o número da casa desejada.
* A jogada deve ser:

  * Um número inteiro entre **1 e 9**.
  * Uma posição **não ocupada**.
* O jogo termina com:

  * Vitória do usuário
  * Vitória do computador
  * Empate

---

## 🛠️ Tecnologias Utilizadas

* **Python 3**
* Módulo `random` (função `randrange()`)

---

## 🧠 Funções Implementadas

O projeto utiliza cinco funções principais:

| Função                            | Descrição                                  |
| --------------------------------- | ------------------------------------------ |
| `display_board(board)`            | Exibe o tabuleiro formatado                |
| `enter_move(board)`               | Recebe e valida a jogada do usuário        |
| `make_list_of_free_fields(board)` | Retorna lista de casas livres              |
| `victory_for(board, sign)`        | Verifica condições de vitória              |
| `draw_move(board)`                | Faz uma jogada aleatória para o computador |

---

## 🧾 Código Completo

```python
from random import randrange


def display_board(board):
    print("+-------" * 3,"+", sep="")
    for row in range(3):
        print("|       " * 3,"|", sep="")
        for col in range(3):
            print("|   " + str(board[row][col]) + "   ", end="")
        print("|")
        print("|       " * 3,"|",sep="")
        print("+-------" * 3,"+",sep="")


def enter_move(board):
    ok = False
    while not ok:
        move = input("Digite seu movimento: ") 
        ok = len(move) == 1 and move >= '1' and move <= '9'
        if not ok:
            print("Má jogada – repita sua entrada!")
            continue
        move = int(move) - 1
        row = move // 3
        col = move % 3
        sign = board[row][col]
        ok = sign not in ['O','X']
        if not ok:
            print("Campo já ocupado – repita sua entrada!")
            continue
    board[row][col] = 'O'


def make_list_of_free_fields(board):
    free = []
    for row in range(3):
        for col in range(3):
            if board[row][col] not in ['O','X']:
                free.append((row,col))
    return free


def victory_for(board,sgn):
    if sgn == "X":
        who = 'me'
    elif sgn == "O":
        who = 'you'
    else:
        who = None

    cross1 = cross2 = True
    for rc in range(3):
        if board[rc][0] == sgn and board[rc][1] == sgn and board[rc][2] == sgn:
            return who
        if board[0][rc] == sgn and board[1][rc] == sgn and board[2][rc] == sgn:
            return who
        if board[rc][rc] != sgn:
            cross1 = False
        if board[2 - rc][2 - rc] != sgn:
            cross2 = False
    if cross1 or cross2:
        return who
    return None


def draw_move(board):
    free = make_list_of_free_fields(board)
    cnt = len(free)
    if cnt > 0:
        this = randrange(cnt)
        row, col = free[this]
        board[row][col] = 'X'


board = [[3 * j + i + 1 for i in range(3)] for j in range(3)]
board[1][1] = 'X'
free = make_list_of_free_fields(board)
human_turn = True

while len(free):
    display_board(board)
    if human_turn:
        enter_move(board)
        victor = victory_for(board,'O')
    else:
        draw_move(board)
        victor = victory_for(board,'X')
    if victor != None:
        break
    human_turn = not human_turn
    free = make_list_of_free_fields(board)

display_board(board)
if victor == 'you':
    print("You won!")
elif victor == 'me':
    print("I won")
else:
    print("Tie!")
```

---

## 📋 Requisitos do Projeto

* O tabuleiro deve ser uma lista 3×3:

  ```python
  board[row][column]
  ```
* Cada posição contém:

  * `'X'`, `'O'` ou um número indicando espaço livre.
* A interface deve seguir exatamente o formato dado no exemplo.
* Todas as funções solicitadas devem ser implementadas.
* O computador deve usar jogadas **aleatórias**, sem IA.

---

## 📺 Exemplo de Execução

Aqui está uma parte da sessão de jogo conforme o programa:

```
+-------+-------+-------+
|       |       |       |
|   1   |   2   |   3   |
|       |       |       |
+-------+-------+-------+
|       |       |       |
|   4   |   X   |   6   |
|       |       |       |
+-------+-------+-------+
|       |       |       |
|   7   |   8   |   9   |
|       |       |       |
+-------+-------+-------+
Digite seu movimento: 1
...
Você ganhou!
```

---

## 🚀 Como Executar

1. Instale Python 3.
2. Salve o arquivo como `jogo_da_velha.py`.
3. Execute no terminal:

```bash
python jogo_da_velha.py
```

---

## 📚 Créditos

Projeto desenvolvido para fins educacionais, com foco em lógica de programação, estruturas de dados e prática de Python.

---






