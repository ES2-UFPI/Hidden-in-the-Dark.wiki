# Servidor
## NodeJS
## Express
## MySQL
## Integrando NodeJS ao MySQL
Nesse tutorial será mostrado como utilizar o Node.js para persistir dados no MySQL.

Vale lembrar que existem diversas maneiras de usar MySQL com Node, logo, deve-se entender que será apresentada UMA das diversas opções de como conectar e utilizar MySQL com Node.js.

Se preferir, pode assistir ao vídeo abaixo ao invés de ler o tutorial.

[Usar o Node.js para executar queues MySQL](https://youtu.be/7n691r9OPyM)

### Criando o Projeto

Para facilitar o tutorial, crie uma pasta de qualquer nome e dentro dela crie dois arquivos: db.js e index.js, ambos vazios.

Agora utilize o terminal e dentro dessa pasta e execute “npm init” para criar o package.json e inicializar o projeto node, depois disso, ainda no terminal, mande instalar a dependência mysql2, utilizando a seguinte linha no terminal:
```
npm install mysql2
```
### Criando a conexão

Agora vamos abrir o arquivo db.js e criar a conexão com o banco de dados, usando o pacote que acabou de ser instalado.
```
async function connect(){
    if(global.connection && global.connection.state !== 'disconnected')
        return global.connection;

    const mysql = require("mysql2/promise");
    const connection = await mysql.createConnection("mysql://root:senha@localhost:3306/banco");
    console.log("Conectou no MySQL!");
    global.connection = connection;
    return connection;
}
```
Ignorando o primeiro if que falaremos depois, vamos para a constante mysql criada no código, nós começamos a conexão carregando o pacote, mais especificamente o "_mysql2/promise_", Com esta constante mysql, chamamos a função _createConnection_ que espera a nossa string de conexão com o banco.

Nesse ponto você deve substituir pelos dados da sua instalação de MySQL, no formato:  "mysql://usuario:senha@servidor:porta/bancoUtilizado"

Veja que foi usada a palavra _await_ antes do _createConnection_, isso porque o essa função é assíncrona, o que nos obriga a usar async/await para garantir que a instrução a seguir só aconteça depois da conexão já estabelecida.

No fim da função de conexão, nós armazenamos ela em uma variável global e nesse ponto agora vamos voltar ao _if_ inicial do código. Como ficar criando várias de conexões com o MySQL é um processo lento e consome muitos recursos do servidor, vamos criar apenas uma vez e colocá-la em uma variável global, para assim, quando a conexão for chamada outra vez, ela vai entrar naquele _if_ inicial que verifica se já não existe uma conexão global conectada, se sim, apenas retornar ela.

Agora que temos a conexão estabelecida, vamos fazer parte de um CRUD para testar o código (mais precisamente um INSERT e um SELECT)

### SELECT

No mesmo módulo db.js, criamos outra função para realizar um _select_ no BD.
```
async function selectClientes(){
    const conn = await connect();
    const [rows] = await conn.query('SELECT * FROM clientes;');
    return rows;
}
```
Nesta função, nós realizamos a conexão e depois usamos a função query com este objeto _connection_ recém criado, o retorno da query é um array de arrays cheio de informações, onde utilizaremos somente o array nomeado rows que traz as linhas resultantes da consulta.

Note o uso do _await_ que possui o mesmo intuito do uso passado no outro código

### INSERT
Agora é hora de inserir dados no Banco e pra isso vamos novamente ao db.js para mais uma nova função.
```
async function insertClientes(customer){
    const conn = await connect();
    const sql = 'INSERT INTO clientes(nome,idade,uf) VALUES (?,?,?);';
    const values = [customer.nome, customer.idade, customer.uf];
    return await conn.query(sql, values);
}
module.exports = {selectCustomers, insertClientes}
```
No mais, a construção desta função segue a mesma lógica do SELECT anterior, onde utilizamos uma string para realizar uma ação no banco passando os valores recebidos, valendo lembrar de exportar as duas ultimas funções criadas para usarmos no index.js

Agora finalmente no arquivo index.js temos o seguinte código:
```
(async () => {
    const db = require("./db");
    console.log('Começou!');
    
    console.log('INSERT INTO CLIENTES');
    const result = await db.insertCustomer({nome: "Zé", idade: 18, uf: "SP"});
    console.log(result);

    console.log('SELECT * FROM CLIENTES');
    const clientes = await db.selectCustomers();
    console.log(clientes);
})();
```
Nele fazemos uma rotina de execução para testar o banco utilizando os métodos que desenvolvemos.
Primeiro pegamos o arquivo do banco criado, estabelecemos a conexão, depois inserimos no banco passando um objeto (criado na seção de MySQL anterior) e logo após recuperamos do banco a informação inserida.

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
