# **Vindi Payments (VP) - Magento 2**

_Esta wiki descreve o processo para instalação e configuração do módulo Vindi para Magento, que permite processar pagamentos utilizando Cartão de Crédito, Boleto, Pix e Bolepix._

## 1. Instalação

### Magento 2  

#### Instalação nova

*Pré Requisitos :*
- Magento 2.4+
- PHP 7.4+

##### Instalação: Via Composer
1. Abra o terminal e navegue até o diretório raiz do seu projeto Magento.

2. Execute o seguinte comando para adicionar o módulo Vindi:
   ```bash
   composer require vindi/magento2-payments
   ```

3. Após a conclusão do download, execute os comandos a seguir para atualizar o Magento:
   ```bash
   php bin/magento setup:upgrade
   php bin/magento setup:di:compile
   php bin/magento setup:static-content:deploy pt_BR en_US

##### Instalação: Manual
1. Faça o download do módulo Vindi e coloque-o na seguinte pasta dentro do seu diretório Magento:
   ```
   app/code/Vindi/VP
   ```

2. Após mover os arquivos, execute os comandos abaixo para atualizar o Magento:
   ```
   php bin/magento setup:upgrade
   php bin/magento setup:di:compile
   php bin/magento setup:static-content:deploy pt_BR en_US
   ```


#### Clientes com o módulo Yapay

Clientes com o módulo do Yapay podem instalar esse novo módulo sem a necessidade de remover o módulo antigo, após configurar o novo módulo poderá desativar o módulo antigo no painel sem problemas de compatibilidade;

#### Clientes Magento 1

Atualmente, o módulo Vindi para Magento é exclusivamente compatível com Magento 2. Se você estiver utilizando Magento 1, esse módulo não é compatível. Recomendamos migrar para o Magento 2 antes de instalar o módulo Vindi.


### 2. Desinstalar o módulo

#### Via Composer
No terminal, execute o seguinte comando para remover o módulo Vindi:
   ```
   composer remove vindi/magento2-payments
   ```

#### Manual
1. Remova a pasta do módulo Vindi do seguinte diretório:
   ```
   app/code/Vindi/VP
   ```
2. Execute os comandos abaixo para atualizar o Magento após a remoção:
   ```
   php bin/magento setup:upgrade
   php bin/magento setup:di:compile
   php bin/magento setup:static-content:deploy pt_BR en_US
   ```

## 3. Configurações

Para realizar a configuração do módulo Vindi Payments (VP) para Magento 2, acesse: 

**Painel Administrador > Lojas > Métodos de Pagamento > Vindi Payments (VP)** (a opção está dentro do menu Outros meios de Pagamento);

Em seguida, no menu Vindi Payments (VP), clique em **Geral > Credenciais e Configurações Gerais**;

**Atenção:** Esta configuração habilita a utilização do módulo Vindi Payments (VP).

- Insira as credenciais usadas para os serviços do Vindi Payments (VP) (E-mail de Configuração e Token), caso você não tenha a mesma é necessário entrar em contato com o método de pagamento.
- **Usar Ambiente de Testes:** Se habilitado, a transação será feita no ambiente de testes da Vindi;
- **Mostrar Informações de Pagamento na Página de Sucesso:** Essa configuração é caso sua loja não mostre as informações de pagamento na página de sucesso, ou seja, no Magento, se sua loja mostra as informações de pagamento na página de sucesso, NÃO habilite esta funcionalidade
- **Habilitar Log de Requisições:** Ao ativar esta função, os logs serão registrados no servidor para fins de depuração.

#### 1.1 - Credenciais Adicionais
Abaixo os detalhes da configuração:
- **Reseller Token:** Configurar este campo apenas quando direcionado pelo seu consultor comercial da Vindi;

#### 1.2 - Atributos de Endereço 
Nestes campos você deve relacionar os parâmetros de Rua, Número, Complemento e Bairro com a ordem das linhas de endereço presentes na página de checkout.
- **Rua:** Linha de Endereço 1
- **Número:** Linha de Endereço 2
- **Complemento:** Linha de Endereço 4
- **Bairro:** Linha de Endereço 3

#### 1.3 - Habilitando/Configurando os métodos de pagamento.
**Cartão de Crédito:**
- **Habilitado:** Determina se o método de pagamento será exibido no checkout;
- **Título:** Define o nome do método de pagamento exibido durante o checkout;
- **Tipos de Cartão de Crédito:** Especifica quais bandeiras de cartão de crédito serão aceitas;
- **Novo status do pedido:** Define o status do pedido após a finalização da compra;
- **Status de Pedidos Pagos:** Define o status do pedido após o pagamento ser concluído;
- **Status de Pedidos Virtuais Pagos:** Define o status do pedido após a compra ser finalizada para produtos virtuais, ou seja, sem entrega;
- **Ordenação:** Define a ordem de exibição do método de pagamento. Se não estiver definida, será incluída com base nas últimas atualizações do método;
- **Países Aceitos para Pagamento:** Específica os países onde este método de pagamento pode ser utilizado;
- **Valor Mínimo do Pedido:** Estabelece o valor mínimo necessário para finalizar um pedido com este método de pagamento;
- **Valor Máximo do Pedido:** Estabelece o valor máximo permitido para finalizar um pedido com este método de pagamento.

**Pix:**
- **Habilitado:** Determina se o método de pagamento será exibido no checkout;
- **Título:** Define o nome do método de pagamento exibido durante o checkout;
- **Instruções de Checkout:** Instruções a serem mostradas na página de checkout para o método, pode ser HTML;
- **Novo status do pedido:** Define o status do pedido após a finalização da compra;
- **Status de Pedidos Pagos:** Define o status do pedido após o pagamento ser concluído;
- **Status de Pedidos Virtuais Pagos:** Define o status do pedido após a compra ser finalizada para produtos virtuais, ou seja, sem entrega;
- **Ordenação:** Define a ordem de exibição do método de pagamento. Se não estiver definida, será incluída com base nas últimas atualizações do método;
- **Países Aceitos para Pagamento:** Específica os países onde este método de pagamento pode ser utilizado;
- **Valor Mínimo do Pedido:** Estabelece o valor mínimo necessário para finalizar um pedido com este método de pagamento;
- **Valor Máximo do Pedido:** Estabelece o valor máximo permitido para finalizar um pedido com este método de pagamento.

**Boleto/BolePix:**
- **Habilitado:** Determina se o método de pagamento será exibido no checkout;
- **Título:** Define o nome do método de pagamento exibido durante o checkout;
- **Instruções de Checkout:** Instruções a serem mostradas na página de checkout para o método, pode ser HTML;
- **Novo status do pedido:** Define o status do pedido após a finalização da compra;
- **Status de Pedidos Pagos:** Define o status do pedido após o pagamento ser concluído;
- **Status de Pedidos Virtuais Pagos:** Define o status do pedido após a compra ser finalizada para produtos virtuais, ou seja, sem entrega;
- **Ordenação:** Define a ordem de exibição do método de pagamento. Se não estiver definida, será incluída com base nas últimas atualizações do método;
- **Países Aceitos para Pagamento:** Específica os países onde este método de pagamento pode ser utilizado;
- **Valor Mínimo do Pedido:** Estabelece o valor mínimo necessário para finalizar um pedido com este método de pagamento;
- **Valor Máximo do Pedido:** Estabelece o valor máximo permitido para finalizar um pedido com este método de pagamento.








