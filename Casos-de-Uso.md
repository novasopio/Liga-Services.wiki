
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
| 7 | Os dados do cliente são armazenados no Banco de Dados de Credenciais dos clientes.|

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
| Pré-Condições           | _O que precisa acontecer antes que o caso de uso possa ser executado._ |
| Pós-Condição de Sucesso | _Qual deve ser a condição do sistema se o caso de uso for executado com sucesso._ |
| Pós-Condição de Falha   | _Qual deve ser a condição do sistema se o caso de uso falhar em ser executado com sucesso._ |
| Atores Principais       | _Os principais atores que participam do caso de uso. Geralmente inclui os atores que desencadeiam ou recebem diretamente informações da execução de um caso de uso._ |
| Atores Secundários      | _Atores que participam, mas não são os principais jogadores na execução de um caso de uso._ |
| Gatilho                 | _Evento disparado por um ator que faz o caso de uso ser executado_ |
| Casos Incluídos         | _Outros casos de uso mencionados neste caso_ |

**Fluxo Principal**
_O local para descrever cada um dos passos importantes na execução normal de um caso de uso._

| Passo | Ação |
|---|---|
| 1 | Passo 1 |
| 2 | Passo 2 |
| 3 | Passo 3 |
| 4 | Passo 4 |
| 5 | Passo 5 |
| 6 | Passo 6 |

**Fluxo Alternativo**
_Uma descrição de quaisquer passos alternativos aos descritos no Fluxo Principal._

| Passo | Ação |
|---|---|
| X.1 | Passo X.1 |
| X.2 | Passo X.2 |
| X.3 | Passo X.3 |
| Y.1 | Passo Y.1 |
| Y.2 | Passo Y.2 |
| Y.3 | Passo Y.3 |

## UC07 -Serviço Urgente

|Campo| Descrição|
|---|---|
| Requisitos Relacionados | RQF-S2 |
| Descrição Detalhada     | Agendar um serviço de necessidade imediata de assistência ou realização de uma tarefa que não pode esperar. |
| Pré-Condições           | _O cliente deve solicitar serviço urgente, junto as informações e local do ocorrido._ |
| Pós-Condição de Sucesso | _Envio do "sinal de pagamento" para o prestador de serviço._ |
| Pós-Condição de Falha   | _Reembolso ao cliente._ |
| Atores Principais       | _Cliente ao solicitar serviço e sistema ao procurar prestador._ |
| Atores Secundários      | _Prestador de serviço._ |
| Gatilho                 | _Solicitação de serviço urgente_ |
| Casos Incluídos         | _Outros casos de uso mencionados neste caso_ |

**Fluxo Principal**
_O local para descrever cada um dos passos importantes na execução normal de um caso de uso._

| Passo | Ação |
|---|---|
| 1 | O cliente solicita um serviço urgente |
| 2 | O sistema mostra aos prestadores de serviço a região e qual o serviço a ser realizado  |
| 3 | O prestador aceita o serviço solicitado  |
| 4 | O sistema notifica o cliente referente a parte do pagamento adiantado |
| 5 | O cliente realiza a parte do pagamento adiantado |
| 6 | O prestador vai até o local para realização do serviço |

**Fluxo Alternativo**
_Uma descrição de quaisquer passos alternativos aos descritos no Fluxo Principal._

| Passo | Ação |
|---|---|
| 5.1 | Cliente não realiza parte do pagamento adiantado |
| 5.2 | Solicitação é cancelada e o cliente pode realizar outra |
| 6.1 | O prestador não vai até o local do serviço |
| 6.2 | O valor é reembolsado ao cliente e retirado da conta do prestador |

## UC19 - Cadastro do prestador de serviço 

|Campo |Descrição|
|---|---|
| Requisitos Relacionados |RQF-S5|
| Descrição Detalhada     | O prestador de serviço solicita ao administrador a criação de uma nova conta no aplicativo, fornecendo suas especialidades e informações pessoais. |
| Pré-Condições           | Verifica identidade do prestador. |
| Pós-Condição de Sucesso | Uma nova conta para o prestador de serviços é criada. |
| Pós-Condição de Falha   | Pedido de criação de conta para prestador é negado. |
| Atores Principais       | Prestador de Serviço. |
| Atores Secundários      | Nenhum. |
| Gatilho                 | O Prestador de Serviço solicita ao sistema para criar uma nova conta no aplicativo. |
| Casos Incluídos         | UC04- Verificação de identidade |

**Fluxo Principal**
_O local para descrever cada um dos passos importantes na execução normal de um caso de uso._

| Passo | Ação |
|---|---|
| 1 | O prestador solicita ao sistema a criação da nova conta no aplicativo. |
| 2 | O prestador insere suas credências iniciais|
| 3 `inclui`: UC04- Verificação de identidade | Um e-mail de verificação é enviado ao prestador. |
| 4 `inclui`: UC0- | Passo 4 |
| 5 `inclui`: UC0- | Passo 5 |
| 6 `inclui`: UC0- | Passo 6 |

**Fluxo Alternativo**
_Uma descrição de quaisquer passos alternativos aos descritos no Fluxo Principal._

| Passo | Ação |
|---|---|
| X.1 | Passo X.1 |
| X.2 | Passo X.2 |
| X.3 | Passo X.3 |
| Y.1 | Passo Y.1 |
| Y.2 | Passo Y.2 |
| Y.3 | Passo Y.3 |

## UC17- Avaliação e Feedback

|Campo| Descrição|
|---|---|
| Requisitos Relacionados |RQF-S3|
| Descrição Detalhada     | Coletar dados dos serviços prestados para melhorar, aprimorar e estimular a qualidade do serviços. |
| Pré-Condições           | _O serviço deve ser terminado e o cliente deve querer realizar a avaliação._ |
| Pós-Condição de Sucesso | _O sistema deve armazenar e contabilizar a avaliação do prestador, colocando-a em seu perfil junto com a média de avaliação dos últimos serviços._ |
| Pós-Condição de Falha   | _Mostrar mostrar botão onde diz “avaliar mais tarde”._ |
| Atores Principais       | _Cliente que irá avaliar e sistema que irá coletar o feedback._ |
| Atores Secundários      | _Prestador de serviço que irá receber o feedback em sua conta após._ |
| Gatilho                 | _Sistema envia bloco de texto onde diz “deseja avaliar o serviço prestado”_ |
| Casos Incluídos         | _Outros casos de uso mencionados neste caso_ |

**Fluxo Principal**
_O local para descrever cada um dos passos importantes na execução normal de um caso de uso._

| Passo | Ação |
|---|---|
| 1 | Sistema envia notificação de serviço finalizado |
| 2 | Cliente recebe box de "deseja avaliar o serviço?" |
| 3 | Cliente faz a avaliação |
| 4 | Sistema armazena avaliação no banco de dados|
| 5 | Avaliações e médias vão para o perfil do prestador |

**Fluxo Alternativo**
_Uma descrição de quaisquer passos alternativos aos descritos no Fluxo Principal._

| Passo | Ação |
|---|---|
| 4.1 | Avaliação não é armazenada no banco de dados |
| 4.2 | Box com a mensagem "avaliar depois" |
| 4.3 | Enviar mensagem lembrando da avaliação |
| 5.1 | Sistema não envia avaliação e média para o perfil do prestador |
| 5.2 | A média não é afetada |
