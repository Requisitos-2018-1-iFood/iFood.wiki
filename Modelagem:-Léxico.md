### Histórico de Revisões

|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|07/04/2018|   0.1    |  Criação do documento |  Bruno Dantas, Diego Resende, João Vitor e Victor Gomide  |
|07/04/2018|   0.2    |  Adicionando os léxicos |  Bruno Dantas, Diego Resende, João Vitor e Victor Gomide  |
|09/04/2018|   0.3    |  Acrescentando mais léxicos |  Bruno Dantas, João Vitor   |
|10/04/2018|   0.4    |  Melhorando os léxicos, principalmente os impactos |  Bruno Dantas, João Vitor, Paulo Victor, Victor Gomide  |
|10/04/2018|   0.5    | Adicionando atas de reuniões  | Bruno Dantas |
|22/05/2018|   0.6    | Refatoração do documento  | Diego Resende |
|09/06/2018|   0.7    | Adicionando Sumário  | Paulo Lopes |
  
#### Pré-Rastreabilidade

* [Ata de Reunião](https://github.com/Requisitos-2018-1-iFood/iFood/blob/master/Atas%20de%20reunioes/Ata%20de%20Reuni%C3%A3o%20-%20Cen%C3%A1rio%20e%20L%C3%A9xico.pdf)
* [Ata de Reunião](https://github.com/Requisitos-2018-1-iFood/iFood/blob/master/Atas%20de%20reunioes/Ata%20de%20Reuni%C3%A3o%20-%20L%C3%A9xico.pdf)

---

Léxicos responsáveis por esclarecer qualquer dúvida a respeito de termos utilizados nesta wiki durante o projeto IFood.

---

## Índice

[* Adicional](#adicional)<br/>
[* Aplicativo](#aplicativo)<br/>
[* Avaliação](#avaliação)<br/>
[* Busca](#busca)<br/>
[* Cadastro](#cadastro)<br/>
[* Cardápio](#cardápio)<br/>
[* Carrinho](#carrinho)<br/>
[* Categoria](#categoria)<br/>
[* Configurações](#configurações)<br/>
[* Descobrir](#descobrir)<br/>
[* Endereço](#endereço)<br/>
[* Entrega](#entrega)<br/>
[* Entregador](#entregador)<br/>
[* Estrela](#estrela)<br/>
[* Favoritar Restaurante](#favoritar-restaurante)<br/>
[* Formas de Pagamento](#formas-de-pagamento)<br/>
[* Lista de Restaurante](#lista-de-restaurante)<br/>
[* Pagamento](#pagamento)<br/>
[* Pedido](#pedido)<br/>
[* Perfil](#perfil)<br/>
[* Prato](#prato)<br/>
[* Restaurante](#restaurante)<br/>
[* Usuário](#usuário)<br/>
[* Visitante](#visitante)<br/>

---

## * Adicional
[Voltar ao Índice](#Índice)

| NOME          | Adicional                                                               |
|---------------|-------------------------------------------------------------------------|
| NOÇÃO         | Acompanhamento, bebida ou sobremesa oferecido ao [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) junto ao [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) relacionado. |
| CLASSIFICAÇÃO | Objeto                                                                  |
| IMPACTO(S)    | 1 - Os adicionais são oferecidos pelo [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante). <br /> 2 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) acrescenta adicionais ao [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato). <br /> 3 - O [adicional](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#adicional) pode ser cobrado ou já estar incluso ao valor do [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato). <br /> |
| SINÔNIMO(S)   | Acompanhamento                                                             |

## * Aplicativo
[Voltar ao Índice](#Índice)

| NOME          | Aplicativo                                          |
|---------------|------------------------------------------------------|
| NOÇÃO         | Plataforma eletrônica na qual o [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) / [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) utiliza para [realizar um pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#realizar-pedido) do [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) que deseja comprar de um determinado [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante).  |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    |1 - Realiza a tarefa de mediador entre o [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) e o [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio). <br /> 2 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) acessa o aplicativo para realizar o [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#realizar-pedido) de seu [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato).<br />3 - Exibe as informações e [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) dos [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) cadastrados no [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo).<br />|
| SINÔNIMO(S)   | plataforma, Ifood |

## * Avaliação
[Voltar ao Índice](#Índice)

| NOME          | Avaliação                                                                   |
|---------------|-------------------------------------------------------------------------|
| NOÇÃO         |  Expressão da opinião pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) a respeito de um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) e/ou [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) por meio de [estrelas](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#estrela) adicionando um possível comentário. |
| CLASSIFICAÇÃO | Objeto                                                                  |
| IMPACTO(S)    | 1 - O [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) recebe a avaliação do [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio). <br /> 2 - O [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) exibe as médias das [avaliações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#avalia%C3%A7%C3%A3o) dos [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) cadastrados. <br /> 3 - Os [usuários](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) podem visualizar as [avaliações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#avalia%C3%A7%C3%A3o). <br /> 4 - O usuário só poderá avaliar um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) ou [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) caso tenha efetuado um [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido). <br /> |
| SINÔNIMO(S)   | Opinião                                                                  |

## * Busca
[Voltar ao Índice](#Índice)

| NOME          | Busca                         |
|---------------|------------------------------------------------------|
| NOÇÃO         | Procura feita pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) por um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) e/ou [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) específico.   |
| CLASSIFICAÇÃO | Objeto                                               |
| IMPACTO(S)    | 1 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) pode fazer a [busca](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca) por um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato)  e/ou [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) específico através de palavras-chave. <br /> 2 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) pode fazer a [busca](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca) utilizando os [filtros rápidos](link), para maior praticidade. <br /> 3 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) pode fazer a [busca](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca) utilizando os [filtros personalizados](link), para maior efetividade na escolha do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) e/ou [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) desejado. <br /> |
| SINÔNIMO(S)   | Procura, Pesquisa                             |

## * Cadastro
[Voltar ao Índice](#Índice)

| NOME          | Cadastro                                           |
|---------------|------------------------------------------------------|
| NOÇÃO         |  Registro das informações do [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio).   |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - Somente o [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) pode efetuar um [cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#cadastro). <br /> 2 - O [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) pode [efetuar o cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#cadastrar-se-no-ifood) usando o Facebook.<br /> 3 - O [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) pode [efetuar o cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#cadastrar-se-no-ifood) adicionando suas informações pessoais direto no [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). <br /> 4 - O [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante), após [efetuar o cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#cadastrar-se-no-ifood), torna-se [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e passa a ter acesso a mais funcionalidades. <br />   |
| SINÔNIMO(S)   | Registro  | 

## * Cardápio
[Voltar ao Índice](#Índice)

| NOME          | Cardápio                                                              |
|---------------|-------------------------------------------------------------------------|
| NOÇÃO         | Lista contendo todos os [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) de um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante), divididos em [categorias](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#categoria). |
| CLASSIFICAÇÃO | Objeto                                                                  |
| IMPACTO(S)    | 1 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) visualiza o [cardápio](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#card%C3%A1pio), bem como a descrição, o valor e a foto dos [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato). <br /> 2 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) pode selecionar o [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) desejado no [cardápio](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#card%C3%A1pio). <br /> 3 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) pode efetuar a [busca](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca) por um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) específico no [cardápio](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#card%C3%A1pio). <br /> |
| SINÔNIMO(S)   |           |

## * Carrinho
[Voltar ao Índice](#Índice)

| NOME          | Carrinho                                                          |
|---------------|----------------------------------------------------------------------------|
| NOÇÃO         | Página que reúne os [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) escolhidos pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio), suas respectivas quantidades, [adicionais](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#adicional) e valores. |
| CLASSIFICAÇÃO | Objeto                                                                     |
| IMPACTO(S)    | 1 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) [adiciona prato ao carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#adicionar-um-prato-ao-carrinho) <br /> 2 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) retira [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) do [carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#carrinho). <br /> 3 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode alterar a quantidade de um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) no carrinho. <br />  4 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode adicionar outros [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) ao carrinho. <br /> 5 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) visualiza o valor total do [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido), já incluso o valor da taxa de [entrega](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entrega). <br /> 6- O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) envia os [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) listados no [carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#carrinho) para a página de [pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pagamento) <br />                              |
| SINÔNIMO(S)   |                                                                        |

## * Categoria
[Voltar ao Índice](#Índice)

| NOME          | Categoria                                          |
|---------------|------------------------------------------------------|
| NOÇÃO         | Organização dos [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) em temas pré-definidos pelo [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante). |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - [Restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) escolhe as [categorias](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#categoria) que deseja em seu [cardápio](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#card%C3%A1pio).<br />2 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) escolhe uma das [categorias](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#categoria) para selecionar seu [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato).<br /> |
| SINÔNIMO(S)   |  Tipos |

## * Configurações
[Voltar ao Índice](#Índice)

| NOME          | Configurações                                           |
|---------------|------------------------------------------------------|
| NOÇÃO         | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode alterar os dados pessoais e gerais do [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo).  |
| CLASSIFICAÇÃO | Objeto                                              |
| IMPACTO(S)    | 2 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) acessa as configurações na aba de perfil. <br /> 2 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode editar seus dados pessoais. <br /> 3 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode visualizar e alterar os [endereços](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#endere%C3%A7o) anteriormente cadastrados. <br /> 4 -  O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode verificar se as suas [avaliações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#avalia%C3%A7%C3%A3o) realizadas anteriormente estão pendentes ou se já foram averiguadas pelo [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo).<br /> 5 -O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode sair do [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) .<br /> 6 -O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode sugerir [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) não cadastrados no [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) .<br />7 -O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode alterar as notificações que deseja receber.<br />8 -O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode limpar o histórico de [busca](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca).<br />8 -O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode acessar as informações de contato da equipe do [Ifood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo).<br />10 -O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) tem acesso ao termo de uso do [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo).<br /> |
| SINÔNIMO(S)   |                                  |

## * Descobrir
[Voltar ao Índice](#Índice)

| NOME          | Descobrir                                           |
|---------------|------------------------------------------------------|
| NOÇÃO         |  Organização já pré-definidas sugeridas pelo [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) dos [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) e/ou [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante).  |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) acessa a aba descobrir<br /> 2 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) visualiza os [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) e/ou [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) sugeridos pelo [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo).<br />3 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode fazer um [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) dos [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) sugeridos .<br />  4 - Os [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) e [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) sugeridos pelo [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) são organizados por temas pré-definidos.<br />|
| SINÔNIMO(S)   |                     | 

## * Endereço
[Voltar ao Índice](#Índice)

| NOME          | Endereço                                     |
|---------------|------------------------------------------------------|
| NOÇÃO         | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) registra o local de onde a [entrega](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entrega) será efetuada.  |
| CLASSIFICAÇÃO | Objeto                                      |
| IMPACTO(S)    | 1 - O [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) será entregue no local do endereço indicado pelo [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio).<br /> 2 - O [endereço](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#endere%C3%A7o) poderá ser alterado antes da efetivação do [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido).<br /> 3 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode cadastrar o [endereço](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#endere%C3%A7o) automaticamente usando o gps do smartphone.<br /> 4 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode cadastrar o [endereço](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#endere%C3%A7o) através do CEP.<br /> 5 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode complementar o [endereço](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#endere%C3%A7o) já cadastrado.<br /> 6 - O usuário pode selecionar o [endereço](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#endere%C3%A7o) já utilizado anteriormente, acessando o histórico de [endereço](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#endere%C3%A7o).<br /> |
| SINÔNIMO(S)   | localização |

## * Entrega
[Voltar ao Índice](#Índice)

| NOME          | Entrega                                    |
|---------------|------------------------------------------------------|
| NOÇÃO         | O [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) envia o [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) solicitado ao cliente atraves do [entregador](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador), e ele deverá levar até o [endereço](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#endere%C3%A7o) especificado pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio).  |
| CLASSIFICAÇÃO | Objeto                                      |
| IMPACTO(S)    | 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) recebe o [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido).<br /> 2 - O [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) recebe a solicitação do [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) feito pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio).<br /> 3 - O [entregador](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador) recebe o [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) feito pelo [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante), para que seja entregue ao [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio).<br /> |
| SINÔNIMO(S)   |                                |

## * Entregador
[Voltar ao Índice](#Índice)

| NOME          | Entregador                                    |
|---------------|------------------------------------------------------|
| NOÇÃO         | Pessoa que realiza a [entrega](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entrega) do pedido. |
| CLASSIFICAÇÃO | Sujeito                                      |
| IMPACTO(S)    | 1 - O [entregador](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador) recebe o [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante). <br /> 2 - O [entregador](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador) recebe o [pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pagamento) do [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio), caso o [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) opte pelo [pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pagamento) no ato da [entrega](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entrega). <br /> 3 - O [entregador](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador) encaminha o [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) para o [endereço](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#endere%C3%A7o) fornecido pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) que o realizou. <br /> 4 - O [entregador](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador) [entrega](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entrega) o [pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pagamento) recebido pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ao [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante), caso seja dinheiro em espécie. | 
| SINÔNIMO(S)   |                       |

## * Estrela
[Voltar ao Índice](#Índice)

| NOME          | Estrela                                           |
|---------------|------------------------------------------------------|
| NOÇÃO         | Ícone ao qual o [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) usa para avaliar um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante).   |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    |1 - A [avaliação](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#avalia%C3%A7%C3%A3o) das [estrelas](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#estrela) variam de 1 a 5.<br /> 2 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode avaliar um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) ou [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) utilizando [estrelas](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#estrela).<br/>3 -O [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) exibe a média das [estrelas](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#estrela) avaliadas pelos [usuários](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio).<br />|
| SINÔNIMO(S)   |   |

## * Favoritar Restaurante
[Voltar ao Índice](#Índice)

| NOME          | Favoritar Restaurante                                          |
|---------------|------------------------------------------------------|
| NOÇÃO         | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ao escolher um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) pode salvá-lo em seus favoritos. |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - O [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) favoritado é salvo no [perfil](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#perfil) do [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio).<br />2 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode visualizar os [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) salvos no seu [perfil](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#perfil) de [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio).<br />3 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode escolher um dos [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) favoritados para fazer o seu [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido). <br />  |
| SINÔNIMO(S)   |                                        |

## * Formas de pagamento
[Voltar ao Índice](#Índice)

| NOME          | Formas de pagamento                                  |
|---------------|------------------------------------------------------|
| NOÇÃO         | Meio ao qual o [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) escolhe uma das opções de [pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pagamento) dentro do [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) após escolher o [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) desejado seleciona "escolher forma de pagamento".<br /> 2 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode pagar utilizando o cartão de crédito/débito.<br />3 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode pagar utilizando tickets/vale refeição.<br />4 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode pagar utilizando dinheiro em espécie, no ato do recebimento do [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) feito pelo [entregador](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador).<br />5 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode utilizar o voucher(cupom de desconto), que concede desconto no valor total do [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido).<br />
| SINÔNIMO(S)  | | 

## * Lista de Restaurante
[Voltar ao Índice](#Índice)

| NOME          | Lista de Restaurantes                         |
|---------------|------------------------------------------------------|
| NOÇÃO         | O [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) exibe todos os [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante)  cadastrados da região do [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio).    |
| CLASSIFICAÇÃO | Objeto                                               |
| IMPACTO(S)    | 1 - O [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) exibe ao iniciar a lista dos restaurantes [cadastrados](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#cadastro) da região. <br />2 - O [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) pode escolher um dos [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) cadastrados para realização do [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido). <br />3 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) / [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) pode visualizar a média das [avaliações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#avalia%C3%A7%C3%A3o), a distância entre o [endereço](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#endere%C3%A7o) do [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e o [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante), e a média do tempo de [entrega](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entrega) do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante). <br /> |
| SINÔNIMO(S)   |                                              |

## * Pagamento
[Voltar ao Índice](#Índice)

| NOME          | Pagamento                                        |
|---------------|------------------------------------------------------|
| NOÇÃO         | Retribuição de um serviço prestado ao [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pelo [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). |
| CLASSIFICAÇÃO | Objeto                                            |
| IMPACTO(S)    | 1- O usuário pode optar fazer o [pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pagamento) pelo [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) ou pelo [entregador](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador).<br />2 - O [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) após escolher a [forma de pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#formas-de-pagamento) aguarda a [entrega](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entrega) do [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido).<br />3 - O [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) que opte a [forma de pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#formas-de-pagamento) pelo [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo), apenas aguarda a [entrega](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entrega) realizada pelo [entregador](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador).<br />4 - O [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) que opte a [forma de pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#formas-de-pagamento) no dinheiro em espécie, aguarda a [entrega](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entrega) para que assim o pagamento seja efetivado direto com o [entregador](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador). |
| SINÔNIMO(S)  | [Realizar pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#realizar-pagamento). |  

## * Pedido
[Voltar ao Índice](#Índice)

| NOME          | Pedido                                           |
|---------------|------------------------------------------------------|
| NOÇÃO         | Engloba a escolha do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) e a do [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) até o [pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pagamento) realizado pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio).   |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - O [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) escolhe o [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) desejado. <br /> 2 - O [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) escolhe o [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) desejado. <br /> 3 - O [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) envia o [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) para o [carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#carrinho). <br /> 4 - O [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) escolhe a [forma de pagamento](#Formadepagamento). <br /> 5 - O [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) aguarda a [entrega](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entrega) do [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) realizado pelo [entregador](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador). <br />|
| SINÔNIMO(S)   |                                     | 

## * Perfil
[Voltar ao Índice](#Índice)

| NOME          | Perfil                                           |
|---------------|------------------------------------------------------|
| NOÇÃO         | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode visualizar todos os [restaurantes favoritados](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#favoritar-restaurante) e alterar as [configurações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#configura%C3%A7%C3%B5es) do [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) e pessoais.  |
| CLASSIFICAÇÃO | Objeto                                              |
| IMPACTO(S)    | 1 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) acessa a aba "Eu" para visualizar as informações do perfil. <br />1 - Visualizar os [restaurantes favoritados](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#favoritar-restaurante). <br /> 1 - Acessar qualquer [restaurantes favoritados](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#favoritar-restaurante). <br /> 3 - Acessar as [configurações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#configura%C3%A7%C3%B5es) do [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) e pessoais. <br /> |
| SINÔNIMO(S)   |                                  |

## * Prato
[Voltar ao Índice](#Índice)

| NOME          | Prato                                                               |
|---------------|-------------------------------------------------------------------------|
| NOÇÃO         | Refeições oferecidas por um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) listadas em seu [cardápio](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#card%C3%A1pio). |
| CLASSIFICAÇÃO | Objeto                                                                  |
| IMPACTO(S)    | 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) [adiciona prato ao carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#adicionar-um-prato-ao-carrinho). <br /> 2 -Os [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) são organizados em [categorias](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#categoria). <br /> 2 - Os [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) têm descrições que podem ser visualizadas pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante). <br />3 - Os [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) possuem preços. <br />||
| SINÔNIMO(S)   | Refeição                                                                  |

## * Restaurante
[Voltar ao Índice](#Índice)

| NOME          | Restaurantes                         |
|---------------|-------------------------------------------|
| NOÇÃO         |  São empresas que estão cadastrados no [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) e que oferecem serviços alimentícios e delivery. |
| CLASSIFICAÇÃO | Sujeito                                               |
| IMPACTO(S)    | 1 - O [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) é exibido dentro na [lista de restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#lista-de-restaurante).<br />2 - O [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) exibe a sua média de [avaliação](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#avalia%C3%A7%C3%A3o), o tempo médio de [entrega](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entrega) e a distância entre ele e o [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio). <br />  3 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode realizar a [avaliação](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#avalia%C3%A7%C3%A3o) do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante). <br /> 4 - O [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) exibe as informações dos horários de funcionamento e as [formas de pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#formas-de-pagamento). <br />|
| SINÔNIMO(S)   |      estabelecimento, empresa                     |

## * Usuário
[Voltar ao Índice](#Índice)

| NOME          | Usuário                                              |
|---------------|------------------------------------------------------|
| NOÇÃO         | Pessoa que utiliza as funcionalidades e está cadastrado no sistema.    |
| CLASSIFICAÇÃO | Sujeito                                              |
| IMPACTO(S)    | 1 - [Usuário](#Usuário) pode realizar um [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) <br /> 2 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) realiza a [avaliação](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#avalia%C3%A7%C3%A3o) do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante)e/ou [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato).<br /> 3 - O [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode  visualizar o histórico de [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) <br/> 4 - O [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode  [favoritar os restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#favoritar-restaurante) e visualizamos em seu [perfil](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#perfil). <br /> 5 - O [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode editar as suas [configurações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#configura%C3%A7%C3%B5es) pessoais.<br />6 - O [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode fazer tudo que o [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) faz.<br /> |
| SINÔNIMO(S)   |         cliente                                             |

## * Visitante
[Voltar ao Índice](#Índice)

| NOME          | Visitante                                            |
|---------------|------------------------------------------------------|
| NOÇÃO         | Pessoa que não possui [cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#cadastro) no [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo).     |
| CLASSIFICAÇÃO | Sujeito                                              |
| IMPACTO(S)    | 1 - [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) [cadastra-se no iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#cadastrar-se-no-ifood) <br /> 2 - O [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) pode registrar um [endereço](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#endere%C3%A7o) / local<br />3 - O [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) pode visualizar uma [lista de restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#lista-de-restaurante).<br />4 - O [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) efetuar uma [busca](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca) por [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) e/ou [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante).<br />5 - O [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) pode selecionar um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante).<br />6 - O [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) pode selecionar um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato).<br />7 - O [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) pode acrescentar adicionais ao [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato).<br />8 - [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) [adiciona prato ao carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#adicionar-um-prato-ao-carrinho) <br />9 - O [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) pode acessar o [descobrir](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#descobrir).<br /> |
| SINÔNIMO(S)   |      |
