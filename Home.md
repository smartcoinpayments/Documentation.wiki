Bem vindo à [Smartcoin](https://smartcoin.com.br)

Vamos começar!

### Primeira vez
**1)** Inclua o [jQuery](http://jquery.com/) no head de todas as suas páginas:
````html
<script src="https://ajax.googleapis.com/ajax/libs/jquery/2.1.1/jquery.min.js"></script>
````

**2)** Em seguida inclua o Smartcoin JS no final do head de todas as suas páginas:
````html
<script type="text/javascript">
  var _smartcoin_api_key = 'your_api_key';

  var headTag = document.getElementsByTagName("head")[0];
  var smartTag = document.createElement('script');
  smartTag.type = 'text/javascript';
  smartTag.async = false;
  smartTag.src = 'https://js.smartcoin.com.br/v1/smartcoin.js';
  headTag.appendChild(smartTag);
</script>
````

**3)** Por último inclua o código abaixo para inserir Smart Checkout na sua página:
````html
<form id="formId" action="https://callback_url" method="POST">
   <script src="https://checkout.smartcoin.com.br/smart_checkout.js"
      data-description="description"
      data-amount="amount in cents R$1,00 will be 100"
      data-button-label="Comprar" >
    </script>
 </form>
````

Visite a [Smartcoin](https://smartcoin.com.br/) e crie um [cadastro](https://manage.smartcoin.com.br/#/signup) para fazer a sua integração. Ao se cadastrar no Smart Manage vá em **Menu -> Ajustes -> Chaves API**. Lá você encontrará dois pares de chaves, **API Key** e **Secret Key** (Secret Key é secreta e não deve ser publicada), para os ambientes test (sandbox) e live (produção). Enquanto estiver fazendo a integração, use o par de chaves do ambiente test. Após a integração estiver completa, para usar o par de chaves do ambiente live é preciso fazer a [Ativação da Conta](https://github.com/smartcoinpayments/Documentation/wiki/Ativa%C3%A7%C3%A3o-da-Conta).

### Saiba mais:
1. [Smart Checkout](https://github.com/smartcoinpayments/Documentation/wiki/SmartCheckout)
2. Bibliotecas:
    * [- PHP](https://github.com/smartcoinpayments/smartcoin-php)
    * [- Ruby](https://github.com/smartcoinpayments/smartcoin-ruby)
1. Plugins:
    * [- WooCommerce](https://github.com/smartcoinpayments/smartcoin-woo)
    * [- PrestaShop](https://github.com/smartcoinpayments/smartcoin-prestashop)