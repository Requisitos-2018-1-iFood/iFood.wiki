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

**Fluxo Alternativo FA01:** Entrar com número de celular

    1. Visitante clica no botão "Entrar com o Número do Celular".[FE01]
    2. Visitante é redirecionado para uma aba onde escolhe o DDI do país e digita o seu número de celular.
    3. Visitante recebe uma sms no número de celular informado com um código de login.
    4. Visitante é redirecionado para uma aba no Ifood para inserir o código recebido.
    5. Visitante é redirecionado para o seu perfil.

**Fluxo Alternativo FA02:** Entrar com email

    1. Visitante preenche os campos: nome, telefone, email e senha. [FE01]
    2. Visitante clica em "Criar conta".
    3. Visitante recebe mensagem de criação de conta no iFood em seu email.
    4. Visitante é redirecionado para o seu perfil.

**Fluxo de Exceção FE01:** Campos preenchidos incorretamente

    1. Visitante preenche os campos de forma incorreta
    2. O campo é limpo
    4. Volta para os passos 1 do [FA01] ou 2 do [FA02].


<br />
<br />


## UC02 - Visualizar o descobrir

[UC02 - Visualizar o descobrir](#Índice)

**Descrição:** Este caso de uso refere-se ao acesso do filtro descobrir pelo [visitante]() ou [usuário]().

**Ator:** [Visitante]()/[usuário]()

**Pré-condições:**

* Possuir o aplicativo do iFood instalado
* Conexão estável com a internet

**Pós-condições:**

* Visualização da lista sugerida pelo iFood com o filtro descobrir

**Fluxo principal:**

    1. Visitante acessa o aplicativo do iFood
    2. Visitante clica no menu ícone "Descobrir"
    3. Visitante é redirecionado para lista sugerida pelo iFood com o filtro descobrir[FE01]

<br />

**Fluxo de Exceção FE01:** Lista sugerida pelo iFood não é mostrada corretamente

    1. Visitante recarrega aplicativo. 
    2. Volta para o passo 2 do fluxo principal

<br />
<br />


## UC03 - Visualizar o menu de configurações

[UC03 - Visualizar o menu de configurações](#Índice)

**Descrição:** Este caso de uso refere-se ao acesso do menu de configurações pelo [visitante]() ou [usuário]().

**Ator:** [Visitante]()/[usuário]()

**Pré-condições:**

* Possuir o aplicativo do iFood instalado
* Conexão estável com a internet

**Pós-condições:**

* Visualização do menu de configurações pessoais

**Fluxo principal:**

    1. Visitante ou usuário acessa o aplicativo do iFood
    2. Visitante ou usuário clica no ícone "Eu"
    3. Visitante ou usuário [FE01]
    4. Usuário clica no botão "configurações", que possui a forma de uma engrenagem.
    5. Menu de configurações é acessado com sucesso

<br />

**Fluxo de Exceção FE01:** Menu de configurações não é carregado

    1. Visitante recarrega aplicativo.
    2. Volta para o passo 2 do fluxo principal

<br />
<br />



## UC04 - Buscar restaurante ou prato

[UC04 - Buscar restauranteou prato](#Índice)

**Descrição:** Este caso de uso refere-se a busca de restaurante ou prato pelo [visitante]() ou [usuário]().

**Ator:** [Visitante]()/[usuário]()

**Pré-condições:**

* Possuir o aplicativo do iFood instalado
* Conexão estável com a internet

**Pós-condições:**

* Visualização dos restaurantes ou pratos pesquisados

**Fluxo principal:**

    1. Visitante ou usuário acessa o aplicativo do iFood
    2. Visitante ou usuário acessa o campo de pesquisa
    3. Visitante ou usuário insere palavras-chave de sua pesquisa[FA01]
    4. Visitante ou usuário visualiza o restaurante ou prato resultante ou da pesquisa[FE01]

<br />

**Fluxo de Exceção FE01:** Prato ou resultante não existente

    1. Visitante ou usuário recebe mensagem da inexistência do prato ou restaurante.
    2. Volta para o passo 2 do fluxo principal


**Fluxo Alternativo FA01:** O visitante ou usuário desiste da pesquisa

    1. Visitante ou usuário não confirma a pesquisa de restaurante ou prato.
    2. O restaurante ou prato não é pesquisado

<br />
<br />



## UC05 - Configurar outras notificações

[UC05 - Configurar outras notificações](#Índice)

**Descrição:** Este caso de uso refere-se a configuração de outra notificação pelo [usuário]().

**Ator:** [usuário]()

**Pré-condições:**

* Possuir o aplicativo do iFood instalado
* Conexão estável com a internet
* Possuir conta no iFood

**Pós-condições:**

* Configurações de outras notificações por parte do usuário

**Fluxo principal:**

    1. Visitante ou usuário acessa o aplicativo do iFood
    2. Visitante ou usuário clica no ícone "Eu"
    3. Visitante ou usuário [FE01]
    4. Usuário clica no botão "configurações", que possui a forma de uma engrenagem.
    5. Usuário clica em "notificações"
    6. Usuário ativa ou desativa as "notificações"

<br />




- [UC06 - Visualizar avaliações de restaurantes](#uc06---visualizar-avaliações-de-restaurantes)

<br />
<br />

## UC06 - Visualizar avaliações de restaurantes

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o usuário e/ou visitante  possa visualizar todas as avaliações que já foram feitas 

**Ator:** Usuários e Visitantes

**Pré-condições:**

* Ter acesso a internet
* Ter o aplicativo instalado no aparelho
* Perfil do restaurante existir no aplicativo
* Usuário ou visitante ter visualizado perfil do restaurante

**Pós-condições:**

*  Avaliações do restaurante são mostradas na tela

**Fluxo principal:**

    1. O Usuário e/ou visitante inicia o aplicativo
    2. O Usuário e/ou visitante seleciona o restaurante
    3. O Usuário e/ou visitante acessa a aba de avaliações do restaurante
    4. As avaliações feitas são mostradas para o usuário e/ou visitante

<br />

**Fluxo Alternativo FA01:** Acessar Carrinho

    1.    O usuário e/ou visitante clica no ícone do carrinho.
    2.     O usuário e/ou visitante sai da página com avaliações.

**Fluxo Alternativo FA02:** Voltar para a página anterior

 O usuário e/ou visitante clica no ícone para voltar à página anterior.
O usuário e/ou visitante retorna a página com a lista de restaurantes.

<br />
<br />

- [UC07 - Sugerir restaurante (via configurações do perfil)](#uc07)

<br />
<br />

## UC07 - Sugerir restaurante (via configurações do perfil)

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o usuário possa sugerir novos restaurantes pré-selecionados pelo aplicativo por meio de votação ou sugerindo um novo restaurante não citado pelo aplicativo  

**Ator:** Usuários

**Pré-condições:**

* Usuário estar logado no sistema.
* O Usuário deve entrar na aba do perfil.
* O Usuário deve entrar nas de configurações.

**Pós-condições:**

*  O aplicativo retorna uma mensagem de confirmação da sugestão

**Fluxo principal:**

O usuário acessa a página de perfil.
O usuário acessa as configurações.
O usuário clica em sugerir restaurantes.
O usuário vota em um restaurante sugerido pelo aplicativo.
O usuário sugere um novo restaurante informando email, nome do estabelecimento e contato

<br />

**Fluxo Alternativo FA01:** Busca restaurante

    1.    O usuário busca um restaurante para votar.
    2.     O usuário vota no restaurante buscado.

**Fluxo Alternativo FA02:** Voltar para a página anterior

O usuário clica no ícone para voltar à página anterior.
O usuário retorna a página de configurações..

<br />
<br />

- [UC08 -Recomendar restaurante(via lista de restaurantes)](#uc03)

<br />
<br />

## UC08 - Recomendar restaurante(via lista de restaurantes)

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o usuário possa sugerir novos restaurantes direto da lista dos restaurantes

**Ator:** Usuários

**Pré-condições:**

* Usuário deve iniciar o aplicativo.
* Usuário estar logado no sistema.
* O Usuário deve entrar nas de configurações.

**Pós-condições:**

*  Restaurante é recomendado a ser incluído no iFood.

**Fluxo principal:**

O usuário inicia aplicação.
O usuário visualiza a lista de restaurantes.
O usuário clica em sugerir restaurante.
O usuário vota em um restaurante sugerido.
O usuário sugere um novo restaurante.

<br />

**Fluxo Alternativo FA01:** Inserir localização manualmente

    1.    O usuário busca um restaurante para votar.
    2.     O usuário vota no restaurante buscado.

**Fluxo Alternativo FA02:** Voltar para a página anterior

O usuário clica no ícone para voltar à página anterior.
O usuário retorna a página de configurações..

<br />
<br />

- [UC09 - Adicionar um restaurante aos favoritos](#uc0x)

<br />
<br />

## UC09 -  Adicionar um restaurante aos favoritos

[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Permite que o usuário adicione um restaurante à sua lista de favoritos.

**Ator:** Usuário

**Pré-condições:**

* Usuário deve iniciar o aplicativo.
* Usuário deve estar cadastrado no sistema.
* Usuário deve estar logado no sistema.
* O Usuário deve estar na página do restaurante que deseja favoritar.

**Pós-condições:**

*  Restaurante adicionado à lista de favoritos.

**Fluxo principal:**

O usuário inicia aplicação.
O usuário busca o restaurante desejado.
O usuário acessa a página do restaurante que deseja favoritar. 
O usuário clica no botão "Favoritar restaurante", que possui a forma de um coração. 
O restaurante é adicionado à lista de favoritos do usuário.

<br />

**Fluxo Alternativo FA01:** Selecionar restaurante na lista

O usuário visualiza a lista de restaurantes próximos.
O usuário acessa a página do restaurante que deseja favoritar.
O usuário clica no botão "Favoritar restaurante", que possui a forma de um coração.
O restaurante é adicionado à lista de favoritos do usuário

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
