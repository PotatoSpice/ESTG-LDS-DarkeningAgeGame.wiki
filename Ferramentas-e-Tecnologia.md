# Arquitetura Tecnológica

Dada a dimensão do projeto e os seus vários componentes será necessário a definição das tecnologias para suporte à implementação.

Tendo em consideração as pesquisas e análises realizadas por parte do grupo, as tecnologias abordadas são as seguintes:

![dotNetCoreLogo](https://user-images.githubusercontent.com/44165718/105259719-351f8180-5b84-11eb-8acd-0677ad292935.jpg)

- É previsto a utilização da framework [ASP.NET Core 3.1](https://docs.microsoft.com/en-us/aspnet/core/release-notes/aspnetcore-3.1?view=aspnetcore-3.1) num componente de considerável dimensão do projeto. No nosso caso, referimo-nos a um serviço web RESTful e um serviço de comunicação *real-time*, para sistemas de chat e atualizações constantes do jogo para vários clientes.

![unityLogo](https://user-images.githubusercontent.com/44165718/105259738-41a3da00-5b84-11eb-94f4-d577c4a05e6e.png)

- Sendo o objetivo do projeto a construção de um jogo RTS, será necessário a construção de um componente gráfico e interativo para os jogadores. Este desenvolvimento será concretizado recorrendo ao *game engine* [Unity](https://unity.com/solutions/game).

![angularLogo](https://user-images.githubusercontent.com/44165718/105259744-449eca80-5b84-11eb-852a-bf66fb7490f0.png)

- Visto que se trata de um jogo para vários jogadores online, deverá ser disponibilizada uma plataforma para autenticação, vista do perfil e histórico de jogos, tal como a criação de salas para início do jogo. Para isso, ficou decidido a construção de uma plataforma web desenvolvida através da framework [Angular](https://angular.io/).

# Ferramentas

### Armazenamento de Dados
- Havendo necessidade para o armazenamento de dados globais ao projeto, foi implementada uma *RESTful API* que faz uso de uma **base de dados SQL** para guardar todo tipo de informação pesistente, como dados de utilizadores, histórico de partidas, etc. 
- Relativamente ao Servidor de Jogo, é seguida uma abordagem em memória, sendo a única forma de armazenamento persistente as configurações do jogo em **ficheiros JSON**.

### Comunicação em *real-time*
<p><blockquote>
Para a comunicação entre cliente e servidor em tempo real serão abordados sockets utilizando os protocolos TCP/IP, UDP e também [Websockets](https://en.wikipedia.org/wiki/WebSocket), sendo este último utilizado visto que o componente de gestão de salas estará implementada no browser.
</blockquote></p>

- **[Atualização 2ª Milestone]** Como descrito no ponto anterior, visto que o componente de salas de início de jogo estará implementado no browser, a melhor alternativa de implementação para comunicação em tempo-real, nesse contexto, será *Websockets*. 
- Contudo, após a análise final da comunicação entre os jogadores *em-jogo*, tal como o quão *pesadas* serão as atualizações do jogo em tempo-real, viu-se que *Websockets* também seria o melhor caminho a seguir aqui.
- Ou seja, o serviço Web onde estão implementados os componentes de gestão de salas para início do jogo e atualizações e processamento do jogo utiliza como tecnologia de comunicação em tempo-real, [Websockets](https://en.wikipedia.org/wiki/WebSocket).

### Design Gráfico
- Para a implementação das páginas web relativamente ao componente *Game Client*, no browser, é utilizada a framework [Bootstrap 4](https://getbootstrap.com/docs/4.5/getting-started/introduction/) em grande parte.

# Em forma de resumo ...

O projeto tem por base o conjunto de componentes demonstrados no próximo diagrama, em *bird's eye view*.

![System_Architecture_Layout](https://user-images.githubusercontent.com/44165718/105259764-4ff1f600-5b84-11eb-8805-b90cd7a21a7b.png?display=inline-block)
![System_Architecture_Layout2](https://user-images.githubusercontent.com/44165718/105259770-52ece680-5b84-11eb-97da-affe060ce2c5.png?display=inline-block)

- O diagrama deve ser analisado de cima para baixo, isto é os componentes estão relacionados tendo em conta a sua posição relativamente aos componentes diretamente acima ou abaixo.
- Por exemplo, o componente *Processamento Jogo* comunica com o componente *Interface Jogo* e *Web Service*, tal como também contém o seu próprio armazenamento de dados. Já o componente "Gestão Salas" simplesmente comunica com *Game Client*.
- O esquema de cores separa os componentes relativamente à sua implementação, ou seja componentes com a mesma cor estarão implementados na mesma aplicação.
- Adicionalmente, do lado esquerdo está descrito a que grupo pertencem os componentes posicionados na linha.