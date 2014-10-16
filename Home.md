Bem vindo à [Smartcoin](https://smartcoin.com.br)

Vamos começar!

## Antes do Primeiro passo (Pule essa parte chata para o primeiro passo!).
Primeiro é faça o cadastro na Smartcoin, leva 1 min e é preciso apenas do seu email e que coloque uma senha.
Após o cadastro, entre no Smart Manage e abra o Menu, escolha Ajustes e Chaves API. Lá você encontrará dois pares de chaves, API Key e Secret Key para os ambientes test (sandbox) e live (produção). Enquanto estiver fazendo a integração, use o par de chaves do ambiente test. Após a integração estiver completa, para usar o par de chaves do ambiente live é preciso Ativar a sua Conta.

## Primeiro Passo
Inclua o JQuery no head de todas as suas páginas:
````html
<script src="https://ajax.googleapis.com/ajax/libs/jquery/2.1.1/jquery.min.js"></script>
````

Em seguida inclua o Smartcoin JS no final do head de todas as suas páginas:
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

