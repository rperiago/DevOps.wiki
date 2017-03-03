## Continuous delivery ou CD 

A ideia aqui é apertar um botão e implantar seu código onde quiser (Ambiente de homologação, teste ou produção).

A entrega contínua deve começar pela implantação do software em um ambiente de teste que espelhe a produção.
 
executar os testes de aceitação automatizados ou testes de regressão são para garantir que nenhuma nova mudança de código quebrou as funcionalidades existentes. Casos os estes teste falharem então o processo deve parar. O desenvolvedor deve ser notificado automaticamente e alguém deve ser imediatamente designado para resolver esses problemas. Quando os testes de aceitação passarem, então todos os testes não-funcionais automatizados podem ser executados. 

Aqui pode ser executados testes de Carga e segurança.

tudo ok então podemos colocar em um ambiente de testes. Supondo que seu software passa todos os testes manuais, então você está pronto para subir para produção.

## Deployment Methods

#### Entrega azul / verde

As cores Azul e Verde são apenas marcadores de posição para representar um grupo de servidores.
A estratégia azul/verde ajuda a subir novos lançamentos, minimizando o tempo de inatividade.
Você tem dois ambientes, chamados verde e azul. E você tem um roteador para escolher qual esta online.

#### Servidor Canário

Um Servidor Canário funciona como um canário das minas de Carvão, é um servidor onde colocamos uma certa porcentagem do trafego apenas para verificar seu comportamento e verificar se o novo release sobrevive.

#### Monólitos e Micro Serviços

#### Servidores mutáveis X imutáveis

Como gerenciar seus servidores, como você gerencia os softwares em execução neles?




Vejamos algumas ferramentas para ajudar neste processo

* [Jenkins](https://jenkins.io/)
* [Travis CI](https://travis-ci.org/)
* [GoCd](https://www.gocd.io/)
* [TeamCity](https://www.jetbrains.com/teamcity/)
* [Ansible](https://www.ansible.com/)
* [Chef](https://www.chef.io/)
* [Puppet](https://puppet.com/)
