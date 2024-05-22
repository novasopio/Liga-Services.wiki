
![Casos de uso2 0  drawio (1)](https://github.com/novasopio/Laces-General-Services/assets/163161334/defcf4ff-140b-4e85-9496-413f9d90560a)


# Descrição dos casos de uso

## UC01 - Cadastro do cliente

> Requisito A1: O sistema irá criar o cadastro do cliente apenas se suas credencias forem confirmadas por e-mail e verificadas pelo Banco de Dados dos clientes.

|Campo| Descrição|
|---|---|
| Requisitos Relacionados | Requisito - A1
| Descrição Detalhada     | O cliente solicita ao administrados criar uma nova conta no aplicativo. |
| Pré-Condições           | Verificação da identidade do cliente.|
| Pós-Condição de Sucesso | Uma nova conta é criada para o cliente. |
| Pós-Condição de Falha   | O pedido para uma nova conta é rejeitado. |
| Atores Principais       | Cliente. |
| Atores Secundários      | Banco de dados dos clientes. |
| Gatilho                 | O Cliente solicita ao sistema para criar um nova conta no aplicativo.|
| Casos Incluídos         | UC02- Preferências de serviços gerais, UC03- Informações do imóvel e UC07- Verificação de identidade|


### **Fluxo Principal**

| Passo | Ação |
|---|---|
| 1 | O cliente solicita ao sistema para criar uma nova conta no aplicativo.|
| 2 | O cliente insere suas credências inicias. |
| 3 `inclui`: UC07- Verificação de identidade| Um e-mail de verificação é enviado ao cliente.  |
| 4 `inclui`: UC02- Preferências de serviços gerais e UC03- Informações do imóvel | O cliente informa suas preferências de serviços e informações de seu imóvel.|
| 5 | Uma nova conta é criada.|
| 6 | Os dados do cliente são armazenados no Banco de Dados de Credenciais dos clientes.|

### **Fluxo Alternativo**

| Passo | Ação |
|---|---|
| 5.1 | A abertura para uma nova conta de usuário é rejeitada.|



## UC04- Recomendações de serviços

> Requisito UR-P2: Como cliente, quero recomendações de serviços com base no meu perfil para economizar tempo.

> Requisito A2: O aplicativo poderá recomendar serviços após a verificação das credencias dos clientes. 

|Campo| Descrição|
|---|---|
| Requisitos Relacionados | Requisito UR-P2 e Requisito A2|
| Descrição Detalhada     | O aplicativo irá recomendar serviços com base nos dados inicias do cliente.|
| Pré-Condições           | Cadastro do cliente. |
| Pós-Condição de Sucesso | Recomendações de serviços.|
| Pós-Condição de Falha   | A confirmação das credenciais não foi verificada.|
| Atores Principais       | Aplicativo. |
| Atores Secundários      | Cliente. |
| Gatilho                 | Cadastro do cliente concluído.|
| Casos Incluídos         | UC05- Serviço urgente e UC06- Serviço agendado. |

**Fluxo Principal**

| Passo | Ação |
|---|---|
| 1 | Detalhes do cadastro inicial do cliente são fornecidos ao sistema. |
| 2 `estende` UC05- Serviço urgente e UC06- Serviço agendado:  | Recomendações de serviços são indicadas.|
 
**Fluxo Alternativo**

| Passo | Ação |
|---|---|
| 1.1 | A confirmação do cadastro inicial do cliente não foi verificado. |
