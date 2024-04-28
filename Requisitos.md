# **AFAZERES DE CADA UM** 
* Listar os Requisitos de Usuário no formato de História de Usuários (User Stories) - **4 por integrante da equipe**, mínimo de 15. Priorizar os requisitos seguindo o padrão de MoSCoW. 
* Detalhar requisitos funcionais (**1 por integrante da equipe**, mínimo de 5), apresentando Função, Descrição, Entradas, Origem, Saídas, Destino, Ação, Pré-condição, Pós-condição, Efeitos Colaterais.
* Detalhar requisitos não-funcionais (**4 por integrante da equipe**, mínimo de 15), classificando-os de acordo com as características da norma ISO/IEC 25010.
* Faça a matriz de rastreabilidade entre as Histórias de Usuário e os Requisitos de Sistema
* **Listar as coisas nesse padrão e em ordem alfabética, conforme seu nome colocar sua inicial Ex: UR-S1, RQF-S1, RQNF-S1**  

# Requisitos

## Histórias de usuário (EX: UR-L1) **OBS: por exemplo não é necessário ter um em cada tópico, podem ter dois ou mais de cada pessoa**

### Must Have

> UR-L1 Como usuário solicitante, quero buscar serviços por categoria de prestadores, para que fique mais fácil de encontrar um prestador de serviços específico.
> 
> UR-S1 Como usuário, desejo prestadores de serviço. 

> UR-S2 Como prestador de serviço, eu quero um sistema de mensagens diretas entre cliente e técnico. 

### Should Have

> UR-L2 Como usuário visitante, quero fotos de serviços já feitos, para que eu possa pré-avaliar a qualidade de serviço feita pelos prestadores da plataforma.
> 
> 
> 
> UR-S3 Como cliente em potencial, gostaria de informações detalhadas sobre o prestador de serviços, para avaliar a confiabilidade do mesmo. 

### Could Have

> UR-L3 Como usuário visitante, quero fotos de serviços já feitos, para que eu possa pré-avaliar a qualidade de serviço feita pelos prestadores da plataforma.
> UR-L4 Como prestador, quero receber parte do pagamento do serviço solicitado, para me assegurar de que não vou tomar calote.
> 
> UR-S4 Como cliente, gostaria de serviços de sustentabilidade, onde eu possa contratar métodos de trabalho ambientalmente conscientes e produtos ecológicos. 

### Would Have

> UR-L5 Como usuário, quero classificação de estrelas dos prestadores de serviço, para escolher se quero ou não contratar seu trabalho.
> 
> 
> 

## Requisitos do sistema

### Requisitos funcionais

**RQF-L1**| Parte do pagamento adiantado
-----------|--------------
Função| Adiantar parte do pagamento do serviço ao prestador.
Descrição| Para dar início ao serviço, o site/app cobra do solicitante um adiantamento de parte do pagamento; O prestador se assegura de calote.
Entradas| Solicitação do serviço; Cobrança.
Origem| Checagem de cliente; checagem de prestador; checagem de serviço.
Saídas| Pagamento; recibo; liberação do serviço.
Destino| Pagamento assegurado no banco de dados até a finalização do serviço; recibo para o solicitante; aviso de pagamento concluído ao prestador.
Ação| É feita a solicitação do serviço; o prestador dá o aceite; o sistema faz a cobrança de parte do pagamento ao solicitante; é feito o pagamento que é guardado em um banco de dados; é enviado um recibo para o solicitante; o prestador é notificado.
Requer| Prestador aceitar a solicitação.
Pré-condição| Fazer a solicitação na área "Agendar Serviços".
Pós-condição| 
Efeitos colaterais| 


**RQF-M1**| Sincronização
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


**RQF-P1**| Sincronização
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

**RQF-S1**| Página inicial 
-----------|--------------
Função| Encontrar e agendar uma variedade de serviços domésticos.
Descrição| Fornecer uma visão geral das principais funcionalidades e serviços disponíveis.
Entradas| Personalização com base nas preferências do usuário.
Origem| Leitura dos dados fornecida no cadastro inicial. 
Saídas| Recomendações de serviços desejados.
Destino| Banco de dados do software.
Ação| Tendo como entrada os dados de preferências de serviço do cliente são solicitados o serviço adequado (de forma agendada ou urgente); os dados do serviço são armazenados no banco de dados; assim sendo capaz de executar os serviços com qualidade. 
Pré-condição| Dispositivo compatível, Cadastro de usuário.
Pós-condição| Serviço concluído e Registro de dados.
Efeitos colaterais| 

### Requisitos Não Funcionais (EX:RQNF-P1) 

> RQNF-L1 O software deve ser compatível com todas as telas de 2012 para frente. [Portabilidade]

> RQNF-L2 Deve lidar com um grande volume de usuários. [Desempenho] 

> RQNF-L3 

> RQNF-L4 

> RQNF-M1 O software deve suportar múltiplos idiomas. [Usabilidade]

> RQNF-M2

> RQNF-M3

> RQNF-M4

> RQNF-P1 Deve ser compatível em iOS e Android. [Portabilidade]

> RQNF-P2

> RQNF-P3

> RQNF-P4

> RQNF-S1 O sistema deve garantir a privacidade e segurança dos dados do usuário durante o processo de registro. [Segurança] 

> RQNF-S2 O aplicativo deve conter a criptografia das mensagens. [Segurança] 

> RQNF-S3 O sistema deve apresentar informações detalhadas sobre o prestador de serviços de forma clara. [Usabilidade]

> RQNF-S4 O sistema deve ser capaz de integrar fornecedores que adotem práticas sustentáveis. [Ambientais]

## Matriz de Rastreabilidade 

|     |UR-L1|UR-L2|UR-L3|UR-L4|UR-M1|UR-M2|UR-M3|UR-M4|UR-P1|UR-P2|UR-P3|UR-P4|UR-S1|UR-S2|UR-S3|UR-S4|
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
RQF-L1| | | | X |
RQF-M1|
RQF-P1|
RQF-S1| | | | | | | | | | | | | X |
RQNF-L1|
RQNF-L2| | X | 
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
RQNF-S1| | | | | | | | | | | | | X |
RQNF-S2| | | | | | | | | | | | | | X |
RQNF-S3| | | | | | | | | | | | | | | X | 
RQNF-S4| | | | | | | | | | | | | | | | X |