# Documentos
<p>
<a href="https://docs.google.com/document/d/1GeLNCjv3s6-QBB-IXeQYMk-_zbsUMB5WxwgE48l10Wg/edit?usp=sharing">Especificação de Requisitos de Software</a><br>
<a href="https://docs.google.com/spreadsheets/d/1vpcHA2ZH3hi0fEChM3JDNVs5Ow1XCvogpUAstIedJtI/edit?usp=sharing">Product BackLog</a>
</p>

# Arquitetura do Software
Nesta página estão contidas informações sobre a arquitetura do jogo Hidden-in-the-Dark.

## Visão geral
   O projeto utiliza a arquitetura multicamadas. O cliente será responsável pela exibição do conteúdo na tela, enquanto informa ao servidor as suas ações e recebe do mesmo as informações de outros clientes. Do lado do servidor, temos a camada de comunicação que é responsável por distribuir as informações entre cada cliente, assim como repassar as ações relevantes para a lógica do sistema. A camada lógica fica encarregada de processar os dados essenciais para o funcionamento do sistema. Por fim, a camada de persistência oferece uma interface de comunicação com o banco de dados.
<p align="center";> 
<img width="400px" src="https://i.postimg.cc/13NRNxzC/Whats-App-Image-2021-09-27-at-19-35-04.jpg">
</p>

## Detalhamento dos módulos

### Camada do Cliente (Jogo)
<p align="center";> 
<img width="400px" src="https://i.postimg.cc/PfcMQZ46/Whats-App-Image-2021-09-27-at-19-34-55.jpg">
</p>
A camada do cliente, ou o jogo, possui o elemento de comunicação que troca informações com o servidor, que são repassadas para o processamento do jogo, que cuida da lógica e interação do usuário. O processamento do jogo também tem o papel de gerenciamento dos elementos visuais.

### Camada de Comunicação
<p align="center";> 
<img width="400px" src="https://i.postimg.cc/zvLF1XJS/Whats-App-Image-2021-09-27-at-19-35-10.jpg">
</p>
A camada de comunicação tem o papel de se comunicar com os usuários do sistema. Dados de ações tomadas pelos clientes são filtrados. Ações simples como se movimentar são imediatamente enviadas para o sistema de distribuição, que fornece as informações aos demais jogadores. Os demais dados, que exigem processamento, são submetidos para a camada de negócio. O resultado é recebido e também é enviado para distribuição.

### Camada de Negócio
<p align="center";> 
<img width="400px" src="https://i.postimg.cc/DZpPDbKw/Whats-App-Image-2021-09-27-at-19-35-18.jpg">
</p>
A camada de negócios é dividida em 2 componentes principais. O processamento de partidas é responsável pelo tratamento de dados referentes às partidas, mantendo o controle de informações como o estado e andamento de uma partida, posição e ações de jogadores, etc. O processamento do sistema gerencia as informações gerais do sistema, contas de usuário, compras e lobbys.

### Camada de Persistência
A camada de persistência oferece uma camada mais abstrata para realizar consultas SQL no banco de dados.

## Diagrama de implantação
<p align="center";> 
<img width="400px" src="https://i.postimg.cc/kGkFM3Gr/Whats-App-Image-2021-09-27-at-19-33-29.jpg">
</p>
O jogo por parte do cliente se comunicará com o servidor através de requisições TCP gerenciadas pela biblioteca Socket.IO. O servidor da aplicação funcionará em conjunto ao servidor do banco de dados para tornar o serviço mais ágil. O servidor da aplicação é dividido em duas partes, uma voltada para o processamento das partidas, com tempo de execução crítico, e outra parte, voltada para as demais funcionalidades do sistema. O banco de dados será enxuto, com informações de conta e histórico de partidas.

## Definição Tecnológica
O projeto irá utilizar as seguintes tecnologias para implementação:

* Para o desenvolvimento do jogo será utilizado o [Phaser](https://phaser.io) que é uma framework de jogos 2D usada para fazer jogos HTML5 para navegador, a linguagem utilizada por essa framework é o JavaScript. 
* O servidor é desenvolvido em [Node.js](https://nodejs.org/en/) sendo escrito em JavaScript e também utilizando o [Express](https://expressjs.com/pt-br/) que é uma framework que possui diversas características que facilitam o desenvolvimento da nossa aplicação. 
* A comunicação entre cliente e o servidor será feita utilizando o [Socket.io](https://socket.io). 
* Como banco de dados será utilizado o [MySQL](https://www.mysql.com) que utiliza a linguagem SQL.

***


# Integrantes
<p>
Felipe Torres <a href="https://github.com/FelipeTorress">FelipeTorress</a><br>
Gustavo André <a href="https://github.com/tiratreco">tiratreco</a><br>
Weslley <a href="https://github.com/sirwez">sirwez</a><br>
Lucas Gomes<a href="https://github.com/LucasG-Silva">LucasG-Silva</a><br>
Gustavo Assunção <a href="https://github.com/gustavogk">gustavogk</a><br>
</p>
