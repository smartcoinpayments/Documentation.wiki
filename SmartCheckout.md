# SmartCheckout

O Smart Checkout é o componente web/mobile da [Smartcoin](https://smartcoin.com.br) que permite você vender sem ao menos precisar de uma plataforma de e-commerce. Basta incluir a linha de código abaixo na sua página, personalizada com as suas configurações, e vender! :)

````html
<form id="formId" action="https://smartcheckout.herokuapp.com/" method="POST">
   <script src="https://checkout.smartcoin.com.br/smart_checkout.js"
      data-description="description"
      data-amount="amount in cents R$1,00 will be 100"
      data-button-label="Comprar" >
    </script>
 </form>
````

Você pode personalizar a experiência de compra de seu cliente com as seguintes opções:
````js
data-email="example@smartcoin.com.br" //Se quiser passar o email do seu cliente pré-configurado
data-address="yes" // Para requisitar os endereços de entrega e de fatura
data-shipping-calculator="yes" // Se quiser que o Smart Checkout calcule o valor do frete através dos Correios
data-shipping-weight="250" // Se habilitou o cálculo do frete, é preciso indicar o peso do produto em gramas
data-shipping-cep="22280-110" //Se habilitou o cálculo do frete, é preciso indicar o CEP de origem
data-before-validation="" //Caso o seu formulário tenha campos que precisem ser validados antes da abertura do Smart Checkout, é possível indicar qual o método javascript que deve ser chamado para realizar a validação 
data-custom-fields="name,product_id,.." //Caso o seu formulário tenha campos que precisem ser repassados para o servidor, indique os campos pelo atributo id separados por vírgula
````

O callback_url irá ser a URL que o Smart Checkout irá chamar no seu servidor para efetivamente realizar a cobrança. Essa url pode ser uma do Wordpress (no seu caso), ou uma do [Heroku](https://www.heroku.com/) [(veja a solução aqui)](https://github.com/smartcoinpayments/smartcoin-heroku). Veja um exemplo em PHP abaixo:
````php
Smartcoin::api_key('pk_test_407d1f51a61756'); // Config API Key
Smartcoin::api_secret('sk_test_86e4486a0078b2'); // Config Secret Key

$charge = Charge::create($_POST);
// faça algo, como verificar se o pagamento foi confirmado
echo $charge->to_json();
````

Para ver as soluções em [PHP](https://github.com/smartcoinpayments/smartcoin-php) e [Ruby](https://github.com/smartcoinpayments/smartcoin-ruby), visite o [Github da Smartcoin](https://github.com/smartcoinpayments)