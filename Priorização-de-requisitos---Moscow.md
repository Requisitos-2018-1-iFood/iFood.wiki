## Histórico de revisões:

|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|27/03/2018|   0.1    |  Criação do documento |  João Vitor, Paulo Lopes  |
|28/03/2018|   0.2    |  Correção de termos Would Have |  João Vitor  |
|02/03/2018|   0.3    | Adicionando coluna de conflito | Bruno Dantas, Victor Gomide |
|08/04/2018|   0.4    | Adicionando links para página de conflitos | Diego Resende, Victor Gomide |


## Requisitos Funcionais:

| ID | Descrição | Comentários      |   Valor de Negócio   |  Conflito de ideias |
|:---------------------------------:|:----------:|:-------------------:|:--------------------------:|:--------:|
| 1 | O sistema deve ser capaz de intermediar compras entre os usuários e os restaurantes  | Deve ser mais rápido e completo que qualquer outro modo de pedido | Must Have | --- |
| 2 | O sistema deve ser capaz de permitir o cadastro dos seus clientes  | | Must Have | --- |
| 3 | O sistema deve listar os restaurantes de acordo com a sua localização inserida  | | Must Have | --- |
| 4 | O sistema deve listar o cardápio do restaurante   | | Must Have | --- |
| 5 | O sistema deve permitir que os restaurantes modifiquem seus cardápios  | Isso traria uma liberdade de montar cardápios customizados para a necessidade do restaurante | Must Have | [Conflito 5](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Conflitos-MoSCoW#conflito-5) |
| 6 | O sistema deve permitir a busca por restaurantes e pratos  | | Should Have | [Conflito 6](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Conflitos-MoSCoW#conflito-6) |
| 7 | O sistema deve identificar a disponibilidade do restaurante  | | Must Have | --- |
| 8 | O sistema deve permitir a aplicação de filtros durante a busca   | A aplicação do filtro seria útil para o cliente, economizaria tempo na busca por lanches | Could Have | [Conflito 8](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Conflitos-MoSCoW#conflito-8) |
| 9 | O sistema deve disponibilizar filtros avançados para a busca, para que o usuário encontre o que deseja mais rápido e precisamente  |  | Would Have | [Conflito 9](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Conflitos-MoSCoW#conflito-9) |
| 10 | O sistema deve possuir as seguintes informações sobre o restaurante: Formas de pagamento aceitas; Horário de funcionamento | Cada restaurante tem uma forma específica de aceitar pagamentos e o horário de funcionamento é um fator decisivo para o pedido poder ser realizado | Should Have | [Conflito 10](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Conflitos-MoSCoW#conflito-10) |
| 11 | O sistema deve permitir ao usuário escolher a localização de entrega do pedido, as opções devem ser: - Usando a localização atual; Inserindo a localização manualmente (informando CEP e em seguida o número, ou informando campo por campo) e A partir do histórico de endereços (necessita estar logado e ter realizado ao menos um pedido). | Pode acessar o localizador do celular | Must Have | --- |
| 12 | O sistema deve disponibilizar restaurantes com desconto e sugestões de restaurantes  | | Would Have |[Conflito 12](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Conflitos-MoSCoW#conflito-12)|
| 13 | O sistema deve disponibilizar o histórico completo dos pedidos do usuário   | | Should Have | [Conflito 13](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Conflitos-MoSCoW#conflito-13) |
| 14 | O sistema deve informar ao usuário através de uma mensagem que o restaurantes está fechado | O aplicativo permitirá o acesso ao cardápio do restaurante mas não será possível fazer o pedido | Would Have | [Conflito 14](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Conflitos-MoSCoW#conflito-14) |
| 15 | O sistema deve informar ao usuário a avaliação, a categoria, a distância de um restaurante e a média do tempo de entrega do prato  | Essas informações são importantes para a melhor escolha do restaurante e/ou a comida | Could Have | [Conflito 15](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Conflitos-MoSCoW#conflito-15) |
| 16 | O usuário deve ser capaz de avaliar os restaurantes | O cliente fará a avaliação através de estrelas que vão de 1 a 5. | Could Have | --- |
| 17 | O usuário deve ser capaz de comentar suas avaliações dos restaurantes  | O cliente poderá também comentar o porque de sua avaliação | Could Have | [Conflito 17](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Conflitos-MoSCoW#conflito-17) |
| 18 | O usuário deve ser capaz de favoritar o restaurante  |Os restaurantes favoritados será salvo para facilitar a busca do restaurante posteriormente | Would Have | [Conflito 18](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Conflitos-MoSCoW#conflito-18) |
| 19 | O usuário devidamente logado deve ser capaz de recomendar um restaurante, caso este não esteja cadastrado no sistema da seguinte forma: - O usuário pode votar em algum restaurante já sugerido; - O usuário pode recomendar um novo restaurante| Além dos sugeridos o cliente pode sugerir um novo restaurante não listado | Would Have | [Conflito 19](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Conflitos-MoSCoW#conflito-19) |
| 20 | O usuário deve ser capaz de cadastrar-se com a conta do facebook   | O Cadastro com o facebook se torna mais rápido que o método tradicional de inserir dados | Should Have | [Conflito 20](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Conflitos-MoSCoW#conflito-20) |
| 21 | O usuário deve ser capaz de editar seus dados, endereços e suas avaliações | | Must Have | --- |
| 22 | O usuário deve ser capaz de receber notificações de novos restaurantes, promoções e avisos gerais | | Would Have | --- |
| 23 | O usuário deverá ser capaz de limpar o histórico de busca  | | Would have | --- |
| 24 | O usuário deve ser capaz de efetuar pagamentos pelo aplicativo.  | O pagamento pelo aplicativo é uma facilidade a mais para o cliente fazer o pagamento | Should Have | [Conflito 24](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Conflitos-MoSCoW#conflito-24) |
| 25 | O usuário deve ser capaz de visualizar o status do pedido em: Realizado, Não Realizado | O status do pedido é importante para a confirmação ou não do pedido realizado | Must Have | --- |
| 26 | O usuário deve ser capaz de visualizar o status do pedido em: Sendo Feito, Saindo para Entrega | Dá mais conforto e tranquilidade ao usuário | Could Have | --- |
| 27 | O sistema deve mostrar “o carrinho”, contendo a lista de comidas selecionadas e a opção de adicionar mais itens. | | Must Have | --- |
| 28 | Ao visualizar o carrinho o sistema deve mostrar a opção de confirmação do pedido.  |  | Must Have | --- |
| 29 | Antes de finalizar o pedido o sistema deve mostrar o resumo do pedido.  |  | Should Have | --- |
| 30 | O sistema deve permitir o usuário escolher a forma de pagamento, pelo próprio aplicativo ou pelo entregador |  | Must Have | --- |
| 31 | O sistema deve mostrar a lista de restaurantes favoritos do usuário logado.  |  | Would have | --- |
| 32 | Ao realizar o pedido o sistema deve permitir ao usuário incluir adicionais ao seu pedido. |  | Must Have | --- |
| 33 | Antes de adicionar ao carrinho, o sistema deve permitir a inclusão de observações ao pedido.  |  | Must Have | --- |
| 34 | O sistema de permitir a alteração de quantidades dos itens pedidos, no carrinho e ante da inclusão do item no carrinho.  |  | Must Have | --- |
| 35 | O sistema deve sugerir ao usuário restaurantes e promoções disponíveis. |  | Must Have | --- |
| 36 | O sistema deve permitir ao usuário sugerir um restaurante que não esteja cadastrado. |  | Would have | --- |
| 37 | O sistema deve permitir ao restaurante incluir imagem e descrição dos pratos ofertados. |  | Must Have | --- |
| 38 | O sistema deve mostrar ao usuário os histórico das avaliações realizadas pelo mesmo. |  | Should Have | --- |
| 39 | O sistema deve permitir ao usuário cadastrado logar e deslogar do aplicativo. |  | Could Have | --- |
| 40 | O sistema deve possuir informações para contato com a empresa IFOOD. | | Could Have | --- |

## Requisitos não Funcionais:

|                 ID                  |  Descrição |        Comentários       |           Valor de Negócio           |
|:---------------------------------:|:----------:|:-------------------:|:--------------------------:|
| 1 | O sistema deve estar disponível para todas as principais plataformas (Android, IOS e Windows Phone) | Ótimo para atrair mais usuários | Should Have |
| 2 | O sistema deve se conectar com o sistema de localização do aparelho do usuário | Facilitar o processo do pedido | Must Have |
| 3 | O sistema deve otimizar a utilização de dados móveis | A maioria dos usuários faz o pedido em casa, possuindo geralmente acesso à conexão Wi-Fi | Would Have |
| 4 | O sistema deve se mostrar disponível 24 horas por dia, 7 dias na semana | Sempre atender ao usuário para manter a fidelidade | Must Have |
| 5 | O sistema deve ser responsável pela segurança e privacidade dos dados bancários dos usuários | É fundamental manter o usuário confiando no uso do aplicativo | Must Have |
| 6 | O sistema deve efetuar a transação corretamente no caso do pagamento pelo aplicativo | É fundamental manter os restaurantes parceiros confiando no aplicativo, para aumentar a nossa rede | Must Have |
| 7 | O sistema deve informar o usuário sobre eventuais falhas na conexão | Evitar estresse do usuário utilizando a aplicação mantendo-o informado | Must Have |