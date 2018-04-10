### Histórico de Revisões

|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|07/04/2018|   0.1    |  Criação do documento |  Bruno Dantas, Diego Resende, João Vitor e Victor Gomide  |
|08/04/2018|   0.2    |  Adição de mais cenários |  Bruno Dantas, Diego Resende, João Vitor e Victor Gomide |
|09/04/2018|   0.2.1    |  Adição de mais cenários |  Martha Dantas                                         |
|09/04/2018|   0.2.2    |  Adição de mais links com léxico |  João Vitor                                    |
|09/04/2018|   0.3      |  Adição de subcenários |  João Vitor                                              |
|10/04/2018|   0.3.1    |  Adição de cenario e Subcenários | Martha Dantas                                 |  

## Cenários Gerais
Aqui estão listados e descritos os cenários que não necessitam de especificação de Ator.

###### Acessar o Aplicativo do Ifood

| Título    	| Acessar o aplicativo do Ifood |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Acessar a plataforma mobile de forma eficiente |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o aplicativo instalado no aparelho <br/> Pós condição 1 - Acesso com sucesso <br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
| Recursos | 1 - Acesso à Internet |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) inicia seu aparelho <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) instala o aplicativo no aparelho <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) inicia o aplicativo com  sucesso no aparelho <br/> |
| Restrição | 1 - Conexão com a internet estável <br/> 2 - Memória disponível no aparelho |
| Exceção | 1 - Problema de conexão com a internet pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) <br/> 2 - Problema no servidor pelo iFood |

<br/>

###### Visualizar Perfil de um Restaurante

| Título    	| Visualizar perfil de um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Visualizar [cardápio](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#card%C3%A1pio), [avaliações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#avalia%C3%A7%C3%A3o) e informações sobre um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o aplicativo instalado no aparelho <br/> Pré-condição 3 - Perfil do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) existir no aplicativo<br/> Pós condição 1 - Cardápio, abas de avaliações e informações são mostradas na tela <br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
| Recursos | 1 - Acesso à Internet <br> 2- Possuir o aplicativo iFood no celular |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) [acessa o aplicativo do iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#acessar-o-aplicativo-do-ifood) <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante)|
| Restrição | 1 - Conexão com a internet estável |
| Exceção | 1 - Problema de conexão com a internet pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |

<br/>


###### Adicionar um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) ao carrinho

| Título    	| Adicionar um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) ao carrinho |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Adicionar um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) ao carrinho de compras na plataforma do Ifood. |
| Contexto  	| Local - Qualquer local <br/> Tempo - Horário em que o [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) que se  deseja adicionar um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) de seu cardápio esteja aberto  <br/> Pré condição - Estar na página do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) que deseja adicionar um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) ao carrinho. <br/> Pós condição - [Prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) adicionado ao carrinho |
| Atores    	| [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante)|
| Recursos  	| 1 - Acesso à internet. <br/> 2- Possuir o aplicativo iFood no celular <br/> |
| Episódios 	| [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) [busca um restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#buscar-restaurante) / [visualiza perfil de um restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#visualizar-perfil-de-um-restaurante) que deseja adicionar um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) ao carrinho. <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona o [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) e os [adicionais](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#adicional) a serem incluídos ao [carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#carrinho). <br/>[Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) clica no botão "Adicionar ao carrinho".<br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) tem o [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) selecionado adicionado ao carrinho.|
| Restrição 	| 1 - Falta de conexão com a internet |
| Exceção   	| 1 - Queda/Falta de conexão por parte do [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou do Ifood. |

<br/>

###### Buscar [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante)

| Título    	| Buscar [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Encontrar com mais rapidez e precisão um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) ou prato específico |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o aplicativo instalado no aparelho <br/> Pós condição 1 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) recebe os resultados referentes à sua [busca](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca)<br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante)|
| Recursos | 1 - Acesso à internet |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) acessa o campo de pesquisa <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) insere palavras-chave de sua pesquisa <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona um dos resultados <br/> |
| Restrição | 1 - Conexão com a internet estável <br/> |
| Exceção | 1 - Problema de conexão com a internet pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |

