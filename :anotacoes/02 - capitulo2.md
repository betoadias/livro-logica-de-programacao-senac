# Capítulo 2 - Constantes e variáveis

## Objetivos
- Entender os conceitos de constantes e variáveis;
- Declarar variáveis;
- Comentar altoritmos;
- Atribuir valores às variáveis;
- Construir expressões aritméticas, literais, relacionais e lógicas;
- Ler, mostrar e imprimir valores armazenados em variáveis.

## Constantes
Como o próprio nome indica, uma constante é aquilo que não muda. Dentro do algoritmo, constantes são os valores que permanecem os mesmos do início ao fim. 
Por exemplo, o número 1. Ele sempre vai corresponder a uma unidade de qualquer item, desde o começo até o fim do algoritmo.
Constantes são valores inseridos em qualquer parte da memória do computador.

### Tipos de constantes
As constantes podem ser numéricas, literais ou lógicas.

- **Constantes numéricas:** são números, positivos ou negativos.

   Exemplos: 3, 89, -123, 0,87, 2.345.683, etc.

- **Consantes literais:** também conhecidas como alfanuméricas, são conjuntos de caracteres (letras, dígitos, símbolos especiais). 
Esses conjuntos devem ser colocados entre aspas para não serem confundidos com outros dados.

   Exemplos: "tudo", "Xpto", "JOÃO", "03/09/1983", etc.

- **Constantes lógicas:** são valores que representam respostas para expressões lógicas e são compostas somente pelos valores **verdadeiro** e **falso**
  (que devem ser sublinhados para não serem confundidos com as constantes literais).

   Exemplos: verdadeiro, falso.

## Variáveis
Todo computador possui uma memória. Essa memória é similar a uma grande mesa contendo várias caixas. Quando alguém quer guardar um documento, 
vai até a mesa, lê as informações referentes aos conteúdos das caixas, abre uma delas e coloca o documento dentro.

Imagine que você queira guardar o papel como nome de uma pessoa (Maria) dentro de uma das nove caixas que estão sobre uma mesa.
A mesa e as caixas estão representadas na figura a seguir. Observe que, com exceção da caixa 9, nenhuma delas indica algum documento guardado.

<img width="344" height="259" alt="Captura de tela de 2026-11-29 11-52-33" src="https://github.com/user-attachments/assets/fab38b4a-7fbe-4f19-97dd-f50eca5e433c" />

Assim, você pode colocar o nome Maria em qualquer uma das caixas, exceto na caixa 9. Na figura, ele foi colocado na caixa 1, identificada coma palavra PESSOA. 
Isso evita que o nome Maria seja confundido com outro nome, sobreposto (apagado) por outro dado e também serve para que seja localizado mais rapidamente.

<img width="346" height="262" alt="Captura de tela de 2026-11-29 12-19-25" src="https://github.com/user-attachments/assets/78598848-180f-4249-a4bf-4ac507313cd0" />

No computador é a mesma coisa, ou seja, a memória é composta de partes que podem guardar informações, referenciadas por endereços. 
Cada parte da memória do computador possui o seu endereço, que são códigos de grande complexidade.

No exemplo acima, o dado Maria ocupa a parte da memória que está no endereço (caixa) 1. Para facilitar o acesso ao endereço de memória, foi referenciado a ele 
o nome PESSOA. Isso permite localizar imediatamente a caixa, sem precisar saber em que posição ela se encontra.

A esse nome associado ao endereço da memória, denomina-se **variável**. Portanto, quando quiser armazenar algum dado, basta criar uma variável para guardá-lo.

O nome de uma variável, chamado identificador, deve sempre indicar o que está sendo armazenado. No exemplo, o identificador PESSOA, mesmo antes de se acessar a variável 
e ver o conteúdo, indica que o dado se refere a uma pessoa. O mesmo acontece em relação ao nome da variável que identifica o endereço 9. O nome IDADE identifica 
automaticamente o dado armazenado.

### Regras para a criação de um nome (identificador) para a variável. Essas regras diferenciam a variável da constante:

   1. O nome da variável pode ser formado por um ou mais caracteres e deve estar sempre em letras maiúsculas;
   2. O primeiro caractere deve ser, obrigatoriamente, uma letra e os demais caracteres podem ser letras ou números;
   3. Não é permitido o uso de símbolos, sinais gráficos e de pontuação, exceto o sinal underline.

   **Exemplos de identificadores permitidos:**

      - A
      - T2
      - IDADE
      - NOME
      - END2
      - NOME_DO_ALUNO

   **Exemplos de identificadores não permitidos:**

      - 6G
      - 45
      - F&T$
      - END(2)
      - A*F
      - NOME-DO-ALUNO
      
O algoritmo é formado por variáveis. Cada variável pode conter apenas um valor. Quando mais de um valor é inserido, o valor antigo é substituído pelo valor recente.
Voltando ao exemplo das caixas, é como se, em cada uma, coubesse apenas um papel.

### Tipos de variáveis
As variáveis se diferenciam pelo conteúdo. Como esse conteúdo é uma constante, a variável pode ser numérica, literal ou lógica.

Porém, como diferenciar uma variável numérica de uma literal? Para solucionar esse problema, você deve declarar as variáveis.

### Declarando variáveis
No início do algoritmo, sempre indique as variáveis que serão utilizadas. Assim, o computador reserva um espaço na memória para cada uma.

No exemplo do nome Maria, a variável declarada, em pseudocódigo, é:

   ```
      início
         PESSOA:literal
      fim
   ```
Foi escolhido o tipo literal porque o conteúdo da variável é composto por letras.

Portanto, para declarar a variável, a estrutura do comando é a seguinte: **< identificador > : < tipo de variável >**.

