# Continus Delivery

CD significa que você pode pressionar um botão e implantar seu código.

CD deve pegar o artefato que seu servidor de CI criado e usá-lo no processo de implantação. Ao usar o mesmo artefato ao longo dos diferentes estágios, você reduz o potencial de problemas causados ​​pela criação de seu aplicativo várias vezes ao longo do pipeline. Ao reconstruir em estágios diferentes, você corre o risco de inconsistências que podem ser causadas por diferenças nas versões de software ou alterações no seu processo de compilação que podem não ser aplicadas a cada fase.

Ok, vamos dar uma olhada no que o CD pode parecer com Jenkins. Como você pode ver, temos um projeto separado para nossa implantação. E quando clicamos no botão Construir, apresentamos algumas opções, incluindo o ambiente ao qual queremos enviá-lo e a versão da compilação que queremos enviar. Então, uma vez que selecionamos a versão que queremos enviar e clique em Build, ele vai entregar isso para esse ambiente. Então você pode ver que o número seis está em execução, e uma vez que atualizamos a página, ela está concluída.

Agora isso era apenas um exemplo grosseiro. Ele não mostra detalhes de como o implementamos, e isso é porque CI e CD são tópicos tão amplos que realmente precisam ser abordados em um curso separado.