# Histórico de Versão
|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|  17/04/2018  | 0.1 | Abertura do documento | João Vitor  |
|  17/04/2018  | 0.2 | Adicionando as especificações dos casos de uso  | Lucas Gomes  |
|  27/05/2018  | 0.3 | Adicionando a ata de reunião | Paulo Lopes |
|  05/06/2018  | 1.0 | Atualização das especificações de casos de Uso | Martha Dantas, Paulo Lopes |
---
#### Pré-Rastreabilidade
* [Ata de reunião](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Ata-de-Reuni%C3%A3o:-Especifica%C3%A7%C3%A3o-de-Uso)
---
## Índice
  [UC01 - Cadastrar-se no iFood.](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#1-uc01---cadastrar-se-no-ifood)<br />
  [UC02 - Visualizar o descobrir.](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#2-uc02---visualizar-o-descobrir)<br />
  [UC03 - Visualizar o Menu de Configurações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#3-uc03---visualizar-o-menu-de-configura%C3%A7%C3%B5es)<br />
  [UC04 - Buscar restaurante ou prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#4-uc04---buscar-restaurante-ou-prato)<br />
  [UC05 - Configurar outras notificações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#5-uc05---configurar-outras-notifica%C3%A7%C3%B5es)<br />
  [UC06 - Visualizar avaliações de restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#6-uc06---visualizar-avalia%C3%A7%C3%B5es-de-restaurantes)<br />
  [UC07 - Sugerir restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#7-uc07---sugerir-restaurante)<br />
 [UC08 - Recomendar restaurante (via lista de restaurantes)](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#8-uc08--recomendar-restaurantevia-lista-de-restaurantes)<br />
  [UC09 - Adicionar restaurante aos favoritos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#9-uc09---adicionar-um-restaurante-aos-favoritos)<br />
  [UC10 - Trocar endereço](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#10-uc10---trocar-endere%C3%A7o)<br />
  [UC11 - Adicionar um prato ao carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#11-uc11---adicionar-um-prato-ao-carrinho)<br />
  [UC12 - Realizar Pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#12-uc12--realizar-pedido)<br />
  [UC13 - Realizar Pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#13-uc13---realizar-pagamento)<br />
  [UC14 - Deslogar do aplicativo do iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#14-uc14---deslogar-do-aplicativo-do-ifood)<br />
  [UC15 - Visualizar histórico de pedidos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#15-uc15---visualizar-hist%C3%B3rico-de-pedidos)
<br />
<br />
## 1. UC01 - Cadastrar-se no iFood
[Voltar ao Índice](#Índice)
### 1.1 Descrição
Este caso de uso refere-se à criação uma conta pessoal por cada [visitante]().
### 1.2 Ator Principal
Visitante
### 1.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
### 1.4 Pós-condições
- Criação de conta pessoal por conta do visitante no iFood
### 1.5 Fluxo de Eventos
#### 1.5.1 Fluxo principal
<ol>
    <li>1. Visitante acessa o aplicativo do iFood</li>
    <li>2. Visitante clica no menu ícone "Eu"</li>
    <li>3. Visitante clica em "Entrar ou cadastrar"</li>
    <li>4. Visitante clica em "Quero me cadastrar"</li>
    <li>5. Visitante clica em "Entrar com o Facebook"[FA01] [FA02]</li>
    <li>6. Visitante é redirecionado para o Facebook _caso esteja logado em sua conta do Facebook o visitante já é cadastrado no iFood_</li>
    <li>7. Visitante realiza login no Facebook</li>
    <li>8. Visitante permite o iFood utilizar suas informações do Facebook</li>
    <li>9. Visitante é redirecionado para seu perfil</li>
</ol>
<br />
#### 1.5.2 Fluxo Alternativo FA01: Entrar com número de celular
<ol>
    <li>1. Visitante clica no botão "Entrar com o Número do Celular".[FE01]</li>
    <li>2. Visitante é redirecionado para uma aba onde escolhe o DDI do país e digita o seu número de celular.</li>
    <li>3. Visitante recebe uma sms no número de celular informado com um código de login.</li>
<li>4. Visitante é redirecionado para uma aba no Ifood para inserir o código recebido.</li>
    <li>5. Visitante é redirecionado para o seu perfil.</li>
</ol>
#### 1.5.3 Fluxo Alternativo FA02: Entrar com email
<ol>
    <li>1. Visitante preenche os campos: nome, telefone, email e senha. [FE01]</li>
    <li>2. Visitante clica em "Criar conta".</li>
    <li>3. Visitante recebe mensagem de criação de conta no iFood em seu email.</li>
    <li>4. Visitante é redirecionado para o seu perfil.</li>
</ol>
#### 1.5.4 Fluxo de Exceção FE01: Campos preenchidos incorretamente
<ol>
    <li>1. Visitante preenche os campos de forma incorreta</li>
    <li>2. O campo é limpo</li>
    <li>4. Volta para os passos 1 do [FA01] ou 2 do [FA02].</li>
</ol>
<br />
<br />

## 2 UC02 - Visualizar o descobrir
[Voltar ao Índice](#Índice)
### 2.1 Descrição
Este caso de uso refere-se ao acesso do filtro descobrir pelo [visitante]() ou [usuário]().
### 2.2 Ator Principal
[Visitante]()/[usuário]()
### 2.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
### 2.4 Pós-condições
- Visualização da lista sugerida pelo iFood com o filtro descobrir
### 2.5 Fluxo de Eventos
#### 2.5.1 Fluxo principal
<ol>
    <li>1. Visitante acessa o aplicativo do iFood</li>
    <li>2. Visitante clica no menu ícone "Descobrir"</li>
    <li>3. Visitante é redirecionado para lista sugerida pelo iFood com o filtro descobrir[FE01]</li>
</ol>
<br />
#### 2.5.2 Fluxo de Exceção FE01: Lista sugerida pelo iFood não é mostrada corretamente
<ol>
    <li>1. Visitante recarrega aplicativo.</li>
    <li>2. Volta para o passo 2 do fluxo principal</li>
</ol>
<br />
<br />

## 3 UC03 - Visualizar o menu de configurações
[Voltar ao Índice](#Índice)
### 3.1 Descrição
Este caso de uso refere-se ao acesso do menu de configurações pelo [visitante]() ou [usuário]().
### 3.2 Ator Principal
[Visitante]()/[usuário]()
### 3.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
### 3.4 Pós-condições
- Visualização do menu de configurações pessoais
### 3.5 Fluxo de Eventos
#### 3.5.1 Fluxo principal
<ol>
    <li>1. Visitante ou usuário acessa o aplicativo do iFood</li>
    <li>2. Visitante ou usuário clica no ícone "Eu"</li>
    <li>3. Visitante ou usuário [FE01]</li>
    <li>4. Usuário clica no botão "configurações", que possui a forma de uma engrenagem.</li>
    <li>5. Menu de configurações é acessado com sucesso</li>
</ol>
<br />
#### 3.5.2 Fluxo de Exceção FE01: Menu de configurações não é carregado
<ol>
    <li>1. Visitante recarrega aplicativo.</li>
    <li>2. Volta para o passo 2 do fluxo principal</li>
</ol>
<br />
<br />

## 4 UC04 - Buscar restaurante ou prato
[Voltar ao Índice](#Índice)
### 4.1 Descrição
Este caso de uso refere-se a busca de restaurante ou prato pelo [visitante]() ou [usuário]().
### 4.2 Ator Principal
[Visitante]()/[usuário]()
### 4.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
### 4.4 Pós-condições:
- Visualização dos restaurantes ou pratos pesquisados
### Fluxo de Eventos
#### 4.5.1 Fluxo principal
<ol>
    <li>1. Visitante ou usuário acessa o aplicativo do iFood</li>
    <li>2. Visitante ou usuário acessa o campo de pesquisa</li>
    <li>3. Visitante ou usuário insere palavras-chave de sua pesquisa[FA01]</li>
    <li>4. Visitante ou usuário visualiza o restaurante ou prato resultante ou da pesquisa[FE01]</li>
</ol>
<br />
#### 4.5.2 Fluxo de Exceção FE01: Prato ou resultante não existente
<ol>
    <li>1. Visitante ou usuário recebe mensagem da inexistência do prato ou restaurante.</li>
    <li>2. Volta para o passo 2 do fluxo principal</li>
</ol>
#### 4.5.3 Fluxo Alternativo FA01: O visitante ou usuário desiste da pesquisa
<ol>
    <li>1. Visitante ou usuário não confirma a pesquisa de restaurante ou prato.</li>
    <li>2. O restaurante ou prato não é pesquisado</li>
</ol>
<br />
<br />

## 5 UC05 - Configurar outras notificações
[Voltar ao Índice](#Índice)
### 5.1 Descrição
Este caso de uso refere-se a configuração de outra notificação pelo [usuário]().
### 5.2 Ator Principal
[usuário]()
### 5.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
- Possuir conta no iFood
### 5.4 Pós-condições
- Configurações de outras notificações por parte do usuário
### 5.5 Fluxo de Eventos
#### 5.5.1 Fluxo principal
<ol>
    <li>1. Visitante ou usuário acessa o aplicativo do iFood</li>
    <li>2. Visitante ou usuário clica no ícone "Eu"</li>
    <li>3. Visitante ou usuário [FE01]</li>
    <li>4. Usuário clica no botão "configurações", que possui a forma de uma engrenagem.</li>
    <li>5. Usuário clica em "notificações"</li>
    <li>6. Usuário ativa ou desativa as "notificações"</li>
</ol>
<br />
## 6 UC06 - Visualizar avaliações de restaurantes
[Voltar ao Índice](#Índice)
### 6.1 Descrição
Permite que o usuário e/ou visitante  possa visualizar todas as avaliações que já foram feitas
### 6.2 Ator Principal
Usuários e Visitantes
### 6.3 Pré-condições
- Ter acesso a internet
- Ter o aplicativo instalado no aparelho
- Perfil do restaurante existir no aplicativo
- Usuário ou visitante ter visualizado perfil do restaurante
### 6.4 Pós-condições
- Avaliações do restaurante são mostradas na tela
### 6.5 Fluxo de Eventos
#### 6.5.1 Fluxo principal
<ol>
    <li>1. O Usuário e/ou visitante inicia o aplicativo</li>
    <li>2. O Usuário e/ou visitante seleciona o restaurante</li>
    <li>3. O Usuário e/ou visitante acessa a aba de avaliações do restaurante</li>
    <li>4. As avaliações feitas são mostradas para o usuário e/ou visitante</li>
</ol>
<br />
#### 6.5.2 Fluxo Alternativo FA01: Acessar Carrinho
<ol>
<li>1. O usuário e/ou visitante clica no ícone do carrinho.</li>
    <li>2. O usuário e/ou visitante sai da página com avaliações.</li>
</ol>
<br />
#### 6.5.3 Fluxo Alternativo FA02: Voltar para a página anterior
<ol>
<li>1. O usuário e/ou visitante clica no ícone para voltar à página anterior.</li>
<li>2. O usuário e/ou visitante retorna a página com a lista de restaurantes.</li>
</ol>
<br />
<br />
## 7 UC07 - Sugerir restaurante (via configurações do perfil)
[Voltar ao índice](#Índice)
### 6.1 Descrição
Permite que o usuário possa sugerir novos restaurantes pré-selecionados pelo aplicativo por meio de votação ou sugerindo um novo restaurante não citado pelo aplicativo 
### 6.2 Ator Principal
Usuários
### 6.3 Pré-condições
- Usuário estar logado no sistema.
- O Usuário deve entrar na aba do perfil.
- O Usuário deve entrar nas de configurações.
### 6.4 Pós-condições
- O aplicativo retorna uma mensagem de confirmação da sugestão
### 6.5 Fluxo de Eventos
#### 6.5.1 Fluxo principal
<ol>
<li>1. O usuário acessa a página de perfil.</li>
<li>2. O usuário acessa as configurações.</li>
<li>3. O usuário clica em sugerir restaurantes.</li>
<li>4. O usuário vota em um restaurante sugerido pelo aplicativo.</li>
<li>5. O usuário sugere um novo restaurante informando email, nome do estabelecimento e contato</li>
</ol>
<br />
#### 6.5.2 Fluxo Alternativo FA01: Busca restaurante
<ol>
<li> 1. O usuário busca um restaurante para votar.</li>
    <li>2. O usuário vota no restaurante buscado.</li>
</ol>
#### 6.5.3 Fluxo Alternativo FA02: Voltar para a página anterior
<ol>
<li>1. O usuário clica no ícone para voltar à página anterior.</li>
<li>2. O usuário retorna a página de configurações..</li>
</ol>
<br />
<br />
## 7 UC08 - Recomendar restaurante(via lista de restaurantes)
[Voltar ao índice](#Índice)
### 7.1 Descrição
Permite que o usuário possa sugerir novos restaurantes direto da lista dos restaurantes
### 7.2 Ator Principal
Usuários
### 7.3 Pré-condições
- Usuário deve iniciar o aplicativo.
- Usuário estar logado no sistema.
- O Usuário deve entrar nas de configurações.
### 7.4 Pós-condições
- Restaurante é recomendado a ser incluído no iFood.
### 7.5 Fluxo de Eventos
#### 7.5.1 Fluxo principal
<ol>
<li>1. O usuário inicia aplicação.</li>
<li>2. O usuário visualiza a lista de restaurantes.</li>
<li>3. O usuário clica em sugerir restaurante.</li>
<li>4. O usuário vota em um restaurante sugerido.</li>
<li>5. O usuário sugere um novo restaurante.</li>
</ol>
<br />
#### 7.5.2 Fluxo Alternativo FA01: Inserir localização manualmente
<ol>
    <li>1. O usuário busca um restaurante para votar.</li>
    <li>2. O usuário vota no restaurante buscado.</li>
</ol>
<br />
#### 7.5.3 Fluxo Alternativo FA02: Voltar para a página anterior
<ol>
<li>1. O usuário clica no ícone para voltar à página anterior.</li>
<li>2. O usuário retorna a página de configurações.</li>
</ol>
<br />
<br />
## 8 UC09 -  Adicionar um restaurante aos favoritos
[Voltar ao índice](#Índice)
### 8.1 Descrição
Permite que o usuário adicione um restaurante à sua lista de favoritos.
### 8.2 Ator Principal
Usuário
### 8.3 Pré-condições
- Usuário deve iniciar o aplicativo.
- Usuário deve estar cadastrado no sistema.
- Usuário deve estar logado no sistema.
- O Usuário deve estar na página do restaurante que deseja favoritar.
### 8.4 Pós-condições
-  Restaurante adicionado à lista de favoritos.
### 8.5 Fluxo de Eventos
#### 8.5.1 Fluxo principal
<ol>
<li>1. O usuário inicia aplicação.</li>
<li>2. O usuário busca o restaurante desejado.</li>
<li>3. O usuário acessa a página do restaurante que deseja favoritar.</li>
<li>4. O usuário clica no botão "Favoritar restaurante", que possui a forma de um coração.</li>
<li>5. O restaurante é adicionado à lista de favoritos do usuário.</li>
</ol>
<br />
#### 8.5.2 Fluxo Alternativo FA01: Selecionar restaurante na lista
<ol>
<li>1. O usuário visualiza a lista de restaurantes próximos.</li>
<li>2. O usuário acessa a página do restaurante que deseja favoritar.</li>
<li>3. O usuário clica no botão "Favoritar restaurante", que possui a forma de um coração.</li>
<li>4. O restaurante é adicionado à lista de favoritos do usuário.</li>
</ol>
<br />

## UC10 - Trocar endereço
[UC10 - Trocar endereço](#Índice)
**Descrição:** Este caso de uso refere-se à trocar a localização atual do [visitante]() ou [usuário]().
**Ator:** Visitante ou Usuário.
**Pré-condições:**
* Possuir o aplicativo do iFood instalado.
* Conexão estável com a internet.
**Pós-condições:**
* Sistema respondendo coerentemente com a localização inserida.
**Fluxo principal:**
    1. Visitante ou usuário acessa o aplicativo do iFood
    2. Visitante ou usuário clica no ícone "TROCAR"
    3. Visitante ou usuário seleciona a opção “Usar minha localização”
    4. Localização é trocada usando GPS do aparelho
<br />
**Fluxo Alternativo FA01:** Inserir endereço manualmente
    1. Visitante ou usuário seleciona a opção "Inserir endereço".
    2. Visitante ou usuário coloca seu CEP para ajudar, ou vai diretamente preencher os campos: estado, cidade, endereço, número.
    3. Visitante ou usuário seleciona o endereço sugerido pelo aplicativo.
    4. Localização é trocada.
**Fluxo Alternativo FA02:** Utilizar últimos endereços utilizados
    1. Visitante ou usuário seleciona dentre os endereços listados na tabela “Últimos endereços usados”
    2. Localização é trocada.
<br />
<br />
## UC11 - Adicionar um prato ao carrinho
[UC11 - Adicionar um prato ao carrinho](#Índice)
**Descrição:** Após a escolha do [prato]() desejado o [usuário]()/[visitante]() envia-o para o [carrinho]() .
**Ator:** [Usuário]()/[visitante]()
**Pré-condições:**
* Possuir o [aplicativo]() do [iFood]() instalado
* Conexão estável com a internet
**Pós-condições:**
* Adição dos [pratos]() no [carrinho]().
**Fluxo principal:**
    1. Visitante/usuário acessa o aplicativo do iFood.
    2. Visitante/usuário visualiza a lista de restaurantes.
    3. Visitante/usuário seleciona um restaurante desejado.
    4. Visitante/usuário visualiza o cardápio do restaurante.
    5. Visitante/usuário seleciona prato desejado.
    6. Visitante/usuário adiciona os adicionais.
    7. Visitante/usuário visualiza o prato e o valor total.
    8. Visitante/usuário seleciona o botão “adicionar ao carrinho”.
    9. Visitante/usuário é encaminhado para a página do carrinho.
    10. Visitante/usuário visualiza todos os pratos escolhidos.
    11. Visitante/usuário visualiza o valor total com a taxa de entrega.
<br />
**Fluxo Alternativo FA01:** Adicionar mais itens ao carrinho
    1. Visitante/usuário após já terem escolhido o primeiro prato, clica no botão “Adicionar mais itens”.
    2. Visitante/usuário seleciona outro restaurante ou prato.
    3. Visitante/usuário adiciona os adicionais.
    4. Visitante/usuário visualiza o prato e o valor total.
    5. Visitante/usuário seleciona o botão “adicionar ao carrinho”.
    6. Visitante/usuário visualiza todos os pratos escolhidos.
    7. Visitante/usuário visualiza o valor total com a taxa de entrega.
**Fluxo Alternativo FA02:** Altera quantidade dos pratos
    1. Visitante/usuário enviar o prato desejado ao carrinho.
    2. Visitante/usuário seleciona o botão de “+”, para adicionar mais um prato do mesmo, ou clica no botão de “-”, para retirar o prato.
    3. O valor total dos pratos é alterado automaticamente.
<br />
- [UC12- Realizar Pedido](#uc0X)
<br />
<br />
## UC0X - Realizar Pedido
[Clique aqui para voltar ao índice](#Índice)
**Descrição:** Concluir as etapas de escolha de restaurante e de pratos com seus adicionais, assim como o realizar pagamento. 
**Ator:** Usuários
**Pré-condições:**
* Usuário estar logado no sistema.
* Adicionar prato ao carrinho
* O Usuário deve entrar nas de configurações.
**Pós-condições:**
*  Entrega do prato pedido realizada pelo entregador.
**Fluxo principal:**
O usuário seleciona o prato.
O usuário adiciona o prato ao carrinho.
O usuário escolhe a forma de pagamento.
O usuário finaliza o pagamento.
O aplicativo apresenta status do pedido.
<br />

**Fluxo Alternativo FA01:**  Adicionar comentário ao pedido
    4. O usuário adiciona comentário ao pedido.
    5. Voltar para o passo [FP04].

**Fluxo de Exceção FE01:** Restaurante fechado
    1.    O usuário escolhe o restaurante fora do horário de funcionamento.
    2.     O aplicativo avisa ao usuário que o restaurante está fora do horário de funcionamento.
<br />
<br />
- [UC13 - Realizar Pagamento](#uc0X)
<br />
<br />
## UC13 - Realizar Pagamento
[Clique aqui para voltar ao índice](#Índice)
**Descrição:** O usuário realiza o pagamento dos pratos que estão no carrinho. 
**Ator:** Usuários
**Pré-condições:**
* Possuir pratos no carrinho.
**Pós-condições:**
*  Pagamento ter sido realizado com sucesso.
**Fluxo principal:**
O usuário escolhe a forma de pagamento.
O Usuário insere os dados necessários da forma escolhida para o pagamento.
O pagamento é processado.
O aplicativo informa a aceitação da forma de pagamento.
<br />
**Fluxo Alternativo FA01:** Cancela o pedido
O usuário desiste do pagamento do pedido.
O usuário remove os pedidos do carrinho.
**Fluxo de Exceção FE01:** Pagamento não autorizado
O aplicativo retorna uma mensagem para escolha de outra forma de pagamento
O usuário retorna a página anterior para escolha de outra forma de pagamento.
<br />
<br />
victor
login-----
## 16. UC16 - Efetuar login no iFood
### 16.1 Descrição
Este caso de uso trata do acesso do [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) à sua conta pessoal, criada por ele por meio do cadastro.
### 16.2 Ator
[Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)
### 16.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
### 16.4 Pós-condições
- Acesso do usuário à sua conta pessoal no iFood.
### 16.5 Fluxo de Eventos
#### 16.5.1 Fluxo Principal
<ol>
<li>Usuário acessa o aplicativo do iFood.</li>
<li>Usuário acessa aba de “Perfil”.</li>
        <li>Usuário clica em "Entrar ou cadastrar".</li>
        <li>Usuário clica em "Entrar com o Facebook".</li>
        <li>Usuário é redirecionado para o Facebook _caso esteja logado em sua conta do Facebook o visitante já é logado no iFood_.</li>
        <li>Usuário realiza login no Facebook.</li>
        <li>Usuário permite o iFood utilizar suas informações do Facebook.</li>
        <li>Usuário é redirecionado para seu perfil.</li>
</ol>
#### 16.5.2 Fluxo Alternativo [FA01] - Entrar com número de celular
<ol>
        <li>Usuário clica no botão "Entrar com o Número do Celular".</li>
        <li>Usuário é redirecionado para uma aba onde escolhe o DDI do país e digita o seu número de celular.</li>
        <li>Usuário recebe uma sms no número de celular informado com um código de login.</li>
        <li>Usuário é redirecionado para uma aba no Ifood para inserir o código recebido.</li>
        <li>Usuário é redirecionado para o seu perfil.</li>
</ol>
#### 16.5.3 Fluxo Alternativo [FA02] - Entrar com email
<ol>
        <li>Visitante preenche os campos: email e senha.</li>
        <li>Visitante clica em “Login”.</li>
        <li>Visitante é redirecionado para o seu perfil.</li>
</ol>
#### 16.5.4 Fluxo de Exceção [FE01] - Email não cadastrado
<ol>
        <li>O sistema mostra mensagem de email/senha incorretos.</li>
        <li>Os campos são limpos.</li>
        <li>Volta para o passo 1 do FA02.</li>
</ol>
#### 16.5.5 Fluxo de Exceção [FE02] - Senha incorreta
<ol>
        <li>O sistema mostra mensagem de email/senha incorretos.</li>
        <li>Os campos são limpos.</li>
        <li>Volta para o passo 1 do FA02.</li>
</ol>
<br />
<br />
------------
filtros de busca
------------
## 17. UC17 - Utilizar Filtros de Busca
### 17.1 Descrição
Este caso de uso refere-se ao uso pelo [visitante]() ou [usuário]() dos filtros de busca básicos e avançados disponíveis.
### 17.2 Ator
Visitante ou [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)
### 17.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
### 17.4 Pós-condições
- Resultados da busca são disponibilizados ao usuário, se existirem
### 17.5 Fluxo de Eventos
#### 17.5.1 Fluxo Principal
<ol>
<li>Usuário acessa o aplicativo do iFood.</li>
<li>Usuário seleciona um dos filtros predefinidos.</li>
        <li>Sistema disponibiliza resultados da busca.</li>
</ol>
#### 17.5.2 Fluxo Alternativo [FA01] - Utilizar filtros personalizados
<ol>
        <li>Usuário acessa o campo de busca.</li>
        <li>Usuário clica no ícone de filtros personalizados.</li>
        <li>Usuário personaliza sua busca baseado em ordenação, opções de entrega, formas de pagamento e tipo de cozinha.</li>
        <li>Sistema disponibiliza resultados da busca.</li>
</ol>
<br />
<br />
------------
limpar historico de busca
------------
## 18. UC18 - Limpar Histórico de Busca
### 18.1 Descrição
Este caso de uso trata da exclusão de dados de buscas anteriores pelo [visitante]() ou [usuário]().
### 18.2 Ator
Visitante ou [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)
### 18.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
### 18.4 Pós-condições
- Os dados de buscas anteriores são excluídos
### 18.5 Fluxo de Eventos
#### 18.5.1 Fluxo Principal
<ol>
<li>Usuário acessa o aplicativo do iFood.</li>
<li>Usuário acessa menu de configurações.</li>
        <li>Usuário clica em “Limpar histórico de busca”.</li>
    <li>Sistema limpa histórico de busca.</li>
</ol>
<br />
<br />
------------
perfil de usuario
------------
## 19. UC19 - Acessar Perfil de Usuário
### 19.1 Descrição
Este caso de uso destina-se à visualização e edição de dados pessoais pelo [usuário]().
### 19.2 Ator
[Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)
### 19.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
### 19.4 Pós-condições
- Dados pessoais são visualizados e alterados.
### 19.5 Fluxo de Eventos
#### 19.5.1 Fluxo Principal
<ol>
<li>Usuário acessa o aplicativo do iFood.</li>
<li>Usuário acessa aba de “Perfil”.</li>
        <li>Usuário visualiza suas informações.</li>
</ol>
#### 19.5.2 Fluxo Alternativo [FA01] - Editar dados pessoais
<ol>
<li>Usuário acessa as configurações.</li>
<li>Usuário edita dados pessoais.</li>
        <li>Sistema altera dados pessoais do usuário.</li>
</ol>
#### 19.5.3 Fluxo Alternativo [FA02] - Editar dados pessoais
<ol>
<li>Usuário visualiza o histórico da avaliações feitas por ele.</li>
</ol>
#### 19.5.4 Fluxo de Exceção [FE01] - Dados inseridos de forma incorreta
<ol>
<li>O sistema mostra mensagem de dados incorretos.</li>
<li>Os campos são limpos.</li>
        <li>Volta para o passo 1 do fluxo principal.</li>
</ol>

<br />
<br />
------------
- [UC16 - Visualizar Perfil de Restaurante](#uc16)
<br />
<br />
## UC15 - Visualizar Perfil de Restaurante
[Clique aqui para voltar ao índice](#Índice)
**Descrição:** Visualização do cardápio do restaurante escolhido.
**Ator:** Usuários/Visitantes
**Pré-condições:**
* Restaurantes nas proximidades terem sido listados
**Pós-condições:**
*  Perfil de restaurante ser acessado.
*  Cardápio ser apresentado na tela.
**Fluxo principal:**
O usuário/visitante abre o aplicativo.
O Usuário/visitante visualiza lista de restaurantes.
O Usuário/visitante seleciona um restaurante.
Perfil de restaurante é  acessado.
Lista dos pratos é mostrada na tela.
<br />
**Fluxo Alternativo FA01:** Visualizar avaliações
     6. Usuário/visitante seleciona aba de avaliações do restaurante.
**Fluxo Alternativo FA02:** Visualizar Informações
    6. Usuário/visitante seleciona aba de informações do restaurante.
**Fluxo de Exceção FE01:** Erro na apresentação do Perfil de Restaurantes
O aplicativo retorna uma mensagem de erro.
Usuário/visitante retorna para a lista de restaurantes.
Voltar para passo [FP03].

<br />
<br />

- [UC15 - Listar restaurantes nas proximidades](#uc15)
<br />
<br />
## UC15 - Listar restaurantes nas proximidades
[Clique aqui para voltar ao índice](#Índice)
**Descrição:** O aplicativo deve localizar os restaurantes cadastrados próximos ao usuário/visitante  e listá los na tela principal.
**Ator:** Usuários/Visitantes
**Pré-condições:**
* Ter acesso ao sistema de GPS do aparelho.
* Está numa região onde o Ifood já possui restaurantes cadastrados
**Pós-condições:**
*  Ser mostrado a lista de todos os restaurante nas proximidades
**Fluxo principal:**
O usuário/visitante abre o aplicativo.
O usuário/visitante escolhe informar localização via GPS do seu aparelho.
São listados os restaurantes em duas listas, disponíveis e não disponíveis.
<br />
**Fluxo Alternativo FA01:**
     2. O usuário/visitante escolhe informar localização inserindo manualmente o endereço.
     3. São listados os restaurantes em duas listas, disponíveis e não disponíveis.
**Fluxo Alternativo FA02:**
    2. O usuário/visitante escolhe informar localização pelo histórico de endereços.
    3. O usuário faz login.
    4. O usuário escolhe um endereço já cadastrado em seu perfil.  
    5. São listados os restaurantes em duas listas, disponíveis e não disponíveis.        
**Fluxo Alternativo FA03:**
    2. O usuário/visitante escolhe informar localização pelo histórico de endereços.
    3. O visitante faz cadastro.
    4.  Voltar para [FP02] ou [FA02]
**Fluxo de Exceção FE01:** Restaurantes não são encontrados
    3. O aplicativo retorna uma mensagem que não encontro nenhum restaurante.
    4. Voltar para passo [FP02].
<br />
<br />