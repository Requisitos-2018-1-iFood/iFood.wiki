# Histórico de Versão

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|  17/04/2018  | 0.1 | Abertura do documento | João Vitor  |

## Índice
<ol>
  <li>UC01 - Cadastrar-se no iFood.</li>
</ol>

## 1. UC01 - Cadastrar-se no iFood
### 1.1 Descrição
Este caso de uso refere-se à criação uma conta pessoal por cada visitante.

### 1.2 Ator Principal
Visitante.

### 1.3 Condições prévias
- Possuir o aplicativo iFood instalado.

### 2. Fluxo de Eventos
#### 2.1 Fluxo Básico
<ol>
  <li>Visitante acessa o aplicativo do iFood.</li>
  <li>Visitante clica no menu ícone "Eu".</li>
  <li>Visitante clica em "Entrar com o Facebook".</li>
  <li>Visitante é redirecionado para o Facebook.</li>
  <li>Visitante realiza login no Facebook.</li>
  <li>Visitante permite o iFood a utilizar suas informações do Facebook. </li>
  <li>Visitante é redirecionado para seu perfil.</li>
</ol>

## Índice
<ol>
  <li>UC02 - Visualizar o descobrir.</li>
</ol>

## 2. UC02 - Visualizar o descobrir
### 2.1 Descrição 
Este caso de uso refere-se ao acesso do filtro descobrir pelo [visitante]() ou [usuário]().

### 2.2 Ator
[Visitante]()/[usuário]()

### Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet

### Pós-condições
- Visualização da lista sugerida pelo iFood com o filtro descobrir

### Fluxo principal
<ol>
  <li>Visitante acessa o aplicativo do iFood.</li>
  <li>Visitante clica no menu ícone "Descobrir".</li>
  <li>Visitante é redirecionado para lista sugerida pelo iFood com o filtro descobrir[FE01].</li>
</ol>
<br />

### Fluxo de Exceção (FE01) - Lista sugerida pelo iFood não é mostrada corretamente
<ol>
  <li>Visitante recarrega aplicativo.</li>
  <li>Volta para o passo 2 do fluxo principal.</li>
</ol>

<br />
<br />
