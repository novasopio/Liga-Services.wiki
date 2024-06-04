
# Requisitos

## Histórias de usuário

### **Must Have**

> UR-L1 Como usuário solicitante, quero buscar trabalhadores por categoria de serviços, para facilitar o encontro de um prestador de serviços específico.

> UR-L2 Como prestador de serviço, quero registrar a conclusão do serviço no aplicativo, para trazer observações relevantes sobre o trabalho realizado.

> UR-P1 Como prestador de serviço, gostaria de ter a capacidade de fazer contrapropostas de valores e horários, para garantir flexibilidade tanto para o provedor quanto para o cliente.

> UR-P2 Como cliente, quero recomendações de serviços com base no meu perfil para economizar tempo.

> UR-P3 Como cliente, quero um categoria de serviço urgentes para uma necessidade imediata de assistência.

> UR-S1 Como cliente, quero agendar um serviço com data e hora específica, para que seja conveniente com meus horários. 

> UR-S2 Como usuário, quero ser notificado sobre a conclusão do serviço para que eu possa efetuar o restante do pagamento. 

> UR-S3 Como prestador de serviços, quero aceitar ou recusar o serviço solicitado, para controlar minha carga de trabalho diária. 

> UR-L8 Como usuário, quero criar um perfil com informações pessoais, habilidades e experiência para que eu possa oferecer meus serviços de forma mais eficiente. 

> UR-P8 Como cliente, desejo criar um perfil com minhas preferências de serviço, para contratar os mesmos de forma mais eficiente e personalizada.


### **Should Have**

> UR-L3 Como prestador de serviço, desejo receber adiantamento da remuneração do serviço solicitado para garantir que não serei prejudicado por falta de pagamento.

> UR-L4 Como prestador de serviço, quero um chat de conversas para que eu possa informar atualizações sobre o progresso do serviço. 

> UR-P4 Como prestador de serviço, gostaria de ter a funcionalidade de mapas integrada ao aplicativo, para facilitar o deslocamento até os clientes.

> UR-S4 Como cliente, quero reembolso de 30% do pagamento caso o serviço seja mal executado, para assegurar a qualidade dos serviços prestados.

> UR-S5 Como cliente, quero realizar um feedback do serviço realizado, para contribuir com o crescimento do aplicativo. 

> UR-S6 Como usuário, quero um comprovante de pagamento para que eu possua um registro das transações realizadas.

### **Could Have**

> UR-L5 Como usuário visitante, quero fotos de serviços já feitos, para pré-avaliar a qualidade de serviço feita pelos prestadores da plataforma.

> UR-L6 Como usuário, quero classificação por estrelas dos prestadores de serviço, para escolher se quero contratar seu trabalho.

> UR-P5 Como prestador de serviço, quero um calendário inteligente, para que sugira horários disponíveis com base na minha agenda e preferências.

> UR-S7 Como usuário, quero opções de controle por voz, para auxiliar pessoas com deficiências motoras ou visuais.

> UR-S8 Como cliente, quero uma notificação de conclusão do serviço com fotos, para realizar um feedback de satisfação no aplicativo. 

### **Would Have**

> UR-L7 Como usuário, quero um programa de fidelidade no aplicativo, para receber descontos em futuras contratações.

> UR-P6 Como cliente, quero adicionar meus prestadores de serviço favoritos em uma lista no site, para simplificar futuras contratações.

> UR-P7 Como prestador de serviços, desejo ter acesso a tutoriais em vídeo de capacitação profissional, para aprimorar minhas habilidades. 

> UR-S9 Como cliente em potencial, gostaria de prestadores de serviços que adotam práticas ecológicas, para evitar o contato com substâncias tóxicas e poluentes.


## Requisitos do sistema

### Requisitos funcionais

**RQF-L1**| Parte do pagamento (30%)
-----------|--------------
Função| Adiantar parte do pagamento do serviço ao trabalhador.
Descrição| Para dar início ao serviço, o aplicativo cobra do cliente um adiantamento de parte do pagamento.
Entradas| Solicitação do serviço aceita.
Origem| Agendamento de serviço.
Saídas| Pagamento; recibo; liberação do serviço.
Destino| O pagamento é armazenado no banco de dados até a finalização do serviço; o cliente recebe um recibo; o profissional é notificado da conclusão do pagamento. 
Ação| Após o pedido do serviço, o prestador aceita o trabalho e o sistema procede uma cobrança parcial ao cliente. Após o pagamento ser efetuado, registrado e armazenado no banco de dados, é enviado imediatamente um recibo ao profissional. Em seguida, o prestador é notificado da transação e está apto a começar o trabalho.
Pré-condição| Agendar um serviços.
Pós-condição| Serviço realizado.
Efeitos colaterais| Aplicativo indisponível ao contratante no momento do pagamento.

