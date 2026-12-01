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


   
