## Requisitos para Instalação:
- Magento 2.4+
- PHP 7.4+

## Instalação: Via Composer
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

## Instalação: Manual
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