**RQF-L2**| Reembolso de 30% do valor acordado
-----------|--------------
Função| Devolver o valor pago para o cliente
Descrição| O aplicativo devolve o dinheiro pago para o solicitante em caso de comprovação de serviço mal feito.
Entradas| Serviço concluído.
Origem| Solicitação do serviço.
Saídas| Solicitação de estorno do valor pago no adiantamento.
Destino| Banco de dados do sistema; Conta bancária do cliente. 
Ação| Após a conclusão do serviço, se o cliente não estiver satisfeito com o serviço ele poderá abrir uma reclamação, sendo necessário enviar fotos e vídeos para comprovar sua insatisfação. O prestador de serviço é informado desde o início dessas condições. Após a verificação, o estorno será liberado. 
Pré-condição| Conclusão do serviço.
Pós-condição| Reembolso emitido para o cliente.
Efeitos colaterais| O processo de aprovação do estorno pode demorar de 1 a 2 dias úteis.

**RQF-L3**| Executar serviço solicitado
-----------|--------------
Função| Executar um serviço solicitado pelo cliente.
Descrição| O prestador de serviço irá executar um serviço solicitado pelo cliente conforme os detalhes especificados na solicitação. 
Entradas| Notificação de serviço solicitado, detalhes do serviço, localização do cliente, data e hora agendadas, ferramentas e materiais necessários.
Origem| Sistema de notificação do aplicativo, cliente, agenda do prestador de serviço.
Saídas| Confirmação de serviço iniciado, atualização de status do serviço, notificação de serviço concluído, feedback do cliente.
Destino| Banco de dados do sistema, interface do aplicativo para o cliente e prestador de serviço, sistema de feedback.
Ação| O prestador de serviço recebe a notificação do serviço solicitado, verifica os detalhes do serviço e se prepara com as ferramentas e materiais necessários, vai até a localização do cliente na data e hora agendadas para executa o serviço. Atualiza o status no sistema para "em andamento" e após concluir o serviço, muda o status para "concluído" e solicita o feedback do cliente.
Pré-condição| O cliente deve ter solicitado um serviço.
Pós-condição| O serviço será marcado como concluído no sistema, notificado da conclusão e o feedback do cliente.
Efeitos colaterais| Atrasos na execução do serviço, falhas na comunicação e tempo de execução do serviço.


**RQF-P1**| Confirmação de solicitação de serviço
-----------|--------------
Função| Aceitar o serviço requisitado.
Descrição| Esta função permite ao prestador de serviço analise e aceita uma solicitação de serviço recebida através do aplicativo.
Entradas| Solicitação de serviço recebida.
Origem| Pedido de serviço agendado ou urgente.
Saídas| Solicitação de serviço aceita.
Destino| SMS de confirmação de serviço ao cliente; Status do pedido atualizado.
Ação| Após receber uma solicitação de serviço, o prestador analisa os detalhes e decide aceitar através do aplicativo. Após a confirmação, o sistema registra a confirmação, envia um SMS e uma notificação ao cliente, atualizando o status da solicitação. Esses passos garantem uma resposta rápida e clara ao cliente.
Pré-condição| Solicitação de serviço emitida. 
Pós-condição| O prestador entra em contato com o cliente para esclarecer quaisquer dúvidas ou requisitos adicionais.
Efeitos colaterais| 

**RQF-P2**| Dispensar solicitação de serviço
-----------|--------------
Função|  Recusar um serviço requisitado.
Descrição| Esta função permite ao prestador de serviço analise e dispense uma solicitação de serviço recebida através do aplicativo.
Entradas| Solicitação de serviço recebida.
Origem| Pedido de serviço agendado ou urgente.
Saídas| Solicitação de serviço foi recusada.
Destino| SMS de dispensa de serviço ao cliente; Status do pedido atualizado.
Ação| Após receber uma solicitação de serviço, o prestador analisa os detalhes e decide negar através do aplicativo. Após o pedido de serviço ser recusado, o sistema registra a dispensa, envia um SMS e uma notificação ao cliente, atualizando o status da solicitação. Esses passos garantem uma resposta rápida e clara ao cliente.
Pré-condição| Solicitação de serviço emitida. 
Pós-condição| O cliente retorna para procurar outro prestador de serviço disponível.
Efeitos colaterais| Falta de confiabilidade por parte do prestador de serviço. 

**RQF-P3**| Recomendações de serviços
-----------|--------------
Função| Recomendar serviços gerais.
Descrição| Recomendar um serviço conforme a preferência do cliente.
Entradas| Preferências do cliente, histórico de serviços solicitados anteriormente, localização atual.
Origem| Banco de dados do sistema e perfil do cliente.
Saídas| Lista de serviços recomendados.
Destino| Interface do aplicativo para o cliente e notificações para o cliente.
Ação| O sistema analisa as preferências e o histórico do cliente para gerar uma lista de serviços recomendados. Essas recomendações são enviadas para a interface do aplicativo do cliente e notificação.
Pré-condição| O cliente deve ter um perfil no aplicativo.
Pós-condição| O cliente recebe uma lista de serviços recomendados.
Efeitos colaterais| As recomendações podem não ser precisas se os dados do cliente estiverem incompletos.


