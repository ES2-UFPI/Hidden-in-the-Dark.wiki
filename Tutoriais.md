# Servidor
## NodeJS
## Express
## Exemplo de Código(NodeJS + Express)
Com o NodeJS e Express devidamente instalados veremos a seguir um exemplo de uso.

Dentro do arquivo principal(index.js) do projeto Node, utilizamos a função require() para colocar dentro de constantes a função de inicialização do Express e as requisições e respostas feitas ao back-end da aplicação e logo em seguida inicializamos o express dentro de uma constante app.
```
const { response, request } = require('express');
const express = require('express');

const app = express();
```
Configuramos o Express pra utilizar JSON(Javascript Object Notation) e iniciamos uma constante projects com um vetor vazio para guardar os dados das requisições feitas ao back-end.
```
app.use(express.json());

const projects = [];
```
Agora utilizamos a constante app com o express para criar as rotas da nossa aplicação:
*Escolhemos o método HTTP
```
app.get('/projects', (request, response) => {
    const {title} = request.query;

    const results = title
        ? projects.filter(project => project.title.includes(title))
        :projects;

    return response.json(results);
});

app.post('/projects', (request, response) => {

    const {title, owner} = request.body

    const project = {id: uuid(), title, owner}

    projects.push(project);


    return response.json(project);
})

app.put('/projects/:id', (request, response) => {
    const { id } = request.params;
    const {title, owner} = request.body;

    const projectIndex = projects.findIndex(project => project.id == id);

    if(projectIndex < 0){
        return response.status(400).json({
            error: ' Project not found. '
        })
    }

    const project = {
        id,
        title,
        owner
    };

    projects[projectIndex] = project;

    return response.json(project);

})

app.delete('/projects/:id', (request, response) => {

    const {id} = request.params;

    const projectIndex = projects.findIndex(project => project.id == id);

    if(projectIndex < 0){
        return response.status(400).json({
            error: ' Project not found. '
        })
    }

    projects.splice(projectIndex, 1);

    return response.status(204).send()
})

app.listen(3333, ()=>{
    console.log(' backend started!')
});
```

## MySQL
A seguir será mostrada algumas formas de se instalar o MySQL no computador.

Se preferir assistir o vídeo da instalação clique aqui [Instalando o MySQL](https://youtu.be/tixIzzghU1Q)

### SGBD do MySQL
Primeiramente vamos baixar o instalador global do Mysql o [MySQL Installer](https://dev.mysql.com/downloads/installer/) (iremos baixar o arquivo de menor tamanho que é só o instalador e ele se encarregará de baixar o resto na hora da instalação, ou você pode baixar o instalador que já traz todas as dependência que possui maior tamanho)

Na página seguinte é pedido para realizar login no site para fazer o download, mas existe um link para baixar sem fazer login _"No thanks, just start my download."_

Após baixar o instalador do MySQL, execute-o, ele ira pedir acesso de administrador, é só aceitar.

A primeira tela do instalador do MySQL pede para aceitarmos os termos de licença, se concordar aceite (marcando o checkbox _I accept the license terms_) e clique em Next.

Na seguinte tela, o instalador oferece 5 tipos de instalação:
* Developer Default: inclui o servidor Mysql, ferramentas como Shell, Router e Workbench, conectores, etc.
* Server only
* Client only: não instala o servidor MySQL
* Full: Tudo
* Custom: você escolhe o que instalar

No nosso caso iremos escolher o "Developer Default", se preferir outro escolha e clique em Next.

Na sequência o instalador deve verificar se falta alguma dependência para algum dos componentes selecionados para instalação, se houver a falta de alguma dependência, basta clicar em Execute que o instalador do Mysql baixa o instalador desta dependência e a instala, lembrando que se tiver mais de uma dependência para ser instalada no seu computador o instalador do MySQL não vai continuar enquanto não atender os requisitos.

Quando as dependências estiverem devidamente instaladas, clique em Next.

Depois o instalador apresenta o que será baixado para instalação no seu computador, se estiver tudo certo clique em Execute, então o instalador vai baixar tudo que precisa e um processo de download dos componentes será iniciado, ao termino, clique em Executar e tudo será instalado. Após todos os componentes estarem instalados, clique em Next

Agora o instalador mostra algumas opções de configuração de rede e outras configurações, se estiver instalando um servidor para desenvolvimento, simplesmente aceite (nosso caso) clicando em Next

Na sequência, chega o momento de configurar a forma de acesso do usuário, você pode escolher entre dois metodos, sendo o primeiro com senha encriptada o mais recomendado e o que iremos utilizar.

A tela seguinte pede para definirmos uma senha para o usuário root, ou seja, o usuário administrador, depois de criar sua senha, clique em Next para continuar.

Na tela seguinte, podemos configurar se queremos que o servidor do MySQL seja gerenciado como um processo do Windows, se deve ser iniciado quando o sistema iniciar e sob qual usuário o processo do servidor do MySQL deve ser executado, a forma padrão que ja está configurada é que permite tudo o que foi dito e é a que iremos utilizar.

Por fim, aparecerão algumas telas de aplicação de instalações e confirmações, basta apenas ir dando Next até a ultima tela onde você poderá copiar o log da instalação para a memória do seu computador e/ou iniciar algumas ferramentas de utilização do MySQL como o MySQL Workbench e o MysQL Shell, bastando apenas clicar em finish.

### XAMPP
O XAMPP é um aplicativo gratuito, utilizado para instalar a distribuição Apache, contendo MySQL, PHP e Perl.

Para realizar o donwload é necessário ir no [site oficial](https://www.apachefriends.org/pt_br/download.html), selecionar o seu SO e realizar o donwload.

A instalação do programa segue o padrão Windows de "apenas clicar em Next".

Depois disso é só executar o aplicativo e na tela que se abrirá, dar _Start_ no serviço do Apache e depois no do MySQL e depois clicar na opção _Admin_ no serviço do MySQL, onde será aberto no seu navegador uma interface gráfica para a utilização do banco como se fosse um tipo de Workbench do SGBD MySQL.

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
