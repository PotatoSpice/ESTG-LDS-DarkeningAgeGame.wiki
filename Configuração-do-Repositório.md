# Organização do Repositório

- Visto no diagrama abaixo e tendo em conta que as várias aplicações desenvolvidas estão num repositório único, existirá para cada componente do projeto um GIT [Orphan Branche](https://www.git-scm.com/docs/git-checkout#Documentation/git-checkout.txt---orphanltnewbranchgt). 

- Isto é, existe um branch para a API, para o *Game Client* no browser, para a GUI do jogo em Unity e outro para o servidor dedicado do jogo.

- Por sua vez, o *master branch* contém cada uma das aplicações, em princípio, com a versão mais atualizada sobre o *deployment*. Contudo, não chegou a realizar-se nenhum *deploy* das aplicações durante o projeto.

![repo_organization](https://user-images.githubusercontent.com/44165718/105228731-d42f8380-5b5a-11eb-8c93-5df87addd30a.jpg)

# Práticas para organização de *Commits*

Para cada commit, normalmente, a descrição deverá começar com pelo menos uma das *tags* seguintes:

- feature (código novo, nova funcionalidade);
- refactor (correções pontuais de código, entre commits);
- hotfix (correções de maior escala para problemas em específico, entre merge-requests);
- docs (atualização de documentação do código);

# CI & CD

No decorrer do desenvolvimento, todo o CI estaria a ser executado através das ferramentas disponibilizadas pelo Gitlab da instituição. Contudo, esses ficheiros (.gitlab-ci.yml) não serão trazidos para este repositório, visto que se trata no fundo de um arquivo para um projeto já dado como terminado.