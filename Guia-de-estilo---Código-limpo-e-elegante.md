## O que é um código limpo:

* Eficiente
* Simples
* Direto ao ponto
* Sem duplicação
* Fácil manutenção
* Fácil leitura e entendimento
* Elegante

E não menos importante te causa essa sensação:

![](https://github.com/rsdevigo/apostila-fundamentos-prog-2/blob/master/so_good.jpg)

### Leitura recomendada para lhe tornar um artista: [Código Limpo: Habilidades Práticas do Agile Software](http://www.submarino.com.br/produto/6983188/livro-codigo-limpo-habilidades-praticas-do-agile-software)

## Guia de estilo de código JavaScript:

O que está escrito aqui veio deste link aqui: [Princípios para Escrever JavaScript de forma Consistente e Idiomática](https://github.com/rwaldron/idiomatic.js/tree/master/translations/pt_BR), ou seja, um documento vivo e que é mantido por um monte de gente que tem como objetivo tornar os códigos JavaScript idiomática.

Mas vamos lá:

### Indentação:

* Nunca misture espaço em branco e tabulação.
* Escolha um dos dois e configure seu editor de texto para sempre utilizar esse padrão.
* Tamanho da indentação é pessoal:
 * Minha opinião: 1 é pouco, 2 é bom, 3 é ímpar e 4 é muito.
* **E não se esqueça indente sempre**

### Sintaxe bonita:

* Declaração e atribuição:

```javascript
//Declaração
var n1,
  n2,
  n3;

//Atribuição
var foo = 1,
  bar = 3,
  quux;
```

* Parênteses, chaves e quebra de linhas:

```javascript
// Use espaço em branco para facilitar a leitura

if ( condicao ) {
  // instruções
}

while ( condicao ) {
  // instruções
}

for ( var i = 0; i < 100; i++ ) {
  // instruções
}

// Melhor ainda:

var i,
  length = 100;

for ( i = 0; i < length; i++ ) {
  // instruções
}

// Ou...

var i = 0,
  length = 100;

for ( ; i < length; i++ ) {
  // instruções
}

```

