
![Casos de uso2 0  drawio](https://github.com/novasopio/Laces-General-Services/assets/163161334/cf278558-9a75-411e-bb3c-deff896aea9c)


# Descrição dos casos de uso

## UC01 - Cadastro do cliente

|Campo| Descrição|
|---|---|
| Requisitos Relacionados | RQF-S4| 
| Descrição Detalhada     | O cliente solicita ao administrador criar uma nova conta no aplicativo. |
| Pré-Condições           | Verificação da identidade do cliente.|
| Pós-Condição de Sucesso | Uma nova conta é criada para o cliente. |
| Pós-Condição de Falha   | O pedido para uma nova conta é rejeitado. |
| Atores Principais       | Cliente. |
| Atores Secundários      | Nenhum. |
| Gatilho                 | O Cliente solicita ao sistema para criar um nova conta no aplicativo.|
| Casos Incluídos         | UC02- Preferências de serviços gerais, UC03- Informações do imóvel e UC04- Verificação de identidade|


### **Fluxo Principal**

| Passo | Ação |
|---|---|
| 1 | O cliente solicita ao sistema para criar uma nova conta no aplicativo. |
| 2 | O cliente insere suas credências inicias. |
| 3 `inclui`: UC04- Verificação de identidade| Um e-mail de verificação é enviado ao cliente.  |
| 4 `inclui`: UC02- Preferências de serviços gerais | O cliente informa suas preferências de serviços.
| 5 `inclui`: UC03- Informações do imóvel| Informações de seu imóvel -quartos, banheiro, varanda, etc. |
| 6 | Uma nova conta é criada.|
| 7 | Os dados do cliente são armazenados no Banco de Dados de Credenciais.|

### **Fluxo Alternativo**

| Passo | Ação |
|---|---|
| 3.1 | A verificação de identidade não é confirmada.|
| 3.2 | Uma nova conta no aplicativo não é criada.|
| 4.1 | O cliente não informa suas preferências.| 
| 5.1 | O cliente não fornece detalhes do seu imóvel.|


## UC14- Executar serviço solicitado

|Campo| Descrição|
|---|---|
| Requisitos Relacionados |RQF-L3|
| Descrição Detalhada     | O prestador de serviço irá executar um serviço solicitado pelo cliente conforme os detalhes especificados na solicitação. |
| Pré-Condições           | Prestador de serviço aceitar o pedido solicitado. |
| Pós-Condição de Sucesso | Serviço concluído. |
| Pós-Condição de Falha   | Serviço atrasado ou mal executado. |
| Atores Principais       | Prestador de serviços. |
| Atores Secundários      | Cliente. |
| Gatilho                 | Cliente solicitar um serviço. |
| Casos Incluídos         | UC15-Conclusão de serviço e UC12- Agendar serviço.|

**Fluxo Principal**

| Passo | Ação |
|---|---| 
| 1 `estende`: UC12- Agendar serviço| O cliente solicita um serviço ao aplicativo.|
| 2 | O aplicativo busca os trabalhadores disponíveis.|
| 3 | O aplicativo recomenda o trabalhador. |
| 4 | O envia uma mensagem para o prestador de serviço.|
| 5 | O prestador de serviço aceita o pedido.|
| 6 | O trabalhador realiza o serviço na data e hora acordada. |
| 7  `inclui`: UC15-Conclusão de serviço | O trabalhador conclui o serviço e realiza uma avaliação no aplicativo| 

**Fluxo Alternativo**

| Passo | Ação |
|---|---|
| 3.1 | O cliente não aceita os trabalhadores recomendados. |
| 3.2 | Cliente retorna para escolher um prestador de serviço de sua preferência. |
| 5.1 | O prestador de serviço recusa o pedido solicitado. |
| 5.2 | O cliente retorna a buscar por outro prestador de serviço.|  
| 6.1 | O trabalhador atrasa na execução do serviço.  |
| 6.2 | O cliente fornecer uma avaliação negativa par ao aplicativo. |



## UC06- Serviço agendado 

|Campo| Descrição|
|---|---|
| Requisitos Relacionados | RQF-S1 |
| Descrição Detalhada     | Reserva um horário, data, local e os detalhes do serviço a ser prestado. |
| Pré-Condições           | Cliente solicita "Serviço Agendado" ao sistema que verifica disponibilidade dos serviços em tempo real. |
| Pós-Condição de Sucesso | É feita cobrança de sinal de 40% do valor do serviço agendado. |
| Pós-Condição de Falha   | Reembolso. |
| Atores Principais       | Cliente. |
| Atores Secundários      | Prestador de Serviço. |
| Gatilho                 | Cliente solicitar serviço agendado. |
| Casos Incluídos         | UC05-Recomendaçoes de serviço e UC12-Agendar serviço. |

**Fluxo Principal**
_O local para descrever cada um dos passos importantes na execução normal de um caso de uso._

| Passo | Ação |
|---|---|
| 1: UC12- Agenda serviço | O cliente solicita um serviço agendado. |
| 2: UC05- Recomendações de serviços | O sistema recomenda prestadores de serviço conforme disponibilidade e recomendações. |
| 3 | Cliente seleciona prestador e agenda data e horário. |
| 4 `estende`: UC11- Pagamento adiantado (40%) | É feita cobrança de 40% do pagamento adiantado ao cliente. |
| 5 | Pagamento adiantado é realizado. |
| 6 | Sistema notifica prestador referente ao pagamento adiantado. |
| 7 | O prestador vai até o local para realização do serviço. |
| 8 | O serviço é realizado com sucesso. |

**Fluxo Alternativo**
_Uma descrição de quaisquer passos alternativos aos descritos no Fluxo Principal._

| Passo | Ação |
|---|---|
| 5.1 | Cliente não realiza pagamento adiantado. |
| 5.2 | A solicitação de serviço é cancelada. |
| 6.1 | Prestador é notificado sobre cancelamento por falta de pagamento do adiantamento. |
| 7.1 | O prestador não vai até o local do serviço. |
| 7.2 | O sinal de pagamento é reembolsado ao cliente. |

## UC07 -Serviço Urgente

|Campo| Descrição|
|---|---|
| Requisitos Relacionados | RQF-S2 |
| Descrição Detalhada     | Agendar um serviço de necessidade imediata de assistência ou realização de uma tarefa que não pode esperar. |
| Pré-Condições           | O cliente deve solicitar serviço urgente, junto as informações e local do ocorrido. |
| Pós-Condição de Sucesso | Envio do "sinal de pagamento" para o prestador de serviço. |
| Pós-Condição de Falha   | Reembolso ao cliente. |
| Atores Principais       | Cliente.|
| Atores Secundários      | Prestador de serviço. |
| Gatilho                 | Solicitação de serviço urgente. |
| Casos Incluídos         | UC05- Recomendações de serviços e UC08- Notificação de urgência. |

**Fluxo Principal**

| Passo | Ação |
|---|---|
| 1 `estende`: UC05- Recomendações de serviços | O cliente solicita um serviço urgente. |
| 2 | O sistema mostra aos prestadores de serviço disponíveis. |
| 3 `inclui`: UC08- Notificação de urgência| O trabalhador recebe uma notificação de urgência. |
| 4 | O prestador aceita o serviço solicitado. |
| 5 | O sistema notifica o cliente referente a parte do pagamento adiantado. |
| 6 | O cliente realiza a parte do pagamento adiantado.|
| 7 | O prestador vai até o local para realização do serviço. |
| 8 | O serviço é realizado com sucesso. | 

**Fluxo Alternativo**

| Passo | Ação |
|---|---|
| 6.1 | Cliente não realiza parte do pagamento adiantado. |
| 6.2 | A solicitação de serviço é cancelada. |
| 6.3 | O cliente retorna para o menu de recomendações.|
| 7.1 | O prestador não vai até o local do serviço. |
| 7.2 | O sinal de pagamento é reembolsado ao cliente. |

## UC19 - Cadastro do prestador de serviço 

|Campo |Descrição|
|---|---|
| Requisitos Relacionados |RQF-S5|
| Descrição Detalhada     | O prestador de serviço solicita ao administrador a criação de uma nova conta no aplicativo, fornecendo suas especialidades e informações pessoais. |
| Pré-Condições           | Prestador de serviço solicita criar uma conta. |
| Pós-Condição de Sucesso | Uma nova conta para o prestador de serviços é criada. |
| Pós-Condição de Falha   | Pedido de criação de conta para prestador é negado. |
| Atores Principais       | Prestador de Serviço. |
| Atores Secundários      | Nenhum. |
| Gatilho                 | O Prestador de Serviço solicita ao sistema para criar uma nova conta no aplicativo. |
| Casos Incluídos         | UC20- Informações de especialidades e UC04- Verificação de identidade |

**Fluxo Principal**

| Passo | Ação |
|---|---|
| 1 | O prestador solicita ao sistema a criação da nova conta no aplicativo. |
| 2 | O prestador insere suas credências iniciais|
| 3 `inclui`: UC20 -Informações de especialidades  | O trabalhador informa suas especialidades e as comprova.|
| 4 `inclui`: UC04- Verificação de identidade | Um e-mail de verificação é enviado ao prestador. |
| 5 | Uma nova conta é criada.|
| 6 | Os dados do trabalhador são armazenados no Banco de Dados de Credenciais.|

**Fluxo Alternativo**

| Passo | Ação |
|---|---|
| 3.1 | A comprovação de suas especialidades é negada.|
| 4.1 | A verificação de identidade não é confirmada.|
| 4.2 | Uma nova conta no aplicativo não é criada.|


## UC17- Avaliação e Feedback

|Campo| Descrição|
|---|---|
| Requisitos Relacionados |RQF-S3|
| Descrição Detalhada     | Coletar dados dos serviços prestados para melhorar, aprimorar e estimular a qualidade do serviços. |
| Pré-Condições           | Serviço concluído. |
| Pós-Condição de Sucesso | Feedback armazenado no sistema. |
| Pós-Condição de Falha   | O sistema não registra o feedback. |
| Atores Principais       | Cliente.|
| Atores Secundários      | Prestador de serviço. |
| Gatilho                 | Notificação de serviço concluído.|
| Casos Incluídos         | UC15- Conclusão de serviço. |

**Fluxo Principal**

| Passo | Ação |
|---|---|
| 1 `estende`: UC15- Conclusão de serviço.   | O sistema envia notificação de serviço finalizado. |
| 2 | O cliente recebe box de "deseja avaliar o serviço?". |
| 3 | O cliente realiza a avaliação. |
| 4 | O sistema armazena avaliação no banco de dados.|
| 5 | As avaliações serão enviadas para o perfil do prestador de serviços. |

**Fluxo Alternativo**

| Passo | Ação |
|---|---|
| 1.1 | O trabalhador não informa ao sistema sobre a conclusão do serviço.|
| 1.2 |O cliente não realiza o feedback.|