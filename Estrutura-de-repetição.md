# Estrutura enquanto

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

O formato geral da estrutura de repetição ``while`` é como fluxograma a seguir:

### Fluxograma

![While Fluxograma](https://github.com/rsdevigo/apostila-fundamentos-prog-2/blob/master/while.png)

