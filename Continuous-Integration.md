## Continuous Integration, ou CI. 

A CI ajuda com os objetivos de eficiência em nosso desenvolvimento, implantação,  pipeline operacional e o objetivo de um software de qualidade.

O CI é um processo onde os desenvolvedores confirmam seu código ao longo do dia para um repositório compartilhado e cada commit é automaticamente construído e testado, e os resultados são enviados aos desenvolvedores. Ao criar e testar automaticamente cada commit, você pode identificar erros imediatamente.



Ferramentas que podem ajudar na integração continua

* Linters (pylint, jslint, csslint)
* Versionamento (Git, hooks, post_commit, pre_commit, [git flow](https://danielkummer.github.io/git-flow-cheatsheet/index.pt_BR.html))
* Migrations( cuidados e melhores praticas com banco de dados)
* Testes
* Ambientes espelhados (Virtual Box , Docker , Vangrant)
* Automatizando o build (Jenkins)

### Versionamento

Entrega contínua e uma Cultura _DevOps_ exigem disciplina e colaboração. O processo de entrega de uma equipe disciplinada sempre começa com um _commit_.

Algumas dicas para um bom uso de versinamento

* commits de pequenas mudanças
* usar um plugin ou metodologia para ajudar a organizar melhor suas colaborações, _[git flow](https://danielkummer.github.io/git-flow-cheatsheet/index.pt_BR.html)_ é um bom exemplo disso
* Hooks de pre e pós commit
* [Versionamento Semântico](http://semver.org/lang/pt-BR/#versionamento-semntico-200)

### Automatizando o build

### Testes

* Testes de unidade: 
> práticas como TDD [3] e refatoração [10] dão bastante ênfase nesse tipo de teste, que exercita unidades de código iso- ladamente sem a necessidade de subir e aplicação inteira. Esses testes geralmente rodam bem rápido – na ordem de milissegundos – podendo ser executados com bastante frequência e fornecendo o melhor tipo de feedback para os desenvolvedores.
* Testes de integração ou testes de componente: 
> exercitam uma parte da aplicação ou como ela se integra com suas dependências, por exem- plo: um banco de dados, um serviço REST, uma  la de mensagens, ou até mesmo os frameworks e bibliotecas utilizados. Dependendo do componente que está sendo testado, a execução desses testes podem exigir que partes do sistema estejam rodando.

* Testes funcionais ou testes de aceitação: 
> exercitam as funcionalidades do sistema como um todo, do ponto de vista externo. Geralmente este tipo de teste exercita a interface gráfica ou simula a interação com o sistema do ponto de vista de um usuário. Esses testes geralmente são mais lentos pois exigem que a maior parte do sistema esteja rodando.

A uma infinidade de tipos de testes, mas aqui vamos focar nos que são mais úteis na Integração Continua, vamos começar pelos teste unitários.

Os testes unitários são o nível mais granular de testes, uma vez que testam uma única unidade de código. Eles são responsáveis ​​por determinar se suas classes, funções e métodos se comportam da maneira esperada. Testes de unidade precisam ser rápidos para que eles possam fornecer aos desenvolvedores feedback imediato. 

Se um desenvolvedor executa os testes de unidade antes e depois de fazer alterações, eles saberão se uma alteração que eles fizeram causou algum problema. Por isso quero dizer coisas como bancos de dados, sistemas de arquivos, a rede ou qualquer coisa desse tipo. 

Agora, a razão para isso é duas partes. Primeiro, garante que os testes são executados muito rapidamente. Se os testes levam vários minutos para serem executados, os desenvolvedores acabarão por executá-los. Os desenvolvedores precisam ser capazes de fazer continuamente alterações de código e obter feedback imediato sobre se essas mudanças quebrou alguma coisa.

E a segunda razão é que estamos tentando determinar se a lógica no código está executando corretamente. Portanto, neste nível de testes, vamos supor que os recursos externos funcionaram corretamente. Essas coisas serão testadas em um nível mais alto. Vamos dar uma olhada em um teste de unidade real. Primeiro, vamos verificar a funcionalidade que queremos testar.

Aqui temos uma classe de usuário. E nós temos alguns métodos nele. Temos um método para normalizar o nome de um usuário. Um para maiúsculas o nome e outro para criar um URL slug. Vejamos como testar a unidade e ver se podemos verificar se esses métodos se comportam como esperamos que eles façam. 

Neste exemplo, você pode ver que temos uma classe de teste de unidade de usuário e alguns métodos de teste nele. Começamos com o método de configuração. É aqui que podemos executar o código antes de cada teste para que possamos garantir que inicializamos qualquer coisa que possamos precisar. Neste caso, estou enviando uma variável de usuário para uma nova instância de um objeto de usuário. E, em seguida, temos alguns testes para validar que alguns dos métodos na classe de usuário estão funcionando corretamente. Primeiro, testar o método de nome uniforme. Em seguida, o maiúsculas e, finalmente, o slug método. E se corrermos isso, tudo passa.

Assim, testar a este nível fornece um nível de confiança que as funções individuais estão fazendo o que deveriam. Não é incomum para desenvolvedores a luta com a criação de bons testes de unidade. E geralmente isso é porque o código não foi escrito para ser testado unidade. Se o seu código instancia diretamente coisas como conexões de banco de dados dentro de suas classes, então você pode ter que fazer algum código re-factoring para usar coisas como injeção de dependência.

