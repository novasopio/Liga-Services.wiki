## UC01 - Cadastro do cliente

## UC14- Executar serviço solicitado

## UC06- Serviço Programado
![diagrama de classes 2  drawio (2)](https://github.com/novasopio/Liga-Services/assets/163161334/2d30c148-54ba-4691-900c-a48e89ae9b51)


## UC07 -Serviço Urgente 
![diagrama de classes 2  drawio (4)](https://github.com/novasopio/Liga-Services/assets/163161334/2eeb9017-df8a-4d2e-8409-234c37a7a50e)





## UC19 - Cadastro do prestador de serviço 

## UC17- Avaliação e Feedback
+-----------------+            +----------------+            +-----------------+         +-------------+
|    Cliente      |            |    Sistema     |            |    Servico      |         |  Avaliacao  |
+-----------------+            +----------------+            +-----------------+         +-------------+
        |                           |                           |                          |
        | Receber notificação       |                           |                          |
        |<------------------------- |                           |                          |
        |                           |                           |                          |
        | Criar Avaliação           |                           |                          |
        |-------------------------> |                           |                          |
        |                           |                           |                          |
        | Enviar Feedback           |                           |                          |
        |-------------------------->|                           |                          |
        |                           | Armazenar Feedback        |                          |
        |                           |-------------------------> |                          |
        |                           |                           |                          |
        |                           |                           |                          |
        |                           | Visualizar Feedbacks      |                          |
        |                           |<------------------------- |                          |
        |                           |                           |                          |
        +-----------------+         +----------------+         +-----------------+         +-------------+