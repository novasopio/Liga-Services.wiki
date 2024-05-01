# **AFAZERES DE CADA UM** 
* Listar os Requisitos de Usuário no formato de História de Usuários (User Stories) - **4 por integrante da equipe**, mínimo de 15. Priorizar os requisitos seguindo o padrão de MoSCoW. 
* Detalhar requisitos funcionais (**1 por integrante da equipe**, mínimo de 5), apresentando Função, Descrição, Entradas, Origem, Saídas, Destino, Ação, Pré-condição, Pós-condição, Efeitos Colaterais.
* Detalhar requisitos não-funcionais (**4 por integrante da equipe**, mínimo de 15), classificando-os de acordo com as características da norma ISO/IEC 25010.
* Faça a matriz de rastreabilidade entre as Histórias de Usuário e os Requisitos de Sistema
* **Listar as coisas em ordem alfabética, conforme seu nome colocar sua inicial Ex: UR-L1,UR-M1, UR-P1, UR-S1**  

# Requisitos

## Histórias de usuário (EX: UR-L1) **OBS: por exemplo não é necessário ter um em cada tópico, podem ter dois ou mais de cada pessoa**

### **Must Have**

> UR-L1 Como usuário solicitante, quero buscar serviços por categoria de prestadores, para que fique mais fácil de encontrar um prestador de serviços específico.

> 

> UR-P1 Como prestador de serviço, quero poder fazer contrapropostas referentes à valores e horários (caso não seja um serviço urgente). 

> UR-S1 Como cliente, quero agendar um serviço com data e hora específica, para que seja conveniente com meus horários. 

### **Should Have**

> UR-L2 Como usuário visitante, quero fotos de serviços já feitos, para que eu possa pré-avaliar a qualidade de serviço feita pelos prestadores da plataforma.

> UR-L3 Como prestador, desejo receber adiantamento da remuneração do serviço solicitado para garantir que não serei prejudicado por falta de pagamento.

> 

> UR-P2 Como um usuário do site, desejo uma experiência de navegação rápida e fluida, então espero que o site seja otimizado para carregar em menos de 3 segundos.

>  

### **Could Have**

> UR-L4 Como usuário visitante, quero fotos de serviços já feitos, para que eu possa pré-avaliar a qualidade de serviço feita pelos prestadores da plataforma.

>

> UR-P3 Como um cliente, gostaria de ter a opção de salvar prestadores de serviço favoritos em uma lista de favoritos no site, para facilitar o acesso e a contratação de profissionais que já trabalhei ou que desejo contatar novamente no futuro.

> UR-S4 Como cliente, quero uma notificação de conclusão do serviço com fotos, para realizar um feedback de satisfação no aplicativo. 

### **Would Have**

> UR-L5 Como usuário, quero classificação de estrelas dos prestadores de serviço, para escolher se quero contratar seu trabalho.

> 

> UR-P4 Como prestador de serviço, desejaria ter cursos profissionalizantes e de aperfeiçoamento para a a área que atuo dentro do site/aplicativo.

> 

## Requisitos do sistema

### Requisitos funcionais

**RQF-L1**| Parte do pagamento adiantado
-----------|--------------
Função| Adiantar parte do pagamento do serviço ao prestador.
Descrição| Para dar início ao serviço, o site/app cobra do solicitante um adiantamento de parte do pagamento.
Entradas| Solicitação do serviço.
Origem| Checagem de cliente; checagem de prestador; checagem de serviço.
Saídas| Pagamento; recibo; liberação do serviço.
Destino| Pagamento assegurado no banco de dados até a finalização do serviço; recibo para o solicitante; aviso de pagamento concluído ao prestador.
Ação| É feita a solicitação do serviço; o prestador dá o aceite; o sistema faz a cobrança de parte do pagamento ao solicitante; é feito o pagamento que é guardado em um banco de dados; é enviado um recibo para o solicitante; o prestador é notificado.
Requer| Prestador aceitar a solicitação.
Pré-condição| Fazer a solicitação na área "Agendar Serviços".
Pós-condição| A solicitação após aceita pelo prestador e paga pelo solicitante, é registrada no banco de dados, gerando recibo disponível no app/site.
Efeitos colaterais| Possível lentidão no envio dos dados de pagamento devido a problemas de rede do usuário.


**RQF-M1**| ...
-----------|--------------
Função| 
Descrição| 
Entradas| 
Origem|
Saídas 
Destino| 
Ação| 
Pré-condição| 
Pós-condição| 
Efeitos colaterais| 


