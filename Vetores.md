## Motivação

Considere o seguinte problema:

Dadas cinco notas de uma prova dos(as) estudantes de uma disciplina, calcular a média das notas da prova e a quantidade de estudantes que obtiveram nota maior que a média e a quantidade de estudantes que obtiveram nota menor que a média.

Uma tentativa natural de resolver esse problema seria ter um laço que iria acumular as notas e então realizar o cálculo da média destas cinco notas. Essa solução resolve o problema da primeira pergunta: Qual é média das 5 notas ? Mas e como computar a quantidade de estudantes que obtiveram nota menor/maior que a média ?

```javascript
<script>

var notas = 0;
for (var i = 0; i < 5; i++) {
  var nota = +prompt("Digite a nota do aluno");
  notas += nota;
}

alert(notas/5);
</script>
```

Observe que nessa solução há um problema pois após ter lido as 5 notas, e calculado a média, é impossível recuperar as notas digitadas, uma vez que, é lido a nota e essa nota é somada às outras, e a nota digitada não estará mais disponível na memória.

Apesar disso podemos utilizar 5 variáveis e ler nota por nota sem o laço, e então por meio de um conjunto de testes realizar a contagem do número de notas maiores que a média e número de notas menores que a média.

```javascript
<script>

var nota1, nota2, nota3, nota4, nota5, media, menores = 0, maiores = 0;

nota1 = +prompt("Digite a primeira nota");
nota2 = +prompt("Digite a segunda nota");
nota3 = +prompt("Digite a terceira nota");
nota4 = +prompt("Digite a quarta nota");
nota5 = +prompt("Digite a quinta nota");

media = (nota1+nota2+nota3+nota4+nota5)/5;

if (nota1 >= media) {
  maiores++;
} else {
  menores++;
}
if (nota2 >= media) {
  maiores++;
} else {
  menores++;
}
if (nota3 >= media) {
  maiores++;
} else {
  menores++;
}
if (nota4 >= media) {
  maiores++;
} else {
  menores++;
}
if (nota5 >= media) {
  maiores++;
} else {
  menores++;
}

alert(media);
alert(maiores);
alert(menores);
</script>
```

A solução dada no algoritmo acima está correta, uma vez que, dado 5 notas, calculamos a média e verificamos quais as notas são maiores ou iguas à média e quais são menores. Entretanto e se a sala tiver 100 alunos ? Teríamos um problema grande pois você como desenvolvedor teria que digitar 100 prompt, 100 variáveis entre outras dificuldades. Dito isso temos que ter uma forma de armazenar uma grande quantidade de dados, para essa estrutura de dados damos o nome de ``Vetor``.

## Definição

Um vetor, é uma estrutura de armazenamento de dados, que parece com uma coleção de valores que podem ser acessados individualmente, a partir de uma mesma variável.

