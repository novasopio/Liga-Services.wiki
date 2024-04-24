# **AFAZERES DE CADA UM** 
* Listar os Requisitos de Usuário no formato de História de Usuários (User Stories) - **4 por integrante da equipe**, mínimo de 15. Priorizar os requisitos seguindo o padrão de MoSCoW. 
* Detalhar requisitos funcionais (**1 por integrante da equipe**, mínimo de 5), apresentando Função, Descrição, Entradas, Origem, Saídas, Destino, Ação, Pré-condição, Pós-condição, Efeitos Colaterais.
* Detalhar requisitos não-funcionais (**4 por integrante da equipe**, mínimo de 15), classificando-os de acordo com as características da norma ISO/IEC 25010.
* Faça a matriz de rastreabilidade entre as Histórias de Usuário e os Requisitos de Sistema
* **Listar as coisas nesse padrão e em ordem alfabética, conforme seu nome colocar sua inicial Ex: UR-S1, RQF-S1, RQNF-S1**  

# Requisitos

## Histórias de usuário (EX: UR-L1) **OBS: por exemplo não é necessário ter um em cada tópico, podem ter dois ou mais de cada pessoa**

### Deve ter

> UR-L1 Como usuário solicitante, quero buscar serviços por categoria de prestadores, para que fique mais fácil de encontrar um prestador de serviços específico.
> 
> 
> UR-S1 Como cliente em potencial, quero um registro de usuário para minha segurança. 

> UR-S2 Como prestador de serviço, eu quero um sistema de mensagens diretas entre cliente e técnico. 

### Deveria 

> UR-L2 Como prestador de serviço, quero receber notificações de novas solicitações de serviço, para que eu possa responder o mais rápido possível.
> 
> 
> 
> UR-S3 Como cliente em potencial, gostaria de informações detalhadas sobre o prestador de serviços, para avaliar a confiabilidade do mesmo. 

### Poderia ter 

> UR-L3 Como usuário visitante, quero fotos de serviços já feitos, para que eu possa pré-avaliar a qualidade de serviço feita pelos prestadores da plataforma.
>
> 
> UR-S4 Como cliente, gostaria de serviços de sustentabilidade, onde eu possa contratar métodos de trabalho ambientalmente conscientes e produtos ecológicos. 

### Teria 

> UR-L4 Como usuário, quero classificação de estrelas dos prestadores de serviço, para escolher se quero ou não contratar seu trabalho.
> 
> 
> 

## Requisitos do sistema

### Requisitos funcionais

**RQF-L1**| Sincronização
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

**RQF-S1**| Sincronização
-----------|--------------
Função| Encontrar e agendar uma variedade de serviços domésticos.
Descrição| Este aplicativo é uma plataforma que conecta clientes ao técnico de serviços domésticos, oferecendo agendamento flexível, comunicação direta e avaliações transparentes.
Entradas| Dados do cliente, Preferências de serviço, Disponibilidade do prestador de serviço, Dados do prestador de serviço.
Origem| Leitura dos dados fornecida no cadastro inicial. 
Saídas| Recomendações de serviços, Agendamento de serviços, Comunicação entre cliente e prestador de serviço, Pagamento automatizado, Feedback e Avaliações, Atualizações de perfil de ambos. 
Destino| Banco de dados, Chat de conversa entre os indivíduos, Recibo para o cliente.
Ação| Tendo como entrada os dados de identificação do cliente e do técnico de serviço, são solicitados o serviço adequado (de forma agendada ou urgente); os dados do serviço são armazenados no banco de dados; assim sendo capaz de executar os serviços com qualidade, processar os pagamentos de forma segura e automática, coletar feedbacks para melhoria contínua, garantir uma experiência satisfatória para todos os envolvidos, e é emitido um recibo para o cliente. 
Pré-condição| Dispositivo compatível, Cadastro de usuário.
Pós-condição| Serviço concluído, Pagamento processado, Feedback e Registro de dados.
Efeitos colaterais| Exclusão digital.

### Requisitos Não Funcionais (EX:RQNF-P1) 

> RQNF-L1 O software deve funcionar perfeitamente em diferentes telas (desktop HD, FULL HD, QUAD HD, 4K, etc). [Portabilidade]

> RQNF-L2 Deve lidar eficientemente com um grande volume de usuários. [Desempenho] 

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
RQF-L1| 
RQF-M1|
RQF-P1|
RQF-S1| | | | | | | | | | | | | X | X | X | X | 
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