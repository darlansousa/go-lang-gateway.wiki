O que está sendo desenvolvido?

* Desenvolvimento de um "gateway de pagamento"
* Cada cliente da Gateway terá uma "Account" e um Secret
* Cada transação será executada via API REST
* Quando uma transação é enviada via API, seus dados serão encaminhados para o processador do pagamento

Como irá funcionar?

![](https://files.fm/thumb_show.php?i=qqvdf537b)

Tecnologias a serem utilizadas

* Frontedn Painel: Next.js
* Backend Painel: Nest.js
* Micreservice processamento: Golang
* Apache Kafka


Caso de uso: "Process Transaction"
* Receberá os dados de uma transação
* Criará uma transação
* Adicionará o cartão de crédito a essa transação
* Se o catão de rédito for inválido:
  * Os dados da transação serão inseridos na base de dados com status rejected com a mensagem de erro
  * A transação será publicada no Kafka 
* Caso a transação não seja aprovada
  * Os dados da transação serão inseridos na base de dados com status rejected com a mensagem de erro
  * A transação será publicada no Kafka 
* Caso a transação seja aprovada:
  * Os dados da transação serão inseridos na base de dados com status approved
  * A transação será publicada no Kafka 

