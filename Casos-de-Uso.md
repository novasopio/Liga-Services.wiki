
![Casos de uso2 0  drawio](https://github.com/novasopio/Laces-General-Services/assets/163161334/cf278558-9a75-411e-bb3c-deff896aea9c)


# Descrição dos casos de uso

## UC01 - Cadastro do cliente

|Campo| Descrição|
|---|---|
| Requisitos Relacionados | Requisito - A1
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

