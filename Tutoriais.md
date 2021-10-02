# Servidor
## NodeJS
## Express
## MySQL

# Phaser
O Phaser é um framework para o desenvolvimento de jogos para o Canvas, que é uma tag HTML usada para desenhar elementos gráficos, através da linguagem JavaScript. É um framework de fácil uso, capaz de funcionar tanto em navegadores de desktop quanto em navegadores mobile, exigindo apenas o suporte ao Canvas. No seu [site](https://phaser.io/) é possível encontrar vários tutoriais, exemplos de código, documentação e [downloads](https://phaser.io/download/stable) do framework.

## Instalação
[Tutorial em Vídeo (Instalação e Desenvolvimento do Jogo Parte 1/2)](https://youtu.be/LnlltuZn6v0)

[Arquivos referentes a primeira parte do projeto](https://drive.google.com/drive/folders/1VyolxtGGuU4WGIdItgfqmLcs7cXH2CYT?usp=sharing)

Podemos utilizar o Phaser na nossa página HTML através da importação do arquivo baixado no site oficial ou através do cdn, que será o método utilizado no exemplo um jogo na próxima parte do tutorial. Para o funcionamento da página, é preciso ter um servidor web para hospedar o projeto. Podemos utilizar o próprio servidor do tutorial ou outros servidores, como o Apache.

`<script src="//cdn.jsdelivr.net/npm/phaser@3.55.2/dist/phaser.min.js"></script>`
## Desenvolvimento do Jogo
### Parte 1

Com o Phaser inserido no projeto (seja por cdn ou importando o arquivo manualmente), podemos iniciar o projeto do jogo.
Antes de qualquer coisa, precisamos realizar uma configuração inicial. Para isso, vamos iniciar o objeto _config_:

```
var config = {
    type: Phaser.AUTO,
    width: 800,
    height: 600,
    physics: {
        default: 'arcade',
        arcade: {
            gravity: { y: 300 },
            debug: false
        }
    },
    scene: {
        preload: preload,
        create: create,
        update: update
    }
};
```

A propriedade type pode ser Phaser.CANVAS, Phaser.WEBGL ou Phaser.AUTO. Este é o contexto de renderização que você pode usar para o seu jogo. O valor recomendado é Phaser.AUTO, o qual tenta automaticamente usar o WebGL, mas se o navegador ou o dispositivo não suportar, ele voltará ao Canvas. O WebGL possui desempenho melhor, comparado ao Canvas comum. width e height correspondem, respectivamente, à largura e altura do Canvas dentro da página.
O _physics_ serve para declarar o uso de um plugin fornecido pelo Phaser, e será usado futuramente. Já a scene declara cada função exigida para o Phaser funcionar. Essas funções serão explicadas em breve.

Em seguida, vamos iniciar, de fato, o nosso Canvas, utilizando o Phaser e passando como parâmetro a configuração inicial:

```var game = new Phaser.Game(config);```

A função preload é executada para fazer o carregamento de dados que serão utilizados dentro do jogo, como assets e sprites. Além disso, ela também recebe uma string que será usada como referência para o asset carregado:

```
function preload ()
{
    this.load.image('sky', 'assets/sky.png');
    this.load.image('ground', 'assets/platform.png');
    this.load.image('star', 'assets/star.png');
    this.load.image('bomb', 'assets/bomb.png');
    this.load.spritesheet('dude', 
        'assets/dude.png',
        { frameWidth: 32, frameHeight: 48 }
    );
}
```

Por fim, temos a função create, responsável por criar os objetos dentro do jogo.

```
var platforms;

function create ()
{
    this.add.image(400, 300, 'sky');

    platforms = this.physics.add.staticGroup();

    platforms.create(400, 568, 'ground').setScale(2).refreshBody();

    platforms.create(600, 400, 'ground');
    platforms.create(50, 250, 'ground');
    platforms.create(750, 220, 'ground');
}
```

Inicialmente, criamos o "céu" a partir do asset _sky_ anteriormente carregado. Passamos também a coordenada na qual a imagem será inserida. É importante saber que a imagem será posicionada na coordenada a partir de seu centro, ou seja, o centro da imagem retangular _sky_ ficará na coordenada (400, 300).
Objetos podem ser inseridos fora do Canvas, porém não serão visíveis, sendo necessário programar a câmera.


Depois disso, utilizamos o plugin de física para criar o grupo estático _platforms_. Grupos estáticos não sofrem efeitos de física como a gravidade ou ricochete. O outro tipo de objeto físico são os dinâmicos, esses sofrem efeito da gravidade e outras interações. Em seguida, criamos quatro plataformas em diferentes localizações, utilizando o asset _ground_. Além disso, a primeira plataforma sofre uma alteração de escala, multiplicando suas propriedades de largura e altura por 2 por meio do _setScale(2)_. Por ser um corpo estático, precisamos utilizar a função _refreshBody()_ para atualizar seu estado depois de uma alteração.

### Parte 2
