## Motivação

Suponha que alguém queira escrever um programa que imprima os dez primeiros números inteiros positivos, apesar de ser um problema simples e nada útil, serve como exemplo para a motivação do uso da estrutura de repetição. No código abaixo segue como seria esse programa com o que vimos até então:

```javascript
<script>
// Imprima os dez primeiros números inteiros positivos
console.log("1");
console.log("2");
console.log("3");
console.log("4");
console.log("5");
console.log("6");
console.log("7");
console.log("8");
console.log("9");
console.log("10");
</script>
```

O programa é simples e está correto, pois realiza o que se propõe. Mas agora imagine escrever um programa que imprima os 1000 primeiros números inteiros positivos, a quantidade de linhas utilizadas seria imensa, e escrever um código assim seria chato.

Mas algo que é fundamental da computação, é a capacidade de executar um conjunto de instruções repetidas vezes, essa capacidade ajuda o programador a escrever códigos com processos repetitivos que poderiam necessitar 100, 1000 ou mais linhas de códigos em poucas linhas.

A linguagem JavaScript possui pelo menos três instruções que representam estruturas de repetições, a seguir veremos a instrução **Enquanto** (_while_)

## Enquanto (while)

O formato geral da estrutura de repetição **enquanto** é como o fluxograma a seguir:

### Fluxograma