<br/>

###### Cadastrar-se no iFood

| Título    	| Cadastrar-se no ifood |
| ----------- | ----------------------------------------------------------------------------- |
|  Objetivo   | Realizar [cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#cadastro) no iFood |
|  Contexto   | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré condição 1 - Possuir acesso na internet  <br/> Pré condição 2 - Ter aplicativo instalado no aparelho|
|  Atores     | [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
|  Recursos   | 1 - Acesso à internet <br/> 2 - Email válido / número de celular válido / conta existente no facebook <br/> 3 - Aplicativo instalado |
|  Episódio 1 | [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante)  [acessa ifood pelo aplicativo]() <br/> [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) clica no botão "Entrar ou cadastrar" <br/> [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) clica no botão "Entrar com o facebook" <br/> [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) é redirecionado para o facebook <br/> [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) realiza login no facebook <br/> [Visitante]() é cadastrado com sucesso <br/> 
|  Restrição  | 1 - Falta de conexão com a internet  <br/> 2 - [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) sem conta existente no facebook |
|  Exceção    | 1 - Queda/Falta de conexão por parte do [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) e do iFood </br> |
|  Episódio 2 | [Visitante]()  acessa ifood pelo aplicativo </br> [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) clica no botão "Entrar ou cadastrar" <br/> [Visitante]() clica no botão "Quero me cadastrar" <br/> [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) preenche os dados necessários <br/> [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) é cadastrado com sucesso |
|  Restrição  | 1 - Falta de conexão com a internet  <br/> 2 - [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) e possui email já cadastrado |
|  Exceção    | 1 - Queda/Falta de conexão por parte do [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) e do iFood <br/> |

<br/>

###### Descobrir

| Título    	| Acessar o Descobrir |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Acessar a aba de [descobrir](#descobrir) para visualizar as categorias em que os [pratos](#Pratos) estão organizados |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Acessar o aplicativo <br/> Pré-condição 2 - Ter a localização cadastrada <br/> Pós-condição 1 - O [usuário](#usuário) e/ou [visitante](#visitante) visualizar as categorias com os [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) da região <br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
| Recursos | 1 - Acesso à Internet <br/> 2 - Acesso à localização do aparelho <br/> |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) acessa a aba descobrir do aplicativo <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona a categoria desejada <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) [realiza o pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#realizar-pedido) <br/> |
| Restrição | 1 - Possuir o aplicativo instalado <br/> 2 - Ter a localização cadastrada no aplicativo |
| Exceção | 1- [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) não ter localização cadastrada <br/> |

<br/>

###### Filtros de [Busca](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca)

| Título    	| Filtros de [Busca](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca) |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Tornar a [busca](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca) ainda mais precisa |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o aplicativo instalado no aparelho <br/> Pós condição 1 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) recebe os resultados referentes à sua [busca](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca)<br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante)|
| Recursos | 1 - Acesso à internet |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona um ou mais filtros <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona um dos resultados <br/> |
| Restrição | 1 - Conexão com a internet estável <br/> |
| Exceção | 1 - Problema de conexão com a internet pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |

<br/>
<br/>
<br/>

## Cenários de Usuário
Aqui estão listados e descritos os cenários que o Ator [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) pode realizar.

###### Fazer login

