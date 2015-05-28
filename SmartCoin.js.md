# SmartCoin.js
SmartCoin.js torna mais fácil a manipulação de informações de cartão de crédito (e outros dados sensíveis) sem que essa informação seja enviada ao seu servidor de aplicação. Dessa forma as informações sensíveis do usuário são enviadas diretamente à SmartCoin via browser do cliente.

SmartCoin.js também possui validadores para verificar o formato de números de cartões de crédito, CVC, data de validade, e tipo de bandeira dos cartões.

Neste [link](https://raw.githubusercontent.com/smartcoinpayments/Documentation/gh-pages/form.html) você pode conferir um formulário de exemplo utilizando SmartCoin.js para validação e envio dos dados aos servidores da SmartCoin.

## Incluindo SmartCoin.js
Adicione a tag abaixo dentro do `<HEAD>` sua página para incluir jQuery na sua aplicação
```javascript
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/2.1.1/jquery.min.js"></script>
```
## Configurando sua chave de acesso
Você precisa adicionar sua chave da API para que seu site possa ser identificado enquanto estiver enviando dados para a SmartCoin. Lembre-se de substituir sua chave **test** pela **live** quando estiver em modo produção. Você pode acessar suas chaves da API na página de [ajustes](https://manage.smartcoin.com.br/#/settings). Lembre-se de utilizar a variável `_smartcoin_api_key` para configurar sua chave de acesso. Você pode copiar o trecho de código abaixo e substituir **SUA_CHAVE_DE_API** pela chave correspondente na página de [ajustes](https://manage.smartcoin.com.br/#/settings) da sua conta no manage.
```javascript
<script type="text/javascript">
	var _smartcoin_api_key = 'SUA_CHAVE_DE_API';

    var headTag = document.getElementsByTagName("head")[0];
    var smartTag = document.createElement('script');
    smartTag.type = 'text/javascript';
    smartTag.async = false;
    smartTag.src = 'https://js.smartcoin.com.br/v1/smartcoin.js';
    headTag.appendChild(smartTag);
</script>
```
## Coletando dados de cartão de crédito
**SmartCoin.create_token()**

`create_token()` transforma os dados de cartão de crédito em um token de uso único, esse token pode ser enviado ao seu servidor para efetuar uma cobrança ao usuário. 
```javascript
    SmartCoin.create_token({
      number: '4242424242424242',
      exp_month: 12,
      exp_year: 2018,
      cvc: '123',
      name: 'Luke Skywalker'
    }, smartCoinResponseHandler);
```
O primeiro argumento da função `create_token()` é um objeto JavaScript contendo as informações de cartão de crédito informados pelo usuário. O objeto precisa conter os seguintes dados:

* `number`: número do cartão de crédito em formato de string sem espaços ou separadores, ex.: `'4242424242424242'`.
* `exp_month`: um número de dois dígitos representando o mês de vencimento do cartão, ex.: `12`.
* `exp_year`: um número de quatro dígitos representando o ano de vencimento do cartão, ex.: `2018`.
* `cvc`: um número de três dígitos em formato de string representando o código verificador do cartão, ex.: `'123'`.
* `name`: o nome do portador do cartão de crédito em formato de string, ex.: `'Luke Skywalker'`.

Você também pode fornecer um elemento `<form />` como primeiro argumento da função `create_token()`. As informações relevantes serão coletadas dos `inputs` que forem marcados com o atributo `data-smartcoin`.

O segundo argumento `smartCoinResponseHandler` é uma função callback que você deve fornecer para lidar com a resposta da SmartCoin. Essa função deve agir da seguinte maneira:

* Se as informações do cartão fornecidas pelo usuário retornarem um erro, notificar o usuário com a mensagem de erro.
* Se não houverem erros na resposta (então um token de uso único foi criado com sucesso), adicionar o código do token retornado ao formulário de pagamento e enviar o formulário ao seu servidor.

Abaixo você pode ver um exemplo de implementação de um `smartCoinResponseHandler`:
```javascript
function smartCoinResponseHandler (response) {
  var $form = $('#payment-form');
  if (response.error) {
    // Exibe os erros no formulário
    $form.find('.payment-errors').text(response.error.message);
    $form.find('button').prop('disabled', false);
  } else {
    // response contém id, que é o id do token a ser utilizado na cobrança
    // response contém também o card, dados do objeto criado
    var token = response.id;
    // Insere o token no formulário para que possa ser enviado ao servidor
    $form.append($('<input type="hidden" name="smartcoinToken" />').val(token));
    // e envia os dados
    $form.get(0).submit();
  }
};
```

O objeto `response` possui o seguinte formato:

```javascript
{
  id: "tok_4635600556772085016", // String do identificador do token
  card: {
    address_cep: "22222222",
    address_city: "Rio de Janeiro",
    address_country: "Brasil",
    address_district: null,
    address_line1: "Rua Exemplo",
    address_line2: "Apt 603",
    address_state: "Rio de Janeiro",
    country: "BR",
    exp_month: 12,
    exp_year: 2019,
    fingerprint: "45dec380db1ff428543a47b014ae8691fd92144dd4793e0cecab4bedd07af3e7",
    id: "card_4635600556772085016",
    last4: "4242",
    name: "Customer Name",
    object: "card",
    type: "Visa",
  },
  created: 1432752457,
  livemode: false,
  object: "token",
  type: "card",
  used: false
}
```

Se o envio de dados para a SmartCoin falhar, o objeto `response` irá possuir configuração semelhante ao seguinte formato:

```javascript
{
  error: {
    code: "incorrect_number", // String identificadora de código do erro
    message: "Your card number is incorrect.", // Descrição do erro
    param: "number", // String identificadora do parâmetro causador do erro
    type: "card_error" // String identificadora do tipo de erro
  }
}
```

`create_token()` executa uma chamada assíncrona que invoca `smartCoinResponseHandler` assim que uma resposta é retornada dos servidores da SmartCoin.

## Helpers de validação no cliente
**$.payment.validateCardNumber**

Verifica se o formato do número está correto e se passa na checagem do algoritmo <a href="http://en.wikipedia.org/wiki/Luhn_algorithm/" target="_blank">Luhn</a>

```javascript
// Os exemplos abaixo são aceitos pelo validador.
// Letras, espaços, e outros tipos de separadores serão ignorados.
// Retorno: true

$.payment.validateCardNumber('4242424242424242');
$.payment.validateCardNumber('4242-42424242-4242');
$.payment.validateCardNumber('4242 4242 4242 4242');

// Os exemplos abaixo não são aceitos pelo validaor.
// Retorno: false

$.payment.validateCardNumber('4242-2222-2222-2222');
$.payment.validateCardNumber('123123123');
$.payment.validateCardNumber('NumeroDeCartao');
```

**$.payment.validateExpiry**

Verifica se a data de validade do cartão está dentro de um intervalo válido no futuro.
```javascript
$.payment.validateExpiry('02', '12')      // false
$.payment.validateExpiry('02', '15')      // false
$.payment.validateExpiry('11', '2022')    // true
$.payment.validateExpiry(1, 2025)         // true
```

**$.payment.validateCVC**

Verifica se o número fornecido corresponde a um código de verificação válido

```javascript
$.payment.validateCVC('123')      // true
$.payment.validateCVC('')         // false
```

**$.payment.cardType**

Retorna o tipo do cartão de crédito

```javascript
$.payment.cardType('4242-4242-4242-4242') // "Visa"
$.payment.cardType('378282246310005')     // "American Express"
$.payment.cardType('1234')                // "Unknown"
```