![While Fluxograma](https://github.com/rsdevigo/apostila-fundamentos-prog-2/blob/master/while.png)

Em português estruturado ficaria:

```
enquanto <condição de repetição> faca
 <bloco de instruções>
fim enquanto
```

A seguir um pedaço de código em JavaScript que implementa o uso da estrutura de repetição **enquanto**:

```javascript
<script>
while(condição) {
 instrução1;
 instrução2;
 instrução3;
 ...
 instruçãon
}
</script>
```
Onde ``while`` é a palavra reservada da linguagem JavaScript, ``condição`` é uma expressão lógica que é envolvida por parênteses que é avaliada e possui um valor de ``verdadeiro`` e ``falso`` e a ``instrução1`` até a ``instruçãon`` é o bloco de código delimitado por ``{`` e ``}``. Tal como as estruturas de condição se o bloco de código vinculado à estrutura de repetição possui apenas uma instrução o uso de ``{}`` é opcional.

### Funcionamento do While
Quando um programa encontra a palavra reservada ``while`` no código, a expressão ``condição`` é avaliada. Se o resultado for verdadeiro, o programa desvia o fluxo de execução para o bloco de código interno à estrutura de repetição. 
Então as instruções deste bloco são executadas uma a uma até a última delas. Quando finaliza a execução desse bloco o fluxo de execução é desviado para a palavra reservada ``while`` e é realizado uma nova avaliação da expressão ``condição`` se o resultado for verdadeiro o bloco de código interno é executado novamente e isso se repete enquanto a avaliação da expressão ``condição`` possuir o valor ``verdadeiro``. Caso a avaliação da expressão ``condição`` possuir o valor falso o fluxo de execução do programa é desviado para a primeira instrução após o bloco de código delimitado pelas chaves da estrutura de repetição.

### Exemplo de uso
```javascript
<script>
// Imprima os 100 primeiros números inteiros positivos
var i = 1
while (i <= 100) {
 console.log(i);
 i = i + 1
}
</script>
```

### Exercícios

1. Faça um algoritmo que recebe como entrada de dados um inteiro positivo n, e exiba o resultado da soma dos n primeiros inteiros positivos.
1. Faça um algoritmo que recebe como entrada de dados um número n, e exiba os n primeiros naturais ímpares.
1. Faça um algoritmo que recebe como entrada de dados um número n inteiro positivo, e exiba o resultado de n!.
1. Faça um algoritmo que recebe como entrada de dados um número n, imprimir as n primeiras potências de 2.
1. Faça um algoritmo que recebe como entrada de dados um número x inteiro e número n natural, e exiba o resultado de  x<sup>n</sup>
1. Faça um algoritmo que recebe como entrada de dados um número inteiro positivo n e uma seqüência de n inteiros,e exiba o resultado da soma desses n números.
1. Faça um algoritmo que recebe como entrada de dados um inteiro positivo n e uma seqüência de n números inteiros, determinar a soma dos números inteiros positivos da seqüência e exibi-la.
1. Faça um algoritmo que recebe como entrada de dados um inteiro positivo n e uma seqüência de n inteiros, somar os números pares e os números ímpares e exibi-los.
1. Durante os 31 dias do mês de março foram tomadas as temperaturas médias diárias de
Campo Grande, MS. Determinar o número de dias desse mês com temperaturas abaixo
de zero.
1. Faça um algoritmo que recebe como entrada de dados um inteiro positivo n e uma seqüência de n inteiros, determinar quantos números da seqüência são positivos e quantos são não-positivos. Um número é não-positivo se é
negativo ou se é igual a 0 (zero).
1. Faça um algoritmo que recebe como entrada de dados um inteiro positivo n e uma seqüência de n inteiros, determinar quantos números da seqüência são pares e quantos são ímpares.
1. Uma loja de discos anota diariamente durante o mês de abril a quantidade de discos vendidos.
Determinar em que dia desse mês ocorreu a maior venda e qual foi a quantidade de discos vendida nesse dia.
1. Faça um algoritmo que recebe como entrada de dados o número n de estudantes de uma turma de Fundamentos de Lógica e Programação de Computadores 2 e suas notas de primeira prova, determinar a maior e a menor nota obtidas por essa turma, onde a nota mínima é 0 e a nota máxima é 100.

### Gabarito
[Respostas](https://github.com/rsdevigo/apostila-fundamentos-prog-2/tree/master/gabarito/estrutura_repeticao)

## Para (for)

O formato geral da estrutura de repetição **para** é como o fluxograma a seguir:

### Fluxograma

![Para Fluxograma](https://github.com/rsdevigo/apostila-fundamentos-prog-2/blob/master/for.png)

Em português estruturado ficaria:

```
para <váriavel de controle> de <valor inicial> até <valor final> passo <incremento> faca
 <bloco de instruções>
fim para
```

A seguir um pedaço de código em JavaScript que implementa o uso da estrutura de repetição **para**:

```javascript
<script>
for(inicialização; condição; passo) {
 instrução1;
 instrução2;
 instrução3;
 ...
 instruçãon
}
</script>
```
Onde ``for`` é a palavra reservada da linguagem JavaScript, ``inicialização`` é uma instrução que é executada para inicializar o iterador ou a sentinela do laço, ``condição`` é uma expressão lógica que é avaliada e possui um valor de ``verdadeiro`` e ``falso``, e ``passo`` é a instrução que fica responsável por atualizar o iterador ou sentinela e a ``instrução1`` até a ``instruçãon`` é o bloco de código delimitado por ``{`` e ``}``. Tal como as estruturas de condição se o bloco de código vinculado à estrutura de repetição possui apenas uma instrução o uso de ``{}`` é opcional.

### Funcionamento do For
Quando um programa encontra a palavra reservada ``for`` no código, instrução ``inicialização`` é executado e então a expressão ``condição`` é avaliada. Se o resultado for verdadeiro, o programa desvia o fluxo de execução para o bloco de código interno à estrutura de repetição. 
Então as instruções deste bloco são executadas uma a uma até a última delas. Quando finaliza a execução desse bloco a instrução ``passo`` é executada e o fluxo de execução é desviado para a palavra reservada ``for`` e é realizado uma nova avaliação da expressão ``condição`` se o resultado for verdadeiro o bloco de código interno é executado novamente e isso se repete enquanto a avaliação da expressão ``condição`` possuir o valor ``verdadeiro``. Caso a avaliação da expressão ``condição`` possuir o valor falso o fluxo de execução do programa é desviado para a primeira instrução após o bloco de código delimitado pelas chaves da estrutura de repetição.

### Exemplo de uso
```javascript
<script>
// Imprima os 100 primeiros números inteiros positivos
for (var i = 1; i <= 100; i = i + 1) {
 console.log(i);
}
</script>
```

### Exercícios

1. Dado um número inteiro não-negativo n, escreva um programa que determine quantos
dígitos o número n possui.
1. Dado um número inteiro positivo n que não contém um dígito 0, imprimi-lo na ordem
inversa de seus dígitos.
1.  Dizemos que um número natural n com pelo menos 2 algarismos é palíndromo se
    * o primeiro algarismo de n é igual ao seu último algarismo;
    * o segundo algarismo de n é igual ao se penúltimo algarismo;
    * e assim sucessivamente.
    * Dado um número natural n, n > 10, verificar se n é palíndromo.
