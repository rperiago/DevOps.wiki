## Continuous Integration, ou CI. 

A CI ajuda com os objetivos de eficiência em nosso desenvolvimento, implantação,  pipeline operacional e o objetivo de um software de qualidade.

O CI é um processo onde os desenvolvedores confirmam seu código ao longo do dia para um repositório compartilhado e cada commit é automaticamente construído e testado, e os resultados são enviados aos desenvolvedores. Ao criar e testar automaticamente cada commit, você pode identificar erros imediatamente.

Segue algumas etapas de um bom CI

* Ambientes espelhados
* Versionamento 
* Linters 
* Migrations
* Testes
* Build

### Versionamento

Entrega contínua e uma Cultura _DevOps_ exigem disciplina e colaboração. O processo de entrega de uma equipe disciplinada sempre começa com um _commit_.

Algumas dicas para um bom uso de versinamento

* commits de pequenas mudanças
* usar um plugin ou metodologia para ajudar a organizar melhor suas colaborações, _[git flow](https://danielkummer.github.io/git-flow-cheatsheet/index.pt_BR.html)_ é um bom exemplo disso
* Hooks de pre e pós commit
* [Versionamento Semântico](http://semver.org/lang/pt-BR/#versionamento-semntico-200)

### Build

O processo de Build é prepara o código para ser entregue em qualquer ambiente seja ele Produção, Teste, homologação ou qualquer outro ambiente.

Este processo se beneficia muito da automação um dos fundamentos da cultura _DevOps_

Podemos fazer uso de ferramentas ou scripts para automatizar este processos exemplo:

* [Jenkins](https://jenkins.io/)
* [Travis CI](https://travis-ci.org/)
* [TeamCity](https://www.jetbrains.com/teamcity/)

Scripts escritos em qualquer linguagens como:

* Shell Script
* Python
* Ruby
* Go
* PHP
* Java



### Testes

* Testes de unidade:
> práticas como TDD e refatoração dão bastante ênfase nesse tipo de teste, que exercita unidades de código isoladamente sem a necessidade de subir e aplicação inteira. Esses testes geralmente rodam bem rápido – na ordem de milissegundos – podendo ser executados com bastante frequência e fornecendo o melhor tipo de feedback para os desenvolvedores.

* Testes de integração ou testes de componente:
> exercitam uma parte da aplicação ou como ela se integra com suas dependências, por exemplo: um banco de dados, um serviço REST, uma fila de mensagens, ou até mesmo os frameworks e bibliotecas utilizados. Dependendo do componente que está sendo testado, a execução desses testes podem exigir que partes do sistema estejam rodando.

* Testes funcionais ou testes de aceitação: 
> exercitam as funcionalidades do sistema como um todo, do ponto de vista externo. Geralmente este tipo de teste exercita a interface gráfica ou simula a interação com o sistema do ponto de vista de um usuário. Esses testes geralmente são mais lentos pois exigem que a maior parte do sistema esteja rodando.

