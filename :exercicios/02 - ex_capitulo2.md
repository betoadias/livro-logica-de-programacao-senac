# Atividade 1 - Identificando as constantes

## Objetivo: Fixar o conceito de constantes.

## Tarefa: Identificar os tipos de constantes.

### Problema
Identifique de que tipo são as constantes a seguir:

1. 435867
2. "ROBERTO"
3. "8725"
4. 0,213
5. falso
6. "verdadeiro"

### Solução

1. 435867 = numérica
2. "ROBERTO" = literal
3. "8725" = literal
4. 0,213 = numérica
5. falso = lógica
6. "verdadeiro" = literal
---

# Atividade 2 - Aprendendo a declarar variáveis

## Objetivo: Aprender a declarar variáveis.

## Tarefa: Declarar as variáveis para um algoritmo.

### Problema
Iniciando a proposta deste livro, que é construir um sistema de informação, declare as variáveis para o algoritmo
de cadastramento de alunos, cujos dados são: nome, sexo, endereço, cidade, estado, CEP, telefone, data de nascimento, 
RG, nome do pai, nome da mãe e grau de escolaridade. Utilize pseudocódigo para representar as declarações.

### Solução

1. Primeiro, separe do problema os dados que serão armazenados nas variáveis:

   ```
      nome, sexo, endereço, cidade, estado, CEP, telefone, data de nascimento,
      RG, nome do pai, nome da mãe, grau de escolaridade.
   ```

2. Classifique os dados segundo os tipos das variáveis (numéricos, literais ou lógicos) que irão armazená-lo:

   **- Variáveis literais:** nome, sexo, endereço, cidade, estado, nome do pai, nome da mãe;
   
   **- Variáveis numéricas:** telefone, CEP, RG, data de nascimento, grau de escolaridade;
   
   **- Variáveis lógicas:** nenhum.

O dado referente à data de nascimento foi colocado em uma variável numérica porque deverão ser digitados apenas os números,
sem as barras de separação. Se as barras fosse utilizadas, esse dado seria classificado como literal. O mesmo vale para 
o telefone, em que não serão digitados o hífen e os parênteses que separam os números.

3. Crie identificadores (nomes) para os dados que serão armazenados nas variáveis:

   **- Variáveis literais:**
      - nome do aluno = NOME
      - sexo = SEXO
      - endereço = ENDERECO
      - cidade = CIDADE
      - estado (unidade federativa) = UF
      - nome do pai = PAI
      - nome da mãe = MAE

   **- Variáveis numéricas:**
      - telefone = FONE
      - CEP = CEP
      - registro geral = RG
      - data de nascimento = DATANASC
      - grau de escolaridade = GRAUESC

4. Para finalizar, monte, no formato de pseudocódigo, as declarações das variáveis:

   ```
      início
         NOME, SEXO, ENDERECO, CIDADE, UF, PAI, MAE: literal
         FONE, CEP, RG, DATANASC, GRAUESC: numérico
      fim
   ```
---

# Atividade 3 - Armazenando valores em variáveis comentadas

## Objetivos: 
   - Aprender a comentar as variáveis;
   - Utilizar o comando atribuição.

## Tarefa: Armazenar valores nas variáveis, comentando suas funções.

### Problema
Retomando a atividade 2 desde capítulo, que inicia o algoritmo de cadastramento dos alunos, atribua os dados 
de um aluno nas variáveis já declaradas. Os valores a serem atribuídos são: 

   André Martins, masculino, Rua Santo Antônio, 29 - Centro, São Paulo, SP, 102456827, 234-4565, 07/12/81, 345443-34,
   João Martins, Maria Martins, 2º Grau.

Represente as declarações em pseudocódigo e fluxograma.

### Solução

#### Pseudocódigo

1. Aproveite as variáveis declaradas na atividade 2;

   ```
      início
         NOME, SEXO, ENDERECO, CIDADE, UF, PAI, MAE: literal
         FONE, CEP, RG, DATANASC, GRAUESC: numérico
      fim
   ```

2. Insira um comentário para a finalidade de cada variável;

   ```
      início
         NOME,                     {Variável para armazenar o nome do aluno}
         SEXO,                     {Variável para armazenar o sexo do aluno}
         ENDERECO,                 {Variável para armazenar o endereço do aluno}
         CIDADE,                   {Variável para armazenar o nome da cidade onde o aluno reside}
         UF,                       {Variável para armazenar a sigla do estado onde o aluno reside}
         PAI,                      {Variável para armazenar o nome do pai do aluno}
         MAE: literal              {Variável para armazenar o nome da mãe do aluno}
         FONE,                     {Variável para armazenar o telefone do aluno, considerando apenas os números}
         CEP,                      {Variável para armazenar o CEP da residência do aluno, considerando apenas os números}
         RG,                       {Variável para armazenar o Registro Geral do aluno, considerando apenas os números}
         DATANASC,                 {Variável para armazenar a data de nascimento do aluno, considerando apenas os números}
         GRAUESC: numérico         {Variável para armazenar o grau de escolaridade do aluno. Serão aceitos somente 0 (analfabeto, 1 (1º grau), 2 (2º grau) e 3 (3º grau)}
      fim
   ```
3. Finalize o algoritmo atribuindo para cada campo o valor indicado no enunciado;

   ```
      início
         NOME,                     {Variável para armazenar o nome do aluno}
         SEXO,                     {Variável para armazenar o sexo do aluno}
         ENDERECO,                 {Variável para armazenar o endereço do aluno}
         CIDADE,                   {Variável para armazenar o nome da cidade onde o aluno reside}
         UF,                       {Variável para armazenar a sigla do estado onde o aluno reside}
         PAI,                      {Variável para armazenar o nome do pai do aluno}
         MAE: literal              {Variável para armazenar o nome da mãe do aluno}
         FONE,                     {Variável para armazenar o telefone do aluno, considerando apenas os números}
         CEP,                      {Variável para armazenar o CEP da residência do aluno, considerando apenas os números}
         RG,                       {Variável para armazenar o Registro Geral do aluno, considerando apenas os números}
         DATANASC,                 {Variável para armazenar a data de nascimento do aluno, considerando apenas os números}
         GRAUESC: numérico         {Variável para armazenar o grau de escolaridade do aluno. Serão aceitos somente 0 (analfabeto, 1 (1º grau), 2 (2º grau) e 3 (3º grau)}
         NOME <- "André Martins"
         SEXO <- "Masculino"
         ENDERECO <- "Rua Santo Antônio, 29 - Centro"
         CIDADE <- "São Paulo"
         UF <- "SP"
         PAI <- "João Martins"
         MAE <- "Maria Martins"
         FONE <- 2344565
         CEP <- 102456827
         RG <- 345344334
         DATANASC <- 071281
         GRAUESC <- 2         
      fim
   ```
#### Fluxograma
O fluxograma não permite declaração de variáveis, portanto, bata atribuir os valores do enunciado às variáveis.

<img width="437" height="786" alt="Captura de tela de 2026-12-02 09-39-22" src="https://github.com/user-attachments/assets/80ac9de1-d367-4d96-a83b-2aa2f1a3ccc9" />


   
