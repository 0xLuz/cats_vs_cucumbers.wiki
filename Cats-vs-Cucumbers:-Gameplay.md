## Classificação do jogo 

- **Dimensionalidade:** 2D
- **Ponto de Vista:** Terceira pessoa.
- **Número de jogadores:** Single player
- **Gênero:** Shooter/Puzze
- **Controles**: Computer keyboard and mouse 
- **Público alvo:** Infanto-juvenil.
- **Outras características:** Single screen, landscape, pc game

## Descrição do cenário :rocket: 

![Scenary](http://i.imgur.com/D7HLZ3x.jpg?1)

O jogo possui apenas uma tela em suas diferentes fases. O personagem (o gato) se posiciona de forma oposta ao seu obstáculos (pepinos) como em um space shooter onde os obstáculos se movem graduamente em sua direção. 

## Descrição de comportamentos :grimacing: 

### Player (Gato) :cat2: [4 Slots]
O jogador poderá mover o gato no sentido vertical para desviá-lo dos obstáculos. O gato flutua sob a ação de um jet-pack, que consome combustível durante o seu uso na movimentação (Apenas durante a movimentação). O combustível pode ser readiquirido caso o jogador deseje contínuar movimentando o gato, através da destruição de obstáculos específicos (Asteróides).
O jogador pode disparar tiros de bolas de pelo pela boca do gato para poder destruir os obstáculos ou adquirir recursos/recompensas. Isso é feito com um método `click and drag`, clicando no gato e puchando o mouse para a direção contrária em que as bolas devem ser disparadas. O gato inicia o jogo com 3 vidas, mas possuí 7 slots que poderão ser preenchidos ao longo do jogo. Vidas são adquiridas de acordo com a destruição de um tipo específico de asteróide.

###  Bolas de pelos :tennis: [1 Slot]
As bolas de pelos ricocheteam nos obstáculos ao serem disparadas. Os obstáculos são destruídos com um número variável de colisões. O número de bolas de pelos atiradas pelo gato podem variar de acordo com a fase e com as recompensas que o jogador adiquirir.

### Pepinos :eggplant: [2 Slots]
Os pepinos aparecem de forma aleatória na tela e se movimentam de forma gradual em direção ao gato (Como em tetris). Cada pepino possúi um número em seu sprite. O número representa a quantidades de colisões que o pepinos suportam antes de sua destruição. Eles de apresentam em variadas posições, o que muda a direção das bolas de pelos quando ricocheteam. Ao serem destrídos os pepinos geram pontos para o jogador.

### Asteróides :full_moon: [4 Slots]
Asteróides são mais lentos que pepinos, porém mais difíceis de serem destruídos. O asteróides geram dois tipos de recompensa: Aumento no número de bolas de pelo, combustível e vida. 

## Objetivos :checkered_flag: 
O objetivo do jogo é alcancar a maior pontuação. O jogador deve desviar o gato dos obstáculos e destruí-los:

- 1 Pepino = 10 pontos,
- 1 Asteróide = 50 pontos + Recompensa/Recurso

O jogador deve também gerenciar o seu combustível e a suas vidas.

### Casos de sucesso :white_check_mark: 
- O jogador chega na fase final do jogo e a termina.
- Adiquirindo combustível, o jogador poderá mover o gato verticalmente com o jet-pack

### Casos de falha ou limitações :x: 
- Caso o gato seja atingido por um obstáculo, uma vida é debitada do gato. 
- Caso 10 obstáculos passem pelo gato sem serem destruídos, 100 pontos são debitados do jogador.
- Caso o combustível do jogador acabe, o gato não poderá se mover para desviar dos obstáculos.
- Caso o número de vidas do jogador zere. O jogo acaba.

## Recompensas :trophy: 

Destruíndo asteróides:
- Vida :heart: 
- Combustível :fuelpump: 
- Aumento no Número de bolas :tennis: :heavy_plus_sign: 

Destruíndo pepinos:
- Pontos :+1: 

## Evolução de Fases :runner: 

De acordo com o avanço do jogador o número de pepinos diminuem (o que os torna difíceis de serem acertados) e também sua resistência. Aumentando a necessidade de gerência e controle do jogador para terminar o jogo.

