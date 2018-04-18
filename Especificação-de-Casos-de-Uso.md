# Histórico de Versão

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|  17/04/2018  | 0.1 | Abertura do documento | João Vitor  |

## Índice
<ol>
  <li>UC01 - Cadastrar-se no iFood.</li>
  <li>UC02 - Visualizar o descobrir.</li>
</ol>

## 1. UC01 - Cadastrar-se no iFood
### 1.1 Descrição
Este caso de uso refere-se à criação uma conta pessoal por cada [visitante]().

### 1.2 Ator Principal
Visitante.

### 1.3 Pré-Condições
- Possuir o aplicativo do iFood instalado.
- Conexão estável com a internet.

### 1.4 Pós-Condições
- Criação de conta pessoal por conta do visitante no iFood.

### 1.4 Fluxo de Eventos
#### 1.4.1 Fluxo Principal
<ol>
  <li>Visitante acessa o aplicativo do iFood.</li>
  <li>Visitante clica no menu ícone "Eu".</li>
  <li>Visitante clica em "Entrar ou Cadastrar".</li>
  <li>Visitante clica em "Quero me cadastrar"</li>
  <li>Visitante clica em "Entrar com o Facebook" [FA01][FA02].</li>
  <li>Visitante é redirecionado para o Facebook _caso esteja logado em sua conta do Facebook o visitante já é cadastrado no iFood.</li>
  <li>Visitante realiza login no Facebook.</li>
  <li>Visitante permite o iFood utilizar suas informações do Facebook.</li>
  <li>Visitante é redirecionado para seu perfil.</li>
</ol>

#### 1.4.2 Fluxo Alternativo [FA01] - Entrar com número de celular
<ol>
  <li>Visitante clica no botão "Entrar com o Número do Celular". [FE01]</li>
  <li>Visitante é redirecionado para uma aba onde escolhe o DDI do país e digita o seu número de celular.</li>
  <li>Visitante recebe uma sms no número de celular informado com um código de login.</li>
  <li>Visitante é redirecionado para uma aba no iFood para inserir o código recebido.</li>
  <li>Visitante é redirecionado para o seu perfil.</li>
</ol>

#### 1.4.3 Fluxo Alternativo [FA02] - Entrar com email
<ol>
  <li>Visitante preenche os campos: nome, telefone, email e senha. [FE01]</li>
  <li>Visitante clica em "Criar conta".</li>
  <li>Visitante recebe mensagem de criação de conta no iFood em seu email.</li>
  <li>Visitante é redirecionado para o seu perfil.</li>
</ol>

#### 1.4.4 Fluxo de Excessão [FE01] - Campos preenchidos incorretamente
<ol>
  <li>Visitante preenche os campos de forma incorreta.</li>
  <li>O campo é limpo.</li>
  <li>Volta para os passos 1 do [FA01] ou 2 do [FA02].</li>
</ol>

## 2. UC02 - Visualizar o Descobrir
### 2.1 Descrição 
Este caso de uso refere-se ao acesso do filtro descobrir pelo [visitante]() ou [usuário]().

### 2.2 Ator
[Visitante]()/[usuário]()

### 2.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet

### 2.4 Pós-condições
- Visualização da lista sugerida pelo iFood com o filtro descobrir

### 2.5 Fluxo de Eventos
#### 2.5.1 Fluxo Principal 
<ol>
  <li>Visitante acessa o aplicativo do iFood.</li>
  <li>Visitante clica no menu ícone "Descobrir".</li>
  <li>Visitante é redirecionado para lista sugerida pelo iFood com o filtro descobrir[FE01].</li>
</ol>
<br />

#### 2.5.2 Fluxo de Exceção (FE01) - Lista sugerida pelo iFood não é mostrada corretamente
<ol>
  <li>Visitante recarrega aplicativo.</li>
  <li>Volta para o passo 2 do fluxo principal.</li>
</ol>

<br />
<br />
