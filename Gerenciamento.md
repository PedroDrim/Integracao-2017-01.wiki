# Welcome to the integracao201701 wiki!

## Escopo
Este projeto trata-se da prática de integração de um ambiente qualquer ao sistema HORUS do Ministério da Saúde, por meio do uso de requisições remotas ao sistema.
## Requisitos
    -Fornecer os serviços do sistema Horus a qualquer aplicação que utilizar deste módulo.
    -Construir a requisição com os dados de uma aplicação externa.
    -Fazer a comunicação via requisições remotas com o sistema HORUS.    
    -Obter e tratar resposta do sistema de acordo com o negócio.
    -Evitar falhas e manter integridade dos dados.
## Proposta de Solução
De acordo com a [Arquitetura do Sistema](https://github.com/PedroDrim/integracao201701#detalhamento-da-arquitetura) haverá uma interface contendo todos os serviços do HORUS que poderá ser acessada por uma aplicação externa(Barramento). Essa interface será implementada por uma classe Bsus, que fará remotamente a chamada do serviço para outra interface(Connection). A classe ConnectionBsus que implementa a interface Connection fará a chamada do serviço, montando a requisição e obtendo a resposta. A classe Bsus novamente receberá apenas a resposta da Connection, e irá tratar a resposta de acordo com o negócio. A classe circuit breaker tratará de tolerância a falhas e latência durante a requisição.
## Tarefas
De acordo com a arquitetura também dividimos as tarefas entre os integrantes do grupo:
Implementação pacote BSUS Interface - Pedro Henrique   
Implementação pacote BSUS Util - Pedro Henrique/Vinicius Machado   
Implementação Circuit Breaker - Pedro Henrique   
Implementação pacote BSUS Implementação(exceto circuit breaker) - Vinicius Machado   
Implementação casos de testes para todas as classes - Pedro Henrique/Vinicius Machado   
ReadMe/Arquitetura - Pedro Henrique   
Wiki/Requisitos - Vinicius Machado   