**RQF-P1**| O aceitamento ou não de serviço por parte do prestador
-----------|--------------
Função| Aceitar Serviço
Descrição| Esta função permite ao prestador de serviço analisar e aceitar ou recusar uma solicitação de serviço recebida através do aplicativo/site.
Entradas| Solicitação de serviço recebida pelo prestador de serviço.
Origem| Pedido de serviço agendado ou urgente
Saídas| Confirmação de aceitação ou recusa da solicitação // Status atualizado da solicitação no aplicativo/site (aceitada ou recusada).
Destino| SMS ao solicitante com o status do pedido atualizado
Ação| O prestador de serviço acessa o aplicativo/site, analisa uma solicitação de serviço pendente, e decide se aceita ou recusa a solicitação. Se aceita, confirma a aceitação; se recusa, fornece uma razão opcional para a recusa.
Pré-condição| O prestador de serviço precisa estar logado na plataforma e deve haver pelo menos uma solicitação de serviço pendente para análise.
Pós-condição| O status da solicitação é atualizado conforme a decisão do prestador (aceita ou recusada). Se a solicitação é aceita, o serviço é agendado e o cliente é notificado da confirmação.
Efeitos colaterais| 


**RQF-S1**| Agendamento de serviço
-----------|--------------
Função| Agendar um serviço de forma urgente ou data e hora específica.
Descrição| Reserva um horário, data, local e os detalhes do serviço a ser prestado. 
Entradas| Informações de cadastro inicial do cliente.
Origem| Armazém de dados do sistema de cadastro do cliente. 
Saídas| As opções mais relevantes de serviço são propostas ao cliente.
Destino| SMS do pedido de serviço enviado ao trabalhador solicitado. 
Ação| Com os dados do cliente do sistema de cadastro, o cliente especifica o serviço desejado. Com base nessas informações o sistema apresenta opções relevantes ao cliente, o qual faz a seleção do trabalhador. Então, uma solicitação é criada, detalhando a data, hora, local e especificações do serviço. Assim, um SMS é enviado ao prestador de serviço designado, informando sobre o pedido e permitindo que se prepare para atender à solicitação do cliente.
Pré-condição| Cadastro inicial do cliente.
Pós-condição| Confirmação de agendamento de serviço.
Efeitos colaterais| 

### Requisitos Não Funcionais

> RQNF-L1 O software deve ser compatível com todas as telas de 2012 para frente. [Portabilidade]

> RQNF-L2 Deve lidar com um grande volume de usuários. [Desempenho] 

> RQNF-L3 

> RQNF-L4 

> RQNF-M1 

> RQNF-M2

> RQNF-M3

> RQNF-M4

> RQNF-P1 O site deve ser facilmente mantido e atualizado, facilitando a realização de futuras alterações, correções de bugs e implementação de novos recursos. [Manutenibilidade]

> RQNF-P2 O site deve ser capaz de interagir e integrar-se com outros sistemas e serviços externos, como sistemas de pagamento online e sistemas de notificação por e-mail, garantindo uma boa experiência de usuário. [Interoperabilidade]

> RQNF-P3 O site deve fornecer registros detalhados de atividades e transações realizadas pelos usuários, permitindo a rastreabilidade completa de ações e eventos para fins de análise de segurança. [Rastreabilidade]

> RQNF-P4 O site deve ser capaz de se adaptar dinamicamente a diferentes velocidades de conexão à internet dos usuários, garantindo uma experiência de usuário otimizada mesmo em conexões de baixa qualidade. [Adaptabilidade]

> RQNF-S1 Deve ser compatível em iOS e Android. [Portabilidade]

> RQNF-S2 O software deve suportar idiomas como o Português, Inglês, Espanhol. [Usabilidade]

> RQNF-S3 O app deve garantir a segurança dos dados do usuário com criptografia, autenticação e autorização. [Segurança]

> RQNF-S4 O sistema deve ser capaz de recomendar serviços em até de 15 segundos. [Desempenho]


## Matriz de Rastreabilidade 

|     |UR-L1|UR-L2|UR-L3|UR-L4|UR-M1|UR-M2|UR-M3|UR-M4|UR-P1|UR-P2|UR-P3|UR-P4|UR-S1|UR-S2|UR-S3|UR-S4|
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
RQF-L1| | | | |
RQF-M1|
RQF-P1|
RQF-S1| | | | | | | | | | | | | X |
RQNF-L1|
RQNF-L2| | | 
RQNF-L3|
RQNF-L4|
RQNF-M1|
RQNF-M2|
RQNF-M3|
RQNF-M4|
RQNF-P1|
RQNF-P2|
RQNF-P3|
RQNF-P4|
RQNF-S1| | | | | | | | | | | | | |
RQNF-S2| | | | | | | | | | | | | | |
RQNF-S3| | | | | | | | | | | | | | |  | 
RQNF-S4| | | | | | | | | | | | | | | | |