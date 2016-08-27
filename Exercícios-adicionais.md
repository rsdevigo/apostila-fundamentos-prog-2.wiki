## Hot Dogs

Em 2012 um novo recorde mundial foi quebrado na famosa Competição de hot dog do Skooby-doo: O campeão Joey, comeu 68 hot dogs em 10 minutos, um crescimento de 6 hot dogs do antigo recorde.
O Carlos do Skooby-doo é o responsável pela competição. Ele faz hot dogs ótimos, mas quando vem matemática ele é um pouco ruim. Ele gostaria de saber alguns dados sobre a competição. Em particular, ele gostaria de saber o número médio de hot dogs que os participantes comeram durante a competição.
Você pode ajudá-lo ? Dado o total de cachorros quentes e o número de participantes, você deve responder o número médio de cachorro quentes comidos por cada participante.

### Entrada
Primeira linha da entrada consiste o número de caso de teste ``t``.
Para as ``t`` linhas seguintes são os casos de testes que são descritos usando uma linha cada. A linha contém dois inteiros ``H`` e ``P`` representando respectivamente o número total de hot dogs consumidos e o número total de participantes na competição.

### Saída
Para cada caso de teste a saída consiste num número real representando a média de cachorro quentes por participantes.

### Resposta
```javascript
var t;

t = +prompt('Digite o número de campeonatos');

for (var i = 1; i <= t; i = i + 1) {
 var H = +prompt('Digite o número de hot dogs consumido no campeonato '+i);
 var P = +prompt('Digite o número de participantes no campeonato '+i);
 alert(H/P);
}
```

## Cubo sujo

Chandan deu a seu filho um cubo com o lado medindo N. O cubo de ``N x N x N`` é feito de cubos medindo ``1 X 1 X 1``.

O filho de Chandan é extremamente conhecido tal como o pai. Então ele derrubou o cubo dentro de um tanque cheio de coca. O cubo ficou totalmente imerso no tanque (cobrindo todas as faces). Após o seu filho ter retirado o cubo do tanque, ele percebeu que o cubo ficou todo sujo por causa da coca. Chandan não gosta de coisas sujas, então o seu filho decidiu retirar todos os cubos menores sujos. Um cubo menor sujo com coca em qualquer uma das suas 6 faces é considerado sujo e deve ser removido do cubo grande. Depois que o seu filho terminou de retirar esses cubos menores sujos, ele decidiu calcular o volume total dos cubos que foram retirados. O filho de Chandan é meio ruim em matemática e não consegue fazer isso sozinho, você ajudaria ele ?

### Entrada do seu programa:

Um inteiro ``N`` que representa o tamanho do lado do cubo de volume ``N x N x N``.

### Saída

O seu programa deve imprimir o volume total dos cubos sujos retirados.

### Restrições
(O usuário nunca entrará com N fora do intervalo abaixo).
1 ≤ N ≤ 109

### Notas
Não há espaço ou buraco entre dois cubos menores, ou seja, um cubo com lado 3 possui um cubo menor no meio.

### Exemplo
```Javascript
//Entrada: N = 1
//Saída: 1
```

```Javascript
//Entrada: N = 3
//Saída: 26
```

## RSA

Shamir é um garoto muito esperto, sabe-se que ele gosta de cifrar suas mensagens, normalmente utilizando a [Cifra de Cesar](https://pt.wikipedia.org/wiki/Cifra_de_C%C3%A9sar), mas ultimamente suas mensagens para seu crush foram descobertos pelo seu maior concorrente. Decidido em criar uma forma melhor de cifrar suas mensagens ele inventou um algoritmo que segundo ele é totalmente seguro. Shamir é bom em matemática, mas para o algoritmo funcionar ele deve ter em mãos dois números primos grandes, mas como ele sabe e você sabe testar se um número é primo ou não é um tarefa difícil de se realizar manualmente, então Shamir pediu ajuda para você, criar um programa que o usuário entre com um número e o programa deve responder se esse número é primo ou não.

### Entrada
A entrada consiste em um número N.

### Saída
A saída consiste em dizer se o número é primo ou não.

### Exemplo
```Javascript
//Entrada: N = 1
//Saída: Não é primo
```

```Javascript
//Entrada: N = 3
//Saída: É primo
```

## Cangurus Loucos

Pequeno Jhool é um treinador canguru de renome mundial . Ele agora vive na Austrália , e está treinando cangurus para o seu projeto de pesquisa sobre futebol móvel. ( Não sabemos a conexão , também.) Enfim, para que o projeto seja concluído, ele observa cangurus há muito tempo - porque ele quer descobrir a contagem de saltos para vários cangurus que ele treina.

Agora, ele faz com que um canguru fique no ponto de partida, e ensina ele saltar até o ponto final - dada a distância dos saltos de um canguru em particular, descobrir o número de saltos que ele levaria entre o ponto de partida para o ponto final. Tanto o ponto de partida e o ponto final são inclusivas.

Nota: Ele só vai saltar nas posições que são múltiplos da distância dos saltos.

### Entrada
A entrada consiste em 3 números, ``A``, ``B`` e ``M``.
* ``A`` : O ponto de partida.
* ``B`` : O ponto de chegada.
* ``M`` : A distância de cada salto.
### Saída
A saída consiste no número de saltos que o canguru deu entre o ponto ``A`` e ``B``.

### Exemplo
```Javascript
//Entrada: A = 1 B = 10 e M = 2
//Saída: 5
//Por que entre 1 e 10 possuímos 5 múltiplos de 2
```

```Javascript
//Entrada: A = 5 B = 10 e M = 3
//Saída: 2
//Por que entre 5 e 10 possuímos 2 múltiplos de 3
```

```Javascript
//Entrada: A = 7 B = 9 e M = 5
//Saída: 0
//Por que entre 7 e 9 possuímos 0 múltiplos de 5
```