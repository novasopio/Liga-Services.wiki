## Requisitos de usuário 

### Must Have
> UR-S1 Como usuário, desejo uma página inicial que me permita encontrar serviços desejados ou recomendações personalizadas.

> UR-S2 Como prestador de serviço, quero um sistema de mensagens diretas entre cliente e técnico.

### Should Have

> UR-L3 Como usuário visitante, quero fotos de serviços já feitos, para que eu possa pré-avaliar a qualidade de serviço feita pelos prestadores da plataforma

### Could Have

> UR-L3 Como usuário visitante, quero fotos de serviços já feitos, para que eu possa pré-avaliar a qualidade de serviço feita pelos prestadores da plataforma.

## Requisitos de sistema 

### Requisitos funcionais 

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
Pós-condição| Serviço encontrado e agendado.
Efeitos colaterais| Site em manutenção.


### Requisitos Não Funcionais

> RQNF-L2 Deve lidar eficientemente com um grande volume de usuários. [Desempenho]

> RQNF-S2 O aplicativo deve conter a criptografia das mensagens. [Segurança] 

> RQNF-L1 O software deve funcionar perfeitamente em diferentes telas (desktop HD, FULL HD, QUAD HD, 4K, etc). [Portabilidade]

> RQNF-P1 Deve ser compatível em iOS e Android. [Portabilidade]

## Matriz de Rastreabilidade 

|     |UR-S1|UR-S2|UR-L3|UR-S4|
|-----|-----|-----|-----|-----|
RQF-S1| X | | 
RQNF-L2| |
RQNF-S2| | X |
RQNF-L1| | | | 
RQNF-P1| X | 
