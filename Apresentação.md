## História de usuário 

### Deve ter 
> UR-S1 Como usuário, desejo uma página inicial que me permita encontrar serviços desejados ou recomendações personalizadas.

> UR-S2 Como prestador de serviço, quero um sistema de mensagens diretas entre cliente e técnico.

### Deveria 

> UR-S3 Como cliente em potencial, gostaria de informações fornecidas sobre o prestador de serviços, para avaliar a confiabilidade do mesmo.

### Poderia ter 

> UR-S4 Como cliente, gostaria de serviços de sustentabilidade, onde eu possa contratar métodos de trabalho ambientalmente conscientes e produtos ecológicos.

## Requisitos de sistema 

### Requisitos funcionais 

**RQF-S1**| Página inicial 
-----------|--------------
Função| Encontrar e agendar uma variedade de serviços domésticos.
Descrição| Fornecer uma visão geral das principais funcionalidades e serviços disponíveis.
Entradas| Personalização com base nas preferências do usuário, Preferências de serviço.
Origem| Leitura dos dados fornecida no cadastro inicial
Saídas| Recomendações de serviços, Agendamento de serviços, Comunicação entre cliente e prestador de serviço.
Destino| Banco de dados do software, Chat de conversa entra cliente e profissional.
Ação| Tendo como entrada os dados de identificação do cliente e do técnico de serviço, são solicitados o serviço adequado (de forma agendada ou urgente); os dados do serviço são armazenados no banco de dados; assim sendo capaz de executar os serviços com qualidade. 
Pré-condição| Dispositivo compatível, Cadastro de usuário.
Pós-condição| Serviço concluído e Registro de dados.
Efeitos colaterais| 


### Requisitos Não Funcionais

> RQNF-S1 O sistema deve garantir a privacidade e segurança dos dados do usuário durante o processo de registro. [Segurança] 

> RQNF-S2 O aplicativo deve conter a criptografia das mensagens. [Segurança] 

> RQNF-S3 O sistema deve apresentar informações detalhadas sobre o prestador de serviços de forma clara. [Usabilidade]

> RQNF-S4 O sistema deve ser capaz de integrar fornecedores que adotem práticas sustentáveis. [Ambientais]


## Matriz de Rastreabilidade 

|     |UR-S1|UR-S2|UR-S3|UR-S4|
|-----|-----|-----|-----|-----|
RQF-S1| X | | 
RQNF-S1| X |
RQNF-S2| | X |
RQNF-S3| | | X | 
RQNF-S4| | | | X |