**RQF-S1**| Serviço programado
-----------|--------------
Função| Agendar um serviço com data e hora específica.
Descrição| Reserva um horário, data, local e os detalhes do serviço a ser prestado. 
Entradas| Informações de cadastro inicial do cliente.
Origem| Armazém de dados do sistema de cadastro do cliente. 
Saídas| As opções mais relevantes de serviço são propostas ao cliente.
Destino| SMS do pedido de serviço enviado ao trabalhador solicitado. 
Ação| Com os dados do cliente do sistema de cadastro, o cliente especifica o serviço desejado. Com base nessas informações o sistema apresenta opções relevantes ao cliente, o qual faz a seleção do trabalhador. Então, uma solicitação é criada, detalhando a data, hora, local e especificações do serviço. Assim, um SMS é enviado ao prestador de serviço designado, informando sobre o pedido e permitindo que se prepare para atender à solicitação do cliente.
Pré-condição| Cadastro inicial do cliente.
Pós-condição| Confirmação de agendamento de serviço.
Efeitos colaterais| 


**RQF-S2**| Serviço urgente
-----------|--------------
Função| Solicitar um serviço urgente.
Descrição| Agendar um serviço de necessidade imediata de assistência ou realização de uma tarefa que não pode esperar.
Entradas| Solicitação de um serviço personalizado.
Origem| Armazém Função| Solicitar um serviço urgente.
Descrição| Agendar um serviço de necessidade imediata de assistência ou realização de uma tarefa que não pode esperar.
Entradas| Solicitação de um serviço personalizado.
Origem| Armazém de dados do sistema de cadastro do cliente; Filtros e categorias de serviço. 
Saídas| Disponibilidade dos serviços mencionados em tempo real. 
Destino| SMS imediato do pedido de serviço enviado ao trabalhador solicitado. 
Ação| Após receber a solicitação de um serviço urgente, o sistema deve verificar a disponibilidade em tempo real dos trabalhadores cadastrados que possuem as habilidades necessárias para realizar o serviço solicitado. Assim, identificado o trabalhador mais adequado, o sistema deve enviar imediatamente um SMS direto para o trabalhador, minimizando o tempo de espera do cliente e garantindo uma resposta rápida, contendo os detalhes do pedido de serviço.
Pré-condição| Cadastro inicial do cliente
Pós-condição| Confirmação de agendamento de serviço; SMS diretamente para o trabalhador.
Efeitos colaterais| Aumento de custo do serviço.

**RQF-S3**| Avaliação e feedback
-----------|--------------
Função| Coletar dados dos serviços prestados. 
Descrição| Melhorar, aprimorar e estimular a qualidade do serviços.
Entradas| Comentários; Classificação por estrelas.
Origem| Clientes.
Saídas| Relatório de desempenho. 
Destino| Prestador do serviço.
Ação| O sistema recebe os comentários e classificações dos clientes, processa esses dados para criar um relatório de desempenho, incluindo análises quantitativas e seleção de comentários. Esse relatório é encaminhado ao prestador do serviço correspondente. Essa ação fornece aos prestadores de serviço informações sobre seu desempenho e feedbacks dos clientes, permitindo que identifiquem áreas de melhoria.
Pré-condição| Notificação de conclusão do serviço.
Pós-condição| O pagamento é enviado ao trabalhador. 
Efeitos colaterais| Feedbacks negativos podem prejudicar a reputação dos prestadores de serviço.

**RQF-S4**| Cadastro do cliente
-----------|--------------
Função| Cadastrar o cliente no aplicativo.  
Descrição| O cliente solicita ao administrador criar uma nova conta no aplicativo.
Entradas| Nome, e-mail, senha, endereço, telefone, informações do imóvel. 
Origem| Cliente.
Saídas| Confirmação de cadastro, mensagem de boas-vindas.
Destino| Banco de dados do sistema.
Ação| O administrador coleta os dados fornecidos pelo cliente, verifica a completude e a correção das informações, e submete esses dados ao sistema para a criação da conta. Em seguida, o sistema valida e armazena as informações, confirmando o cadastro ao cliente. 
Pré-condição| O cliente deve fornecer todas as informações obrigatórias.
Pós-condição| O cliente terá uma conta ativa no sistema.
Efeitos colaterais| Nenhum.