As representações do algoritmo por meio do fluxograma e diagrama de Chapin não possuem declaração de variáveis.

Veja como fica a declaração da variável correspondente à caixa 9 do exemplo.

   ```
      início
         IDADE:numérico
      fim
   ```

### Comentando algoritmos
Um algoritmo deve ser construído de maneira que seja entendido e executado facilmente. Para que isso ocorra, são necessárias informações
auxiliares denominadas comentários.

Os comentários existem no pseudocódigo e no fluxograma, mas não são utilizadas no diagrama de Chapin.

1. Comentários no pseudocódigo: devem ser colocados entre chaves {}.

```
   início
      PESSOA: literal   {Variável para armazenar o nome}
      IDADE: numérico   {Variável para armazenar a idade}
   fim
```

2. Comentários no fluxograma: devem ser precedidos por uma reta pontilhada seguido de um colchete ..........[

<img width="578" height="337" alt="Captura de tela de 2026-12-01 16-17-09" src="https://github.com/user-attachments/assets/6eccdd09-f094-4d9b-aab0-cffaec390a15" />

### Comando de  atribuição
Atribui um valor à variável. A sintaxe desse comando é uma seta entre o identificador e o valor a ser armazenado. O comando atribuição é utilizad
nas três representações:

1. Pseudocódigo: 
   
   [identificador] <- [valor a ser armazenado]

2. Fluxograma:

   [identificador] <- [valor a ser armazenado]

3. Diagrama de Chapin

   [identificador] <- [valor a ser armazenado]

Veja um exemplo do comando atribuição em pseudocódigo:

```
   início
      PESSOA: literal
      IDADE: numérico
      PESSOA <- "Maria"
      IDADE <- 26
   fim
```
Quando o computador executar os comandos PESSOA:literal e IDADE:numérico, serão criados dois locais na memória,
um para armazenar dados literais e outro para dados numéricos.

| Identificador | Tipo de dado |
| --- | --- | 
| PESSOA | Literal |
| IDADE | Numérico |

Em seguida, serão armazenados os valores Maria na variável PESSOA e 26 na variável IDADE. Lembre-se que, 
no algoritmo, Maria está entre aspas por se tratar de uma constante literal.

| Identificador | Tipo de dado | Dado armazenado |
| --- | --- | --- |
| PESSOA | Literal | Maria
| IDADE | Numérico | 26

A variável e o seu respectivo valor devem ser sempre do mesmo tipo, portanto, nunca utilize o comando atribuição 
para colocar um valor em uma variável que não seja compatível com o tipo da variável. Por exemplo, NOME <- 26.

### Expressões
Suponha que durante a construção de um algoritmo fosse necessário somar dois números. Para isso, existem as expressões, 
utilizadas para obter ou modificar os valores de algumas variáveis. A seguir, você vai conhecer os tipos de expressões, 
seus operadores e suas descrições.

   - **Expressões aritméticas**: São expressões que utilizam operadores aritméticos e funções aritméticas envolvendo
     constantes e variáveis numéricas:

      #### Operadores aritméticos
        
      | Operador | Operação | Descrição |
      | --- | --- | --- |
      | + | Adição | Faz a soma de dois números
      | - | Subtração | Faz a subtração de um número de outro
      | * | Multiplicação | Faz a multiplicação de um número por outro
      | / | Divisão | Faz a divisão de um número por outro
      | ^ | Potenciação | Faz a elevação de um número a uma potência

      Exemplos de expressões aritméticas com as variáveis numéricas A, B e C.

      <img width="847" height="309" alt="Captura de tela de 2026-12-03 20-47-49" src="https://github.com/user-attachments/assets/2c5f7eac-f809-46c6-9f27-5fe7b31fa5f2" />

      #### Funções aritméticas
        
      | Função | Sintaxe | Descrição |
      | --- | --- | --- |
      | Divisão inteira | x \ y | Faz a divisão inteira do número x pelo número y, ou seja, retorna somente a parte inteira da divisão.
      | Resto da divisão inteira | x % y | Retorna o resto da divisão inteira do número x pelo número y.
      | Raiz quadrada | x ^ 0,5 ou x ^ (1/2) | Retorna o valor da raiz quadrada do número x.
     
     Exemplos de funções aritméticas com as variáveis numéricas A, B e C.

     <img width="849" height="175" alt="Captura de tela de 2026-12-03 20-59-44" src="https://github.com/user-attachments/assets/c42e06e8-b2c6-45dd-9c9f-bc78d97f5a03" />

      Primeiramente, você deve inserir valores nas variáveis que serão utilizadas nas expressões. Isso é necessário para evitar erro,
      pois, caso a variável utilizada na expressão não tenha valor, o computador não saberá qual valor deverá ser levado em conta no cálculo.

      Assim como na matemática, existem regras de prioridade nas expressões aritméticas empregadas nos algoritmos.

      #### Prioridades entre operações aritméticas

     | Prioridade | Operações |
     | --- | --- |
     | 1 | Potenciação, radiciação |
     | 2 | Multiplicação, divisão |
     | 3 | Adição, subtração |

     #### Uso de parênteses
     São utilizados para estabelecer uma sequência de cálculo diferente das prioridades.
     Por exemplo, na operação 2 + 10 / 2 = 7, empregou-se a prioridade,
     mas na operação (2 + 10) / 2 = 6, os parênteses alteraram a prioridade.

     Em algoritmos, os colchetes e chaves não são empregados no lugar de parênteses, pois têm outras funções.

     As operações aritméticas só podem ser aplicadas em constantes e variáveis numéricas e o valor retornado
     será sempre numérico.
     


     

     

      
 
     
      
      
      




