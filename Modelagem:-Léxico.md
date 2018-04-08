## Histórico de revisões

|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|08/04/2018|   0.1    |  Criação do Documento | João Vitor, Diego Resende, Bruno Dantas, Victor Gomide |
|08/04/2018|   0.2    |  Adição de Léxicos    | João Vitor, Diego Resende, Bruno Dantas, Victor Gomide |

## Léxicos

Léxicos responsáveis por esclarecer qualquer dúvida a respeito de termos utilizados nesta wiki durante o projeto iFood.

### Adicional

| NOME          | Adicional                                                               |
|---------------|-------------------------------------------------------------------------|
| NOÇÃO         | Acompanhamento, bebida ou sobremesa oferecido ao [usuário](#Usuário) junto ao [prato](#Prato) relacionado. |
| CLASSIFICAÇÃO | Objeto                                                                  |
| IMPACTO(S)    | 1 - [Usuário](#usuário) acrescenta adicional(is) ao [pedido](#Pedido) |
| SINÔNIMO(S)   | Acompanhamento                                                                 |


### Avaliação

| NOME          | Avaliação                                                               |
|---------------|-------------------------------------------------------------------------|
| NOÇÃO         |  Expressão da opinião pelo [usuário](#Usuário) a respeito de um [prato](#Prato) e/ou [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem%3A-L%C3%A9xico/_edit#restaurante) por meio de estrelas adicionando um possível comentário. |
| CLASSIFICAÇÃO | Objeto                                                                  |
| IMPACTO(S)    | 1 - O [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem%3A-L%C3%A9xico/_edit#restaurante) recebe a avaliação do [usuário](#Usuário) <br /> 2 - O aplicativo exibe as médias das avaliações dos [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem%3A-L%C3%A9xico/_edit#restaurante) cadastrados |
| SINÔNIMO(S)   | Opinião                                                                  |

### Busca
| NOME          | Busca                         |
|---------------|------------------------------------------------------|
| NOÇÃO         | O [usuário](#Usuário) e o [visitante](#Visitante) pode procurar por [pratos](#Prato) e [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem%3A-L%C3%A9xico/_edit#restaurante) específicos  |
| CLASSIFICAÇÃO | Sujeito                                               |
| IMPACTO(S)    | 1 - É listado os [pratos](#Prato) e/ou [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem%3A-L%C3%A9xico/_edit#restaurante) procurados pelo [usuário](#Usuário) e/ou [visitante](#Visitante). |
| SINÔNIMO(S)   | 1- procura </br> 2- pesquisa                             |

<br />

### Cadastro
| NOME          | Cadastro                                           |
|---------------|------------------------------------------------------|
| NOÇÃO         |  Registro das informações do usuário   |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - Usuário pode efetuar o pagamento do pedido <br /> 
2 - Usuário pode utilizar as funcionalidades do aplicativo. <br />  |
| SINÔNIMO(S)   |  1- cadastrado </br>  2 - registro  | 


### Carrinho

| NOME          | Carrinho                                                          |
|---------------|----------------------------------------------------------------------------|
| NOÇÃO         | Página do aplicativo que reúne os [pratos](#Prato) selecionados e suas respectivas quantidades e [adicionais](#adicional) como confirmação para o pagamento. |
| CLASSIFICAÇÃO | Objeto                                                                     |
| IMPACTO(S)    | 1 - [Usuário](#usuário) [adiciona [prato](#Prato) ao carrinho](link para cenário) <br /> 2 - [Usuário](#usuário) retira [prato](#Prato) do carrinho <br />                                  |
| SINÔNIMO(S)   |                                                                        |

### Descobrir
| NOME          | Descobrir                                           |
|---------------|------------------------------------------------------|
| NOÇÃO         |  Organização dos [pratos](#Prato) em categorias pré definidas pelo aplicativo   |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - O [usuário](#Usuário) visualiza os [pratos](#Prato) de cada categoria escolhida<br /> 
2 - O [usuário](#Usuário) pode fazer um [pedido](#Pedido) do [prato](#Prato) escolhido em cada categoria.<br />  |
| SINÔNIMO(S)   |                     | 

### Endereço
| NOME          | Endereço                                     |
|---------------|------------------------------------------------------|
| NOÇÃO         | Usuário define o local de entrega.  |
| CLASSIFICAÇÃO | Objeto                                      |
| IMPACTO(S)    | 1 - O pedido será entregue no local do endereço indicado pelo Usuário.<br /> |
| SINÔNIMO(S)   | localização |

### Entrega
| NOME          | Entrega                                    |
|---------------|------------------------------------------------------|
| NOÇÃO         | O pedido é enviado ao [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem%3A-L%C3%A9xico/_edit#restaurante), onde será encaminhado para o entregador, e ele deverá levar até o usuário.  |
| CLASSIFICAÇÃO | Objeto                                      |
| IMPACTO(S)    | 1 - Usuário recebe o pedido.<br /> |
| SINÔNIMO(S)   |                                |

### Entregador
| NOME          | Entregador                                    |
|---------------|------------------------------------------------------|
| NOÇÃO         | Pessoa que realiza a entrega. |
| CLASSIFICAÇÃO | Sujeito                                      |
| IMPACTO(S)    | 1 - Recebe o pagamento, caso ele seja pago na entrega.<br /> |
| SINÔNIMO(S)   |                       |

### Favoritar Restaurante
| NOME          | Favoritar Restaurante                                          |
|---------------|------------------------------------------------------|
| NOÇÃO         | Usuário pode salvar seu [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem%3A-L%C3%A9xico/_edit#restaurante) favorito na área de perfil.  |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - Usuário pode acessar seu [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem%3A-L%C3%A9xico/_edit#restaurante) mais fácil e rápido.<br /> |
| SINÔNIMO(S)   |                                        |

### Lista de Restaurante
| NOME          | Lista de Restaurantes                         |
|---------------|------------------------------------------------------|
| NOÇÃO         | O software exibe todos os [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem%3A-L%C3%A9xico/_edit#restaurante) da região do [usuário] cadastrados.    |
| CLASSIFICAÇÃO | Objeto                                               |
| IMPACTO(S)    | 1 - O [Usuário] e/ou [Visitante] pode escolher um dos [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem%3A-L%C3%A9xico/_edit#restaurante) cadastrados para realização do pedido. |
| SINÔNIMO(S)   |                                              |

### Pagamento
| NOME          | Pagamento                                        |
|---------------|------------------------------------------------------|
| NOÇÃO         | Usuário para finalizar o pedido deve efetuar o pagamento. |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - Usuário pode pagar de várias formas: cartão de crédito/débito, dinheiro e tickets.<br /> 2 - Usuário após pagamento finaliza o pedido e aguarda a entrega do [prato](#Prato).<br /> |
| SINÔNIMO(S)  | Realizar pagamento. |  

### Pedido
| NOME          | Pedido                                           |
|---------------|------------------------------------------------------|
| NOÇÃO         | Engloba a escolha do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem%3A-L%C3%A9xico/_edit#restaurante) e do [prato](#Prato) até o pagamento.   |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - Usuário espera receber a comida desejada. <br />  |
| SINÔNIMO(S)   |                                     | 

### Perfil
| NOME          | Perfil                                           |
|---------------|------------------------------------------------------|
| NOÇÃO         | Usuário pode visualizar todos os [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem%3A-L%C3%A9xico/_edit#restaurante) favoritados e alterar as configurações do aplicativo.  |
| CLASSIFICAÇÃO | Objeto                                              |
| IMPACTO(S)    | 1 - Acessar qualquer [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem%3A-L%C3%A9xico/_edit#restaurante) favoritado. <br /> 2 - Alterar os dados de Usuário. <br /> 3 - Visualizar histórico de endereço.<br /> 4 - Visualizar as avaliações.<br />  |
| SINÔNIMO(S)   |                                  |

### Prato

| NOME          | Prato                                                               |
|---------------|-------------------------------------------------------------------------|
| NOÇÃO         | Seleção de uma das refeições oferecidas por um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem%3A-L%C3%A9xico/_edit#restaurante). |
| CLASSIFICAÇÃO | Objeto                                                                  |
| IMPACTO(S)    | 1 - [Usuário](#Usuário) [adiciona prato ao carrinho](link para cenário). |
| SINÔNIMO(S)   | Refeição                                                                  |

### Restaurante
| NOME          | Restaurante                         |
|---------------|-------------------------------------------|
| NOÇÃO         | Empresa que oferece [pratos](#Pratos) para [entrega]() ao [usuário]() |
| CLASSIFICAÇÃO | Sujeito                                               |
| IMPACTO(S)    | 1 - O restaurante é exibido dentro da [lista de restaurantes](#Lista de Restaurante) |
| SINÔNIMO(S)   |                                              |

### Usuário
| NOME          | Usuário                                              |
|---------------|------------------------------------------------------|
| NOÇÃO         | Pessoa que utiliza as funcionalidades e está cadastrado no sistema.    |
| CLASSIFICAÇÃO | Sujeito                                              |
| IMPACTO(S)    | 1 - Usuário tem o pagamento realizado com sucesso <br /> 
2 - Usuário realiza a [avaliação](#Avalição) do restaurante/[prato](#Prato).<br />  |
| SINÔNIMO(S)   |                                                      |

### Visitante
| NOME          | Visitante                                            |
|---------------|------------------------------------------------------|
| NOÇÃO         | Usuário não cadastrado.     |
| CLASSIFICAÇÃO | Sujeito                                              |
| IMPACTO(S)    | 1 - Visitante [efetua o cadastro](link para cenário) <br /> 
2 - Visitante [adiciona prato ao carrinho](link para cenário) <br /> |
| SINÔNIMO(S)   |  



