Entrega continua ou CD 
A ideia aqui é apertar um botão e implantar seu código onde quiser (Ambiente de homologação, teste ou produção).

A entrega contínua deve começar pela implantação do software em um ambiente de teste que espelhe a produção.
 
executar os testes de aceitação automatizados ou testes de regressão são para garantir que nenhuma nova mudança de código quebrou as funcionalidades existentes. Casos os estes teste falharem então o processo deve parar. O desenvolvedor deve ser notificado automaticamente e alguém deve ser imediatamente designado para resolver esses problemas. Quando os testes de aceitação passarem, então todos os testes não-funcionais automatizados podem ser executados. 

Aqui pode ser executados testes de Carga e segurança.

tudo ok então podemos colocar em um ambiente de testes. Supondo que seu software passa todos os testes manuais, então você está pronto para subir para produção.

* monólitos e microservices
* Servidores mutáveis X imutáveis
* implantações azul / verde e implementações canárias
* ferramentas

