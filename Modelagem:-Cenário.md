### Histórico de Revisões

|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|07/04/2018|   0.1    |  Criação do documento |  Bruno Dantas, Diego Resende, João Vitor e Victor Gomide  |

## Cenários Geral.
Aqui estão listados e descritos os cenários que não necessitam de especificação de Ator.

###### Acessar a o Aplicativo do Ifood

| Título    	| Acessar o aplicativo do Ifood |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Acessar a plataforma mobile de forma eficiente |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o aplicativo instalado no aparelho <br/> Pós condição 1 - Acesso com sucesso <br/>|
| Atores | [Usuário]() e [visitante]() |
| Recursos | 1 - Acesso à Internet |
| Episódios | [Usuário]() e/ou [visitante]() inicia seu aparelho <br/> [usuário]() e/ou [visitante]() instala o aplicativo no aparelho <br/> [usuário]() e/ou [visitante]() inicia o aplicativo com  sucesso no aparelho <br/> |
| Restrição | 1 - conexão com a internet estável <br/> 2 - Memória disponível no aparelho |
| Exceção | 1 - Problema de conexão com a internet pelo [usuário]() e/ou [visitante]() <br/> 2 - Problema no servidor pelo iFood |

<br/>



###### Cadastrar-se no iFood

| Título    	| Cadastrar-se no ifood |
| ----------- | ----------------------------------------------------------------------------- |
|  Objetivo   | Realizar cadastro no iFood |
|  Contexto   | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré condição 1 - Possuir acesso na internet  <br/> Pré condição 2 - Ter aplicativo instalado no aparelho|
|  Atores     | [Visitante]() |
|  Recursos   | 1 - Acesso à internet <br/> 2 - Email válido / número de celular válido / conta existente no facebook <br/> 3 - Aplicativo instalado |
|  Episódio 1 | [Visitante]()  [acessa ifood pelo aplicativo]() <br/> [Visitante]() clica no botão "Entrar ou cadastrar" <br/> [Visitante]() clica no botão "Entrar com o facebook" <br/> [Visitante]() é redirecionado para o facebook <br/> [Visitante]() realiza login no facebook <br/> [Visitante]() é cadastrado com sucesso <br/> 
|  Restrição  | 1 - Falta de conexão com a internet  <br/> 2 - [Visitante]() sem conta existente no facebook |
|  Exceção    | 1 - Queda/Falta de conexão por parte do [visitante]() e do iFood </br> |
|  Episódio 2 | [Visitante]()  acessa ifood pelo aplicativo </br> [Visitante]() clica no botão "Entrar ou cadastrar" </br> [Visitante]() clica no botão "Quero me cadastrar" </br> [Visitante]() preenche os dados necessários <br/> [Visitante]() é cadastrado com sucesso |
|  Restrição  | 1 - Falta de conexão com a internet  <br/> 2 - [Visitante]() e possui email já cadastrado |
|  Exceção    | 1 - Queda/Falta de conexão por parte do visitante e do iFood <br/> |


<br/>
<br/>
<br/>

## Cenários de usuário
Aqui estão listados e descritos os cenários que o Ator [Usuário]() pode realizar.

###### Adicionar um aos favoritos

| Título    	| Adicionar um restaurante aos favoritos |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Adicionar um restaurante à lista de favoritos na plataforma do Ifood. |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré condição 1 - Estar cadastrado no Ifood. <br/> Pré condição 2 - Estar na página do restaurante que deseja favoritar. <br/> Pós condição - Restaurante adicionado à lista de favoritos |
| Atores    	| Usuário |
| Recursos  	| 1 - Acesso à internet. <br/> 2 - Cadastro validada no Ifood. |
| Episódios 	| [Usuário]() acessa o aplicativo do Ifood. <br/> [Usuário]() busca e acessa a página do restaurante que deseja favoritar. <br/> [Usuário]() clica no botão "Favoritar à restaurante", que possui a forma de um coração. <br/> Restaurante é adicionado à sua lista de favoritos. |
| Restrição 	| 1 - [Usuário]() não logado <br/> 2 - [Usuário]() sem conta validada. <br/> 3 - Falta de conexão com a internet |
| Exceção   	| 1 - Queda/Falta de conexão por parte do [usuário]() ou do Ifood. |

<br/>
<br/>


###### Realizar pagamento

| Título | Realizar pagamento |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Realizar o pagamento dos pedidos que estão no carrinho |
| Contexto | Local - Qualquer local <br/> Tempo - Horário em que o restaurante estiver aberto <br/> Pré condição 1 - Adicionar lanche no carrinho <br/>  Pós Condição 1 - Pagamento ter sido realizado com sucesso. |
| Atores   | [Usuário]() |
| Recursos | 1 - Acesso à internet <br/> 2 - Conta no iFood validada <br/> 3 - Meio de pagamento válido |
| Episódios | [Usuário]() seleciona método de pagamento (pelo iFood ou entregador)<br/> [Usuário]() insere os dados de pagamento <br/> [Usuário]() tem o pagamento realizado com sucesso |
| Restrições | 1 - [Usuário]() não cadastrado no sistema, ou seja, como [visitante]() <br/> 2 - [Usuário]() não possui forma de pagamento válida aceita pelo restaurante ou aplicativo <br/> 3 - [Usuário]() não possui conexão com a internet |
| Exceções | 1 - [Usuário]() tem a forma de pagamento inserida recusada |  

<br/>
