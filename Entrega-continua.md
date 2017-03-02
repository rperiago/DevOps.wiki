Entrega continua ou CD 
A ideia aqui é apertar um botão e implantar seu código onde quiser (Ambiente de homologação, teste ou produção).

A entrega contínua deve começar pela implantação do software em um ambiente de teste que espelhe a produção.
 
executar os testes de aceitação automatizados ou testes de regressão são para garantir que nenhuma nova mudança de código quebrou as funcionalidades existentes. Casos os estes teste falharem então o processo deve parar. O desenvolvedor deve ser notificado automaticamente e alguém deve ser imediatamente designado para resolver esses problemas. Quando os testes de aceitação passarem, então todos os testes não-funcionais automatizados podem ser executados. 

Aqui pode ser executados testes de Carga e segurança.

tudo ok então podemos colocar em um ambiente de testes. Supondo que seu software passa todos os testes manuais, então você está pronto para subir para produção.

## Deployment Methods

#### Monólitos e Micro Serviços

#### Servidores mutáveis X imutáveis

#### Entrega azul / verde

#### Servidor Canário

Vejamos algumas ferramentas para ajudar neste processo

* [Jenkins](https://jenkins.io/)
* [Travis CI](https://travis-ci.org/)
* [GoCd](https://www.gocd.io/)
* [TeamCity](https://www.jetbrains.com/teamcity/)
* [Ansible](https://www.ansible.com/)
* [Chef](https://www.chef.io/)
* [Puppet](https://puppet.com/)
