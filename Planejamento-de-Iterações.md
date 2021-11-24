# Atalhos
- [1ª Iteração](#1ª-iteração)
- [2ª Iteração](#2ª-iteração)
- [3ª Iteração](#3ª-iteração)
- [Testes](Testes)
# Histórico de revisões deste documento

| Data       | Versão | Descrição                         | Ator                                              |
|------------|--------|-----------------------------------|---------------------------------------------------|
| 04/10/2021 | 0.1    | Sprint 1: Planejamento            | [Felipe Torres](https://github.com/felipetorress) |
| 20/10/2021 | 0.1    | Adição da Retrospectiva da 1ª iteração| [Felipe Torres](https://github.com/felipetorress) |
| 20/10/2021 | 0.2    | Sprint 2: Planejamento            | [Gustavo Assunção](https://github.com/gustavogk) |
| 08/11/2021 | 0.2    | Adição da Retrospectiva da 2ª iteração | [Gustavo Assunção](https://github.com/gustavogk) |
| 09/11/2021 | 1.0    | Sprint 3: Planejamento            | [Weslley](https://github.com/sirwez) |
| 24/11/2021 | 1.0    | Adição da Retrospectiva da 3ª iteração | [Weslley](https://github.com/sirwez) |

# 1ª Iteração
## Informações do Sprint
| Descrição       | Valor                                          |
|-----------------|------------------------------------------------|
| Data de início  | 06/10/2021                                     |
| Data de término | 18/10/2021                                     |
| Total de pontos | 81                                             |
| Duração         | 12 dias                                        |
| Líder           | [Felipe Torres](https://github.com/felipetorress) |

## Papéis
| Papel                     | Nome                                                       |
|---------------------------|------------------------------------------------------------|
| Desenvolvedor e Avaliador | <a href="https://github.com/FelipeTorress">Felipe Torres</a>   |
| Desenvolvedor e Avaliador | <a href="https://github.com/tiratreco">Gustavo André</a>       |
| Desenvolvedor e Avaliador |  <a href="https://github.com/sirwez">Wesley</a>             |
| Desenvolvedor e Avaliador | <a href="https://github.com/LucasG-Silva">Lucas</a> |
| Desenvolvedor e Avaliador | <a href="https://github.com/gustavogk">Gustavo Assunção</a>       |

## História planejada do Sprint
| Backlog item        | Atividade         | Issues | Pontos | Responsável                                                                                        | Finalizada             |
|-----------------------------------|-------------------------------------------------------------|--------|--------|----------------------------------------------------------------------------------------------------|------------------------|
| PB-1: Criar mapa          | Criar o primeiro mapa do jogo          | [#1](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/1)       | 25     | [Gustavo Assunção](https://github.com/gustavogk)   [Weslley](https://github.com/sirwez)                                                     | <ul>sim</ul> |
| PB-2: Adquirir e importar sprites          | Adquirir e importar as 2 sprites iniciais do jogo (Hidder e Seeker)       | [#2](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/2)       | 3     | [Felipe Torres](https://github.com/felipetorress)       | <ul>sim</ul>
| PB-3: Movimentação básica do Seeker          |  Implementar as especificidades de movimento do Seeker   | [#3](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/3)       | 15     | [Gustavo André](https://github.com/tiratreco) | <ul>sim</ul>
| PB-4: Movimentação básica do Hidder |  Implementar as especificidades de movimento do Hidder | [#4](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/4)       | 15     | [Felipe Torres](https://github.com/felipetorress) | <ul>sim</ul>
| PB-5: Criação do objetivo dos Hidders |  Encontrar e importar o asset dos objetivos dos hidders (caixas para serem abertas)| [#5](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/5)       | 3     | [Lucas](https://github.com/LucasG-Silva) | <ul>sim</ul>
| PB-5: Inserir os objetivos dos hidders no mapa |  Inserir os objetivos dos hidders (caixas) no mapa | [#6](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/6)       | 5     | [Gustavo Assunção](https://github.com/gustavogk)   [Weslley](https://github.com/sirwez) | <ul>sim</ul>
| PB-5: Interação dos hidders com o objetivo |  Fazer com que o hidder interaja por 10 segundos com a caixa | [#7](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/7)       | 15     | [Lucas](https://github.com/LucasG-Silva) <br> [Gustavo André](https://github.com/tiratreco)| <ul>não</ul>

## Avaliação de desempenho
| Membro                                                     | Desempenho                               | Avaliação |
|------------------------------------------------------------|------------------------------------------|-----------|
| [Felipe Torres](https://github.com/felipetorress)          | Executou com êxito suas atividades.      | 1.0       |
| [Gustavo André](https://github.com/tiratreco)              | Executou com êxito suas atividades.      | 1.0       |
| [Lucas](https://github.com/LucasG-Silva)                   | Executou com êxito suas atividades.      | 1.0       |
| [Weslley](https://github.com/sirwez)                       | Executou com êxito suas atividades.      | 1.0       |
| [Gustavo Assunção](https://github.com/gustavogk)           | Executou com êxito suas atividades.      | 1.0       |

Todos os participantes fizeram suas atividade assim como requerido.

## Sprint Review
### Planejado
- Criar mapa
- Adquirir e importar sprites
- Movimentação básica do _Seeker_
- Movimentação básica do _Hidder_
- Criação do objetivo dos _Hidders_
- Inserir os objetivos dos _Hidders_ no mapa
- Fazer com que o _Hidder_ interaja por 10 segundos com a caixa

### Não Implementado
- Necessário refinar na interação do _Hidder_ com os objetivos. A animação e interação está feita, porem ainda falta a mecânica de interagir por um certo tempo para concluir o objetivo.


## Sprint Retrospective
### Problemas
- Pouco domínio de design ao fazer o mapa e na utilização da ferramenta que possibilita o mesmo (Tiled).
- Inexperiência no uso da ferramenta de criação de jogos de navegador (Phaser.JS).
- Problemas na divisão das atividades do Product Backlog, algumas atividades deviam ter sido quebrada em menores.

### Ações
- Aprofundar no estudo sobre as ferramentas utilizadas.
- Adicionar novos itens no Product Backlog, itens estes vindos da quebra de outras atividades e reavaliar as prioridades.

# 2ª Iteração
## Informações do Sprint
| Descrição       | Valor                                          |
|-----------------|------------------------------------------------|
| Data de início  | 27/10/2021                                     |
| Data de término | 08/11/2021                                     |
| Total de pontos | 120                                            |
| Duração         | 12 dias                                        |
| Líder           |[Gustavo Assunção](https://github.com/gustavogk)|

## Papéis
| Papel                     | Nome                                                       |
|---------------------------|------------------------------------------------------------|
| Desenvolvedor e Avaliador | <a href="https://github.com/FelipeTorress">Felipe Torres</a>|
| Desenvolvedor e Avaliador | <a href="https://github.com/tiratreco">Gustavo André</a>    |
| Desenvolvedor e Avaliador |  <a href="https://github.com/sirwez">Wesley</a>             |
| Desenvolvedor e Avaliador | <a href="https://github.com/LucasG-Silva">Lucas</a> |
| Desenvolvedor e Avaliador | <a href="https://github.com/gustavogk">Gustavo Assunção</a> |

## História planejada do Sprint
| Backlog item        | Atividade         | Issues | Pontos | Responsável                                                                                        | Finalizada             |
|-----------------------------------|-------------------------------------------------------------|--------|--------|----------------------------------------------------------------------------------------------------|------------------------|
| PB-5: Interação dos hidders com o objetivo |  Fazer com que o hidder interaja por 10 segundos com a caixa | [#24](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/24)       | 15     | [Gustavo André](https://github.com/tiratreco)| <ul>sim</ul>
| PB-6: Inclusão da mecanica básica de visão do Seeker e Hidder |  Implementar as especificidades de visão do Seeker e Hidder | [#8](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/8)   [#9](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/9)    | 25     | [Gustavo André](https://github.com/tiratreco) <br> [Felipe Torres](https://github.com/felipetorress) | <ul>sim</ul>
| PB-7: Criar Mecanica do Seeker capturar um Hidder |  Funcionalidade do Seeker de poder capturar um Hidder na partida  | [#25](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/25)       | 40     | [Lucas](https://github.com/LucasG-Silva) | <ul>sim</ul>
| PB-8: Encontrar os efeitos sonoros para jogo |  Procurar os efeitos sonoros para ser utilizado no jogo  | [#26](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/26)       | 10     | [Gustavo Assunção](https://github.com/gustavogk) [Weslley](https://github.com/sirwez)| <ul>sim</ul>
| PB-9: Inserção do efeitos sonoros |  Inserção de efeito sonoros que serão utilizados no jogo  | [#27](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/27)       | 30     | [Gustavo Assunção](https://github.com/gustavogk) [Weslley](https://github.com/sirwez)| <ul>sim</ul>

## Avaliação de desempenho
| Membro                                                     | Desempenho                               | Avaliação |
|------------------------------------------------------------|------------------------------------------|-----------|
| [Felipe Torres](https://github.com/felipetorress)          | Executou com êxito suas atividades.(corrigiu bugs de som)      | 1.0       |
| [Gustavo André](https://github.com/tiratreco)              | Executou com êxito suas atividades.(auxiliou o restante do grupo com as tasks)     | 1.0       |
| [Lucas](https://github.com/LucasG-Silva)                   | Executou com êxito suas atividades.      | 1.0       |
| [Weslley](https://github.com/sirwez)                       | Executou com êxito suas atividades.      | 1.0       |
| [Gustavo Assunção](https://github.com/gustavogk)           | Executou com êxito suas atividades.      | 1.0       |

## Sprint Review
### Planejado
- Inserir os efeitos sonoros no jogo
- Criar Mecanica do Seeker capturar um Hidder
- Melhorar a mecanica dos Hidders interagir com os objetivos
- Consertar o Hitbox dos objetivos
- Implementar CI/CD
- Realizar Testes da Aplicação

### Não Implementado
- Não foram realizados testes para aplicação

## Sprint Retrospective
### Problemas
- Alguns Membros ainda não dominam conceitos da Framework Phaser 3 

### Ações
- Aprofundar no estudo sobre a Framework

# 3ª Iteração
## Informações do Sprint
| Descrição       | Valor                                          |
|-----------------|------------------------------------------------|
| Data de início  | 10/11/2021                                     |
| Data de término | 24/11/2021                                     |
| Total de pontos | 165                                            |
| Duração         | 14 dias                                        |
| Líder           | [Weslley](https://github.com/sirwez)           |

## Papéis
| Papel                     | Nome                                                       |
|---------------------------|------------------------------------------------------------|
| Desenvolvedor e Avaliador | <a href="https://github.com/FelipeTorress">Felipe Torres</a>   |
| Desenvolvedor e Avaliador | <a href="https://github.com/tiratreco">Gustavo André</a>       |
| Desenvolvedor e Avaliador |  <a href="https://github.com/sirwez">Wesley</a>             |
| Desenvolvedor e Avaliador | <a href="https://github.com/LucasG-Silva">Lucas</a> |
| Desenvolvedor e Avaliador | <a href="https://github.com/gustavogk">Gustavo Assunção</a>       |

## História planejada do Sprint
| Backlog item        | Atividade         | Issues | Pontos | Responsável                                                                                        | Finalizada             |
|-----------------------------------|-------------------------------------------------------------|--------|--------|----------------------------------------------------------------------------------------------------|------------------------|
| PB-10: Criação dos portões de saída          | Criar os portões de saída dos Hidders no jogo      | [#53](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/53)       |   25   |    [Gustavo Assunção](https://github.com/gustavogk)        | <ul>sim</ul> |
| PB-11: Finalizar a partida          | Fazer com que o Hidder ou Seeker ganhe a partida      | [#54](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/54)       |  20  | [Gustavo André](https://github.com/tiratreco) <br>  [Felipe Torres](https://github.com/felipetorress)                                                    | <ul>não</ul> |
| PB-12: Criação do Menu do jogo          | Criação do menu que ira gerenciar o jogo      | [#55](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/55)       |   40   |  [Lucas](https://github.com/LucasG-Silva) <br> [Weslley](https://github.com/sirwez) | <ul>sim</ul> |
| PB-13: Criação do sistema de Partidas Online          | Permite que jogadores joguem contra outros na internet      | [#56](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/56)       |   60   | [Gustavo André](https://github.com/tiratreco) <br> [Felipe Torres](https://github.com/felipetorress)                                                     | <ul>sim</ul> |
| PB-14: Login de usuário          | Login no jogo para usuários cadastrados      | [#57](https://github.com/ES2-UFPI/Hidden-in-the-Dark/issues/57)       |   20   |    [Weslley](https://github.com/sirwez)    | <ul>não</ul> |


## Avaliação de desempenho
| Membro                                                     | Desempenho                               | Avaliação |
|------------------------------------------------------------|------------------------------------------|-----------|
| [Felipe Torres](https://github.com/felipetorress)          | Executou com êxito suas atividades.      | 1.0       |
| [Gustavo André](https://github.com/tiratreco)              | Executou com êxito suas atividades.      | 1.0       |
| [Lucas](https://github.com/LucasG-Silva)                   | Executou com êxito suas atividades.      | 1.0       |
| [Weslley](https://github.com/sirwez)                       | Executou com êxito suas atividades.      | 1.0       |
| [Gustavo Assunção](https://github.com/gustavogk)           | Executou com êxito suas atividades.      | 1.0       |

## Sprint Review
### Planejado
- Criar os portões de saida
- Finalizar partida
- Criação do Menu do Jogo
- Criação do sistema de partida Online
- Login de usuário

### Não implementado
- Login de usuário mais complexo
- Finalizar partida

## Sprint Retrospective
### Problemas
- A equipe não tinha experiência com a implementação de jogos online.