![Um Vetor](https://github.com/rsdevigo/apostila-fundamentos-prog-2/blob/master/vetores.png)

A cada posição de um vetor é associado um índice:

![Posições de um Vetor](https://github.com/rsdevigo/apostila-fundamentos-prog-2/blob/master/vetores2.png)

* O índice do primeiro elemento é 0 e tem valor 7
* O índice do segundo elemento é 1 e tem valor 8
* O índice do terceiro elemento é 2 e tem valor 5
* O índice do quarto elemento é 3 e tem valor 8
* O índice do quarto elemento é 4 e tem valor 10

### Declaração de um vetor
```javascript
<script>
var notas = []; //Vetor inicializado com 0 elementos
var notas = new Array(); //Vetor inicializado com 0 elementos
var notas = [0, 4, 1, 3]; //Vetor inicializado com 4 elementos
</script>
```
## Operações de um vetor

### Acessando um elemento

Para acessar um elemento de um vetor, diferente de uma variável que só necessita do nome da mesma, com o vetor é necessário além do nome o índice do elemento que queira acessar. Abaixo um código que declara um vetor de 4 elementos, e o segundo elemento é impresso e então soma-se 3 ao terceiro elemento:

```javascript
var notas = [3, 2, 15, 7];

alert(notas[1]);

var x = notas[2] + 3;
```

### Adicionando elementos a um vetor

```javascript
var notas = [3, 2, 15, 7];

notas[4] = 24; // Elemento 24 é inserido após o número 7

notas.push(20); // Elemento 20 é inserido após o número 24

notas.unshift(30); // Elemento 30 é inserido no começo do vetor

alert(notas); // 30, 3, 2, 15, 7, 24, 20

```

### Removendo um elemento de um vetor

```javascript
var notas = [3, 2, 15, 7];

notas.pop(); // Remove o último elemento, nesse caso o 7

alert(notas); // 3, 2, 15

notas.shift(); // Remove o primeiro elemento, nesse caso o 3

alert(notas); // 2, 15

var notas = [3, 2, 15, 7];

notas.splice(2, 1); // Remove 1 elemento a partir do elemento com indice 2, nesse caso é o 15

alert(notas); // 3, 2, 7

```

### Copiar um vetor

```javascript
var notas = [3, 2, 15, 7];

var copiaNotas = notas.slice(); // Copia os valores para o vetor copiaNotas

alert(copiaNotas); // 3, 2, 15, 7
```

### Descobrindo o numero de elementos de um vetor
```javascript
var notas = [3, 2, 15, 7];

var tamanho = notas.length;

alert(tamanho);
```

### Andar sobre um vetor
```javascript
var notas = [3, 2, 15, 7];

for (var i = 0; i < notas.length; i++) {
  // Realiza a operação sobre o elemento notas[i]
  // Por exemplo imprimir o elemento
  alert(notas[i]);
}
```

### Ordenando os valores de um vetor
```javascript
var notas = [3, 2, 15, 7];
notas.sort();
alert(notas); // 2, 3, 7, 15
```

## Observações

Até agora vimos operações com vetores de 1 dimensão, mas os vetores podem ser de 1, 2, 3 até ``N`` dimensões. O que se altera para o seu acesso e operações é que para referenciar um elemento do vetor é necessário utilizar mais de um índice. Como o código a seguir, onde é criado um vetor de 2 dimensões para guardar um mapa de campo minado:

```javascript
// Mapa de um campo minado de 5 x 5
// Se o elemento na posição campo[y][x] for igual a B, então naquela posição existe uma bomba,
// caso contrario é uma posição segura.
var campo = [];

linha1 = [0, 0, 0, 'B', 0];
campo.push(linha1);
linha2 = [0, 0, 0, 0, 0];
campo.push(linha2);
linha3 = ['B', 0, 0, 0, 0];
campo.push(linha3);
linha4 = [0, 0, 'B', 0, 0];
campo.push(linha4);
linha5 = [0, 0, 0, 0, 'B'];
campo.push(linha5);

alert(campo);
// 0 0 0 B 0
// 0 0 0 0 0
// B 0 0 0 0
// 0 0 B 0 0
// 0 0 0 0 B
var x = 3,
    y = 0;

if (campo[y][x] == 'B') {
  alert('BOOM');
}
```

Em JavaScript quando dizemos que um vetor tem ``n`` linhas e ``m`` colunas, isso quer dizer que esse vetor é um vetor de ``n`` linhas constituído de vetores de ``m`` colunas.

### Andar sobre um vetor de 2 dimensões

```javascript
var campo = [];

linha1 = [0, 0, 0, 'B', 0];
campo.push(linha1);
linha2 = [0, 0, 0, 0, 0];
campo.push(linha2);
linha3 = ['B', 0, 0, 0, 0];
campo.push(linha3);
linha4 = [0, 0, 'B', 0, 0];
campo.push(linha4);
linha5 = [0, 0, 0, 0, 'B'];
campo.push(linha5);

for (var i = 0; i < campo.length; i++) {
  for (var j = 0; j < campo[i].length; j++) { // Aqui pegamos a linha i e pegamos o tamanho do vetor da linha i
    alert(campo[i][j]);
  }
}
```

## Exemplo

Voltando ao nosso exemplo inicial, a leitura de 5 notas e então calcula-se a média das notas e informa o número de notas maiores ou iguais à média e as número de notas menores que à média.

```javascript
var notas = [],
    media = 0,
    maiores = 0,
    menores = 0;

for (var i = 0; i < 5; i++) {
  nota = +prompt("Digite a nota do aluno");
  notas.push(nota);
}


for (var i = 0; i < 5; i++) {
  media = media + (nota[i]/5); // Calcula-se a media das notas
}

for (var i = 0; i < 5; i++) {
  if (notas[i] >= media) {
    maiores++;
  } else {
    menores++;
  }
}

alert("Media: "+media);
alert("Maiores ou iguais a média: "+maiores);
alert("Menores ou iguais a média: "+menores);
```

## Exercícios

1. Dada uma seqüência de n números inteiros, com 1 <= n <= 100, imprimi-la em ordem inversa à de leitura.
1. Uma prova consta de 30 questões, cada uma com cinco alternativas identificadas pelas letras A, B, C, D e E. Dado o cartão gabarito da prova e o cartão de respostas de n estudantes, com 1 <= n <= 100, computar o número de acertos de cada um dos estudantes.
1. Tentando descobrir se um dado era viciado, um dono de cassino o lançou n vezes. Dados os n resultados dos lançamentos, determinar o número de ocorrências de cada face.
1. Um jogador viciado de cassino deseja fazer um levantamento estatístico simples sobre uma roleta. Para isso, ele fez n lançamentos nesta roleta. Sabendo que uma roleta contém 37 números (de 0 a 36), calcular a freqüência de cada número desta roleta nos n lançamentos realizados.
1. Dizemos que uma seqüência de n elementos, com n par, é balanceada se as seguintes somas são todas iguais:
  * a soma do maior elemento com o menor elemento;
  * a soma do segundo maior elemento com o segundo menor elemento;
  * a soma do terceiro maior elemento com o terceiro menor elemento;
  * e assim por diante ...

  Exemplo:
  2 12 3 6 16 15 é uma seqüência balanceada, pois 16 + 2 = 15 + 3 = 12 + 6.

  Dados n (n par e 0 <= n <= 100) e uma seqüência de n números inteiros, verificar se essa seqüência é balanceada.