**RQF-S5**| Cadastro do prestador de serviço
-----------|--------------
Função| Cadastrar o prestador de serviço no aplicativo. 
Descrição| O prestador de serviço solicita ao administrador a criação de uma nova conta no aplicativo, fornecendo suas especialidades e informações pessoais.
Entradas| Nome, e-mail, senha, endereço, telefone, experiência profissional e certificações. 
Origem| Prestador de serviço.
Saídas| Confirmação de cadastro.
Destino|  Banco de dados do sistema.
Ação| O administrador coleta os dados fornecidos pelo prestador de serviço, verifica a completude e a correção das informações, e submete esses dados ao sistema para a criação da conta. Em seguida, o sistema valida e armazena as informações, confirmando o cadastro ao prestador de serviço.
Pré-condição| O prestador de serviço deve fornecer todas as informações obrigatórias.
Pós-condição| O prestador de serviço terá uma conta ativa no sistema e poderá oferecer seus serviços; os seus dados estarão armazenados no banco de dados.      
Efeitos colaterais| Nenhum.

### Requisitos Não Funcionais

> RQNF-L1 O software deve ser compatível com todas as telas de smartphones e notbooks de 2016 para frente. [Portabilidade]

> RQNF-L2 O aplicativo deve suportar cerca 100.000 usuários simultaneamente. [Desempenho] 

> RQNF-L3 A solicitação de serviço será cancelada após 1 hora sem pagamento. [Confiabilidade] 

> RQNF-L4 O aplicativo não pode ultrapassar o tamanho de 400MB. [Desempenho] 

> RQNF-L5 Em caso de falha no sistema, o aplicativo deve recarregar em até 15s. [Desempenho]

> RQNF-P1 O sistema deve ser capaz de gerar comprovantes de pagamento de forma automática. [Confiabilidade] 

> RQNF-P2 O pagamento deve ser processado em até 2 minuto. [Desempenho]

> RQNF-P3 A transações financeiras realizadas pelo aplicativo devem ser criptografadas. [Segurança]

> RQNF-P4 O sistema deve ser capaz de processar e carregar fotos com resolução de pelo menos 12 megapixels. [Eficiência]

> RQNF-P5 O aplicativo deve conter um sistema de backup e recuperação de dados seguro. [Segurança]

> RQNF-S1 Deve ser compatível em iOS e Android. [Portabilidade]

> RQNF-S2 O software deve suportar idiomas como o Português, Inglês, Espanhol. [Usabilidade]

> RQNF-S3 O app deve garantir a segurança dos dados do usuário com criptografia, autenticação e autorização. [Segurança]

> RQNF-S4 O sistema deve ser capaz de recomendar serviços em até de 15 segundos. [Desempenho]

> RQNF-S5 O aplicativo deve conter comando de voz. [Usabilidade]

> RQNF-S6 O sistema precisa oferecer a opção de verificação em duas etapas durante o processo de pagamento. [Segurança]


## Matriz de Rastreabilidade 

|     |UR-L1|UR-L2|UR-L3|UR-L4|UR-L5|UR-L6|UR-L7|UR-L8|UR-P1|UR-P2|UR-P3|UR-P4|UR-P5|UR-P6|UR-P7|UR-P8|UR-S1|UR-S2|UR-S3|UR-S4|UR-S5|UR-S6|UR-S7|UR-S8|UR-S9|
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
RQF-L1| | | X | 
RQF-L2| | | | | | | | | | | | | | | | | | X |
RQF-L3||||||||||||||||||| X |
RQF-P1| | | | | | | | | | | | | | | | | X |
RQF-P2| | | | | | | | | | | | | | | | | X |
RQF-P3| X ||||||||| X| 
RQF-S1| | | | | | | | | | | | | | | X |
RQF-S2| | | | | | | | | | X |
RQF-S3| | | | | | | | | | | | | | | | | | | X |
RQF-S4|||||||||||||||| X |
RQF-S5|||||||| X | 
RQNF-L1| | | | | X | |||||X|||||||||||X|
RQNF-L2| | X| | X| | | | | | | | | | | | | X |
RQNF-L3| | | | | | | | | | | | | | | | | | | | X |
RQNF-L4| | | | | X | | | | | | | | | | X |
RQNF-L5| X ||||||||||X|
RQNF-P1| | | X | | | | | | | | | | | | | X | | | | X |
RQNF-P2| | | X | | | | | | | | | | | | | X | | | | X |
RQNF-P3| | | X | | | | | | | | | | | | | X | | | | X |
RQNF-P4| | | | | X |||||||||||||||||X|
RQNF-P5| | | | X ||||X|
RQNF-S1| | | | | X | 
RQNF-S2| | | | X | |||||||||X|||||||X|
RQNF-S3| | | | X |
RQNF-S4| | | | | | | | | X |
RQNF-S5| | | | | | | | | | | | | | | | | | | | | X |
RQNF-S6| | | | | | | | | | | | | | | | X | | | | X |