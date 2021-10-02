Phaser

O Phaser é um framework para o desenvolvimento de jogos para o Canvas, que é uma tag HTML usada para desenhar elementos gráficos, através da linguagem JavaScript. É um framework de fácil uso, capaz de funcionar tanto em navegadores de desktop quanto em navegadores mobile, exigindo apenas o suporte ao Canvas.

Com o http-server instalado e funcionando, vamos instalar o Phaser. Para isso, é possível fazer o download do Phaser para inserir o framework no nosso projeto, porém, nesse tutorial, vamos incluí-lo através do cdn, que inclui um arquivo externo ao projeto.

Com o Phaser inserido no projeto (seja por cdn ou importando o arquivo manualmente), podemos iniciar o projeto do jogo.

Antes de qualquer coisa, precisamos realizar uma configuração inicial. Para isso, vamos iniciar o objeto _config_:

var config = {
    type: Phaser.AUTO,
    width: 800,
    height: 600,
    scene: {
        preload: preload,
        create: create,
        update: update
    }
};

A propriedade type pode ser Phaser.CANVAS, Phaser.WEBGL ou Phaser.AUTO. Este é o contexto de renderização que você pode usar para o seu jogo. O valor recomendado é Phaser.AUTO, o qual tenta automaticamente usar o WebGL, mas se o navegador ou o dispositivo não suportar, ele voltará ao Canvas. O WebGL possui desempenho melhor, comparado ao Canvas comum. width e height correspondem, respectivamente, à largura e altura da janela dentro da página.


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

A função preload é executada para fazer o carregamento de dados que serão utilizados dentro do jogo, como assets e sprites. Além disso, ela também recebe uma string que será usada como referência para o asset.


function create ()
{
    this.add.image(400, 300, 'sky');
    this.add.image(400, 300, 'star');
}

A função create será usada para exibir os recursos na tela, de acordo com a ordem em que são adicionados. Além disso, também são informados os dois valores X e Y, correspondentes à localização do *centro* do objeto.


