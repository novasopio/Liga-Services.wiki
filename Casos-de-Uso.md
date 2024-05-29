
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
| 1 | O cliente solicita ao sistema para criar uma nova conta no aplicativo.|
| 2 | O cliente insere suas credências inicias. |
| 3 `inclui`: UC04- Verificação de identidade| Um e-mail de verificação é enviado ao cliente.  |
| 4 `inclui`: UC02- Preferências de serviços gerais | O cliente informa suas preferências de serviços.
| 5 `inclui`: UC03- Informações do imóvel| Informações de seu imóvel -quartos, banheiro, varanda, etc.|
| 6 | Uma nova conta é criada.|
| 7 | Os dados do cliente são armazenados no Banco de Dados de Credenciais dos clientes.|

### **Fluxo Alternativo**

| Passo | Ação |
|---|---|
| 3.1 | A verificação de identidade não é confirmada.|
| 3.2 | Uma nova conta no aplicativo não é criada.| 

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

## UC19 - Cadastro do prestador de serviço 

|Campo |Descrição|
|---|---|
| Requisitos Relacionados |RQF-S5|
| Descrição Detalhada     | O prestador de serviço solicita ao administrador a criação de uma nova conta no aplicativo, fornecendo suas especialidades e informações pessoais.|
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

## UC17- Avaliação e Feedback

|Campo| Descrição|
|---|---|
| Requisitos Relacionados |RQF-S3|
| Descrição Detalhada     | Coletar dados dos serviços prestados para melhorar, aprimorar e estimular a qualidade do serviços. |
| Pré-Condições           | _O serviço deve ser terminado e o cliente deve querer realizar a avaliação._ |
| Pós-Condição de Sucesso | _O sistema deve armazenar e contabilizar a avaliação do prestador, colocando-a em seu perfil junto com a média de avaliação dos últimos serviços._ |
| Pós-Condição de Falha   | _Mostrar mensagem ao usuário “Estamos com instabilidade” e mostrar botão onde diz “avaliar mais tarde”._ |
| Atores Principais       | _Cliente que irá avaliar e sistema que irá coletar o feedback._ |
| Atores Secundários      | _Prestador de serviço que irá receber o feedback em sua conta após._ |
| Gatilho                 | _Sistema envia bloco de texto onde diz “deseja avaliar o serviço prestado”_ |
| Casos Incluídos         | _Outros casos de uso mencionados neste caso_ |

**Fluxo Principal**
_O local para descrever cada um dos passos importantes na execução normal de um caso de uso._

| Passo | Ação |
|---|---|
| 1 | Sistema envia notificação de envio finalizado |
| 2 | Cliente recebe box de "deseja a |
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
