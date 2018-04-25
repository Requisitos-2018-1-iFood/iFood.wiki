### Histórico de Revisões

| Data       | Versão | Descrição            | Autor             |
|:----------:|:------:|:--------------------:|:-----------------:|
| 23/04/2018 | 0.1 | Criação do documento e primeiras user stories  | João Vitor |
| 24/04/2018 | 0.2 | Adição de user stories  | Bruno Dantas, João Vitor, Martha Dantas, Victor Gomide, Diego Resende, Paulo Lopes, Lucas Gomes |
| 25/04/2018 | 0.2.1 | adicionando e modificando user stories| Martha Dantas |

Product Owners: Bruno Dantas, Diego Resende, João Vitor, Lucas Gomes, Martha Dantas, Victor Gomide, Paulo Lopes

## Épicos e User Stories
#### Como um usuário, eu desejo ter uma lista de restaurantes para poder visualizá-los e realizar um pedido mais tarde.

|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US01| Lista de restaurantes | usuário | adicionar restaurante aos favoritos | poder visualizar restaurantes de minha preferência com maior facilidade | | Baixa | Não implementado |
| US02 | Lista de restaurantes | visitante e/ou usuário | visualizar a lista de restaurantes | poder visualizar qual restaurante irei realizar um pedido | | Alta | Não implementado |
| US03 | Lista de restaurantes | visitante | sugerir restaurante para o iFood | a inclusão de um novo restaurante no iFood | | Baixa | Não implementado |
| US04 | Lista de restaurantes | visitante/usuário | visualizar, na lista de restaurantes, apenas os restaurante nas proximidades | para assegurar que meu pedido será atendido | utiliza a localização fornecida pelo usuário| Alta | Não implementado |
| US05 | Lista de restaurantes | visitante/usuário | saber quais restaurantes estão abertos | realizar meu pedido | utiliza horário de funcionamento dos restaurantes | Alta | Não implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas |
| ---- | --------- | ------------------------- |
| FT01 | Lista de restaurantes | US01, US02, US03, US04, US05 |  

---
#### Como um usuário, eu desejo realizar um pedido para receber uma refeição no local onde desejo.

|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US06| Realizar um pedido | usuário | adicionar um prato ao carrinho | poder realizar o seu pagamento e finalizar o pedido|| Alta | Não implementado |
| US07 | Realizar um pedido | usuário | realizar pagamento | poder receber o prato adicionado ao carrinho anteriormente | || Alta | Não implementado |
| US08 | Realizar um pedido | usuário | Buscar pratos do meu interesse | poder acessar os detalhes do prato | | Alta | Não implementado |
| US09 | Realizar um pedido | usuário | Incluir adicionais ao prato | poder adicionar acompanhamento, bebida ou sobremesa ao prato relacionado | | Alta | Não implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas |
| ---- | --------- | ------------------------- |
| FT02 | Realizar um pedido | US04, US05, US06, US07 |  

---
#### Como usuário, desejo configurar o aplicativo para uma experiência personalizada.

|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ | 
| US10| Configurar aplicativo | usuário | Alterar minha senha | poder ter uma nova senha | | Média | Não implementado |
| US11| Configurar aplicativo | usuário | Alterar dados do perfil | manter os dados pessoais atualizados | | Média | Não implementado |
| US12| Configurar aplicativo | usuário | Visualizar histórico de endereços | selecionar um endereço desejado de forma mais fácil | | Baixa | Não implementado |
| US13| Configurar aplicativo | usuário | Visualizar avaliações | visualizar todas avaliações realizadas por mim além das avaliações pendentes | | Baixa | Não implementado |
| US14| Configurar aplicativo | usuário | Configurar notificações | receber notificações do aplicativo sobre novidades | | Baixa | Não implementado |
| US15| Configurar aplicativo | usuário | Limpar histórico de busca | barra de busca não mostrar nenhum prato ou restaurante pesquisado anteriormente | | Baixa | Não implementado |
| US16| Configurar aplicativo | usuário | Falar com iFood | tirar dúvidas sobre o aplicativo| | Baixa | Não implementado |
| US17| Configurar aplicativo | usuário | Visualizar termos e condições do iFood | visualizar os termos e condições aplicados à mim, ao utilizar o aplicativo| | Baixa | Não implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas |
| ---- | --------- | ------------------------- |
| FT03 | Configurar aplicativo | US08, US09, US10, US11, US12, US13, US14, US15 |  

---
#### Como um usuário, eu desejo manter um cadastro no aplicativo para que eu possa fazer o uso das funcionalidades do aplicativo em sua totalidade

|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US18| Manter usuário | visitante | criar um cadastro digitando minhas informações | poder utilizar todas as funcionalidades do aplicativo | | Alta | Não implementado |
| US19 | Manter usuário | usuário | efetuar login | poder utilizar todas as funcionalidades do aplicativo | | Alta | Não implementado |
| US20| Manter usuário | usuário | editar os dados do meu cadastro| manter meus dados atualizados | | Alta | Não implementado |
| US21 | Manter usuário | usuário | deletar minha conta | que meus dados sejam retirados do servidor do aplicativo | | Alta | Não implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas |
| ---- | --------- | ------------------------- |
| FT04 | Manter usuário | US16, US17 |

---
####  Como usuário, desejo efetuar um pagamento para que eu possa finalizar o meu pedido.