| Título    	| Fazer login |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Entrar no perfil de usuário para utilizar as funcionalidades exclusivas para usuários. |
| Contexto  	| Local - Qualquer local. <br/> Tempo - A qualquer horário.  <br/> Pré-condição 1 - Ter o aplicativo Ifood instalado. <br/> Pré-condição 2 - Estar cadastrado no Ifood. <br/> Pos-condição 1 - Perfil de usuário ser mostrado na tela.|
| Atores    	| [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |
| Recursos  	| 1 - Acesso à internet.  |
| Episódios 	| [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) acessa o aplicativo do Ifood. <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão "Entrar ou Cadastrar". <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão [Entrar com facebook](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#entrar-com-o-facebook) ou <br/> [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão [Entrar com Número do Celular](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#entrar-com-n%C3%BAmero-do-celular) ou <br/> [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão [Entrar Usando Email e Senha](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#entrar-usando-email).| 
| Restrição 	| 1 - Falta de conexão com a internet. |
| Exceção   	| 1 - Queda/Falta de conexão por parte do [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou do Ifood. |

<br/>

###### Entrar com o Facebook

| Título      | Entrar com o Facebook |
| ----------- | ----------------------------------------------------------------------------- |
|  Objetivo   | Realizar login, com o Facebook, no IFood. |
|  Contexto   | Local - Qualquer local. <br/> Tempo - A qualquer horário.  <br/> Pré condição 1 - Possuir acesso na internet. <br/> Pré condição 2 - Possuir conta no Facebook.|
|  Atores     |  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio). |
|  Recursos   | 1 - Acesso à internet.|
|  Episódios  |  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão "Entrar com o facebook". <br/>  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é redirecionado para o Facebook. <br/>  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) realiza login no Facebook. <br/>  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) permite o Ifood a utilizar suas informações do Facebook. <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é redirecionado para o seu perfil. 
|  Restrição  | 1 - Falta de conexão com a internet.  <br/> 2 -  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) sem conta existente no Facebook. |
|  Exceção    | 1 - Queda/Falta de conexão por parte do  [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e do iFood. |

<br/>

###### Entrar com Número do Celular

| Título      | Entrar com Número do Celular |
| ----------- | ----------------------------------------------------------------------------- |
|  Objetivo   | Realizar login, com o número do celular, no IFood. |
|  Contexto   | Local - Qualquer local. <br/> Tempo - A qualquer horário.  <br/> Pré condição 1 - Possuir acesso na internet. <br/> Pré condição 2 - Estar usando o aplicativo para celular.|
|  Atores     |  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio). |
|  Recursos   | 1 - Acesso à internet.|
|  Episódios  |  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão "Entrar com o Número do Celular". <br/>  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é redirecionado para uma aba onde escolhe o DDI do país e digita o seu número de celular. <br/>  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) recebe uma sms no número de celular informado com um código de login. <br/>  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é redirecionado para uma aba no Ifood para inserir o código recebido. <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é redirecionado confirmação de email cadastrado.<br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é redirecionado para o seu perfil.
|  Restrição  | 1 - Falta de conexão com a internet.  <br/> 2 -  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) não estar usando aplicativo para smartphones |
|  Exceção    | 1 - Queda/Falta de conexão por parte do  [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e do iFood. |

<br/>

###### Entrar Usando Email

| Título      | Entrar Usando Email |
| ----------- | ----------------------------------------------------------------------------- |
|  Objetivo   | Realizar login, usando email, no IFood. |
|  Contexto   | Local - Qualquer local. <br/> Tempo - A qualquer horário.  <br/> Pré condição 1 - Possuir acesso na internet.|
|  Atores     |  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio). |
|  Recursos   | 1 - Acesso à internet.|
|  Episódios  |  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão "Entrar Usando Email". <br/>  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é redirecionado para uma aba onde insere o seu email e senha. <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é redirecionado para o seu perfil.
|  Restrição  | 1 - Falta de conexão com a internet. |
|  Exceção    | 1 - Queda/Falta de conexão por parte do  [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e do iFood. |

<br/>

###### Adicionar um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) aos favoritos

| Título    	| Adicionar um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) aos favoritos |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Adicionar um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) à lista de favoritos na plataforma do Ifood. |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré condição 1 - Estar cadastrado no Ifood. <br/> Pré condição 2 - Estar na página do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) que deseja favoritar. <br/> Pós condição - [Restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) adicionado à lista de favoritos |
| Atores    	| [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |
| Recursos  	| 1 - Acesso à internet. <br/> 2 - [Cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#cadastro) validado no Ifood. |
| Episódios 	| [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) acessa o aplicativo do Ifood. <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) [busca](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca) e acessa a página do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) que deseja favoritar. <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão "Favoritar à [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante)", que possui a forma de um coração. <br/> [Restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) é adicionado à sua lista de favoritos. |
| Restrição 	| 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) não logado <br/> 2 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) sem conta validada. <br/> 3 - Falta de conexão com a internet |
| Exceção   	| 1 - Queda/Falta de conexão por parte do [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou do Ifood. |

<br/>

###### Perfil

| Título    	| Perfil |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Visualizar e editar a informações pessoais e as informações durante o uso do aplicativo |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Acessar o aplicativo <br/> Pré-condição 2 - Ter [cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#cadastro) no aplicativo <br/> Pós condição 1 - O [usuário](#usuário) visualiza e edita as configurações pessoais <br/> |
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |
| Recursos | 1 - Acesso à Internet <br/> 2 - Possuir [cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#cadastro) <br/> |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) realiza o login no aplicativo <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) acessa a aba do perfil <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) visualiza o histórico de pedidos <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) acessa as configurações <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) edita dados pessoais <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) configura o aplicativo <br/> |
| Restrição | 1 - Possuir o aplicativo instalado <br/> 2 - Possuir [cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#cadastro) no aplicativo |
| Exceção | 1- [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) não possuir [cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#cadastro) no aplicativo <br/> |

<br/>

###### Realizar pagamento

| Título | Realizar pagamento |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Realizar o pagamento dos pedidos que estão no carrinho |
| Contexto | Local - Qualquer local <br/> Tempo - Horário em que o [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) estiver aberto <br/> Pré condição 1 - Adicionar lanche no carrinho <br/>  Pós Condição 1 - Pagamento ter sido realizado com sucesso. |
| Atores   | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |
| Recursos | 1 - Acesso à internet <br/> 2 - Conta no iFood validada <br/> 3 - [Forma de pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#formas-de-pagamento) válida |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) seleciona método de pagamento (pelo iFood ou [entregador](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador))<br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) insere os dados de pagamento <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) tem o pagamento realizado com sucesso |
| Restrições | 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) não cadastrado no sistema, ou seja, como [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) <br/> 2 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) não possui [forma de pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#formas-de-pagamento) válida aceita pelo [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) ou aplicativo <br/> 3 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) não possui conexão com a internet |
| Exceções | 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) tem a [forma de pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#formas-de-pagamento) inserida recusada |  

<br/>

###### Realizar Pedido

| Título | Realizar Pedido |
| -------- | ------------------------------------------------------------------------------- |
| Objetivo | Concluir as etapas de escolha de [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) e de [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) com seus [adicionais](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#adicional), assim como o [realizar pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#realizar-pagamento).|
| Contexto | Local - Qualquer local <br/> Tempo - Horário em que o [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) estiver aberto <br/> Pré condição 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) estar logado no sistema <br/> Pré condição 2 - [Adicionar prato ao carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#adicionar-um-prato-ao-carrinho) <br/> Pós Condição 1 - [Entrega](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entrega) do [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) pedido realizada pelo [entregador](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador). |
| Atores   | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [Entregador]((https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador)) |
| Recursos | 1 - Acesso à internet <br/> 2 - Conta no iFood validada <br/> 3 - [Forma de pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#formas-de-pagamento) válido |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) [realiza pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#realizar-pagamento) |
| Restrições | 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) não cadastrado no sistema, ou seja, como [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) <br/> 2 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) não possui [forma de pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#formas-de-pagamento) válida aceita pelo [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) ou aplicativo <br/> 3 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) não possui conexão com a internet |
| Exceções | 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) tem a [forma de pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#formas-de-pagamento) inserida recusada. |  

<br/>

###### Histórico de Pedidos

| Título    	| Histórico de [pedidos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Visualizar histórico de [pedidos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) realizados pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)|
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o aplicativo instalado no aparelho <br/> Pré-condição 3 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) estar logado <br/> Pré-condição 4 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) já ter realizado algum [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) <br/> Pós condição 1 - Histórico de [pedidos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) é mostrado na tela <br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |
| Recursos | 1 - Acesso à Internet <br> 2- Possuir o aplicativo iFood no celular |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) inicia o aplicativo com  sucesso no aparelho <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) seleciona a aba "Pedidos"|
| Restrição | 1 - Conexão com a internet estável |
| Exceção | 1 - Problema de conexão com a internet pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |

<br/>