|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US22 | Pagamento| usuário | escolher a forma de pagamento via aplicativo com o cartão de crédito | poder realizar o pagamento| | Alta | Não implementado |
| US23 | Pagamento | usuário | escolher a forma de pagamento via aplicativo com o Visa checkout | poder realizar o pagamento| | Alta | Não implementado |
| US24 | Pagamento | usuário | escolher a forma de pagamento via aplicativo com o Pagar com Google | poder realizar o pagamento| | Alta | Não implementado |
| US25 | Pagamento | usuário | escolher a forma de pagamento via aplicativo com o Materpass | poder realizar o pagamento| | Alta | Não implementado |
| US26 | Pagamento | usuário | escolher a forma de pagamento via entregador com o cartão de débito | poder realizar o pagamento| | Alta | Não implementado |
| US27 | Pagamento | usuário | escolher a forma de pagamento via entregador com dinheiro | poder realizar o pagamento| | Alta | Não implementado |
| US28 | Pagamento | usuário | usar o voucher | para receber desconto no pagamento | | Média | Não implementado |
| US29 | Pagamento| usuário | colocar o CPF/CNPJ | para fins legais | | Média | Não implementado |
| US30 | Pagamento | usuário | alterar o endereço de entrega | receber o pedido no local correto| | Média | Não implementado |
| US31 | Pagamento | usuário | visualizar o resumo do pedido a ser pagamento | identificar se o pedido está correto | | Baixa | Não implementado |
| US32 | Pagamento | usuário | informar a necessidade de troco para caso o pagamento seja realizado via entregador com dinheiro | facilitar o pagamento | | Alta | Não implementado |
| US33 | Pagamento| usuário | visualizar o status do pedido pago | poder identificar que o pedido foi efetivado com sucesso  | | Alta | Não implementado |


##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas |
| ---- | --------- | ------------------------- |
| FT05 | Formas de pagamento | US20, US21, US22, US23, US24, US25, US30 |  
| FT06 | Promoções | US26 |  
| FT07 | Endereço | US28 |  
| FT08 | Dados Pessoais | US27 |
| FT09 | Status | US29, US31 |  

---
 #### Como usuário e/ou visitante, desejo visualizar o perfil de um restaurante para obter informações relevantes sobre o mesmo, bem como os pratos que ele oferece.

|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US34 | Cardápio | usuário/visitante | visualizar a lista de pratos que o restaurante oferece | escolher o que pedir | | Alta | Não implementado |
| US35 | Cardápio | usuário/visitante | realizar uma busca de um prato | poder agilizar minha escolha de pedido| | Média | Não implementado |
| US36 | Cardápio | usuário/visitante | visualizar as informações de um prato | ter conhecimento de seus ingredientes e do seu preço| | Alto | Não implementado |
| US37 | Perfil de Restaurante | usuário/visitante | visualizar as avaliações dos usuários que fizeram pedidos daquele restaurante | poder saber se o restaurante tem um bom feedback, para facilitar a escolha | | Alto | Não implementado |
| US38 | Perfil de Restaurante| usuário/visitante | visualizar as informações de um restaurante | saber seu horário de funcionamento, formas de pagamento e descrição | | Média | Não implementado |
| US39 | Perfil de Restaurante | usuário/visitante | visualizar as informações gerais do restaurante | saber das informações relevantes | categoria do restaurante, média das avaliações dos usuários e dos preços dos pratos, a distância, e o tempo estima do preparo do prato | Média | Não implementado |
| US40 | Perfil de Restaurante | usuário | favoritar um restaurante | salvá - lo na lista de favoritos  | | Média | Não implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas |
| ---- | --------- | ------------------------- |
| FT10 | Cardápio | US32, US34   |  
| FT11 | Perfil de restaurante | US35, US36, US37 |  
| FT12 | Busca | US33   |  
| FT13 | Favoritar | US37 |

---
 #### Como usuário e/ou visitante, desejo usufruir de novas funcionalidade, para melhorar a usabilidade do aplicativo.

|ID | Tema | Eu, como | Desejo | Para | Notas | Prioridade | Status |
| - | ---- | -------- | ------ | -------- | ----- | ---------- | ------ |
| US41 | Chat | usuário | poder conversar com o restaurante | para ser informado de alguma eventualidade imprevisível | | Alta | Não implementado |
| US42 | Pedido | usuário | cancelar o pedido | caso exista uma mudança de ideia | | Média | Não implementado |
| US43 | Rastreabilidade | usuário | rastrear o pedido | poder ter conhecimento de onde o prato está e se ele ainda irá demorar | | Alta | Não implementado |

##### _Features envolvidas_
|  ID  | Descrição | User stories relacionadas |
| ---- | --------- | ------------------------- |
| FT14 | Chat | US39 |  
| FT15 | Cancelar Pedido | US40 |  
| FT16 | Rastreabilidade | US41   |      

---
## Features

|  ID  | Descrição | User stories relacionadas |
| ---- | --------- | ------------------------- |
| FT01 | Lista de restaurantes | US01, US02, US03   |
| FT02 | Realizar um pedido | US04, US05, US06, US07 |
| FT03 | Configurar aplicativo | US08, US09, US10, US11, US12, US13, US14, US15 |  
| FT04 | Manter usuário | US16, US17 |    
| FT05 | Formas de pagamento | US20, US21, US22, US23, US24, US25, US30 |  
| FT06 | Promoções | US26 |  
| FT07 | Endereço | US28 |  
| FT08 | Dados Pessoais | US27 |
| FT09 | Status | US29, US31 |
| FT10 | Cardápio | US32, US34   |  
| FT11 | Perfil de restaurante | US35, US36, US37 |  
| FT12 | Busca | US33   |  
| FT13 | Favoritar | US37 |
| FT14 | Chat | US39 |  
| FT15 | Cancelar Pedido | US40 |  
| FT16 | Rastreabilidade | US41   |      