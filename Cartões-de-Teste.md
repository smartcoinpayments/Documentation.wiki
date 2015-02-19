# Que números de cartões de crédito usar para testar a integração?

Para teste com resultado de sucesso use os seguintes números de cartões de créidito:

| Número do cartão    | Bandeira   |
|---------------------|------------|
| 4242 4242 4242 4242 | Visa       |
| 5454 5454 5454 5454 | MasterCard |
| 3782 8224 6310 005  | Amex       |
| 3056 9309 025 904   | Diners     |
| 3056 9309 025 904   | Elo        |

Para teste com resultado de falha, use os seguintes números de cartões de crédito:

| Tipo de Error                              | Tipo dado         | Dado para causar o error     | failure code         | failure_message                             |
|--------------------------------------------|-------------------|------------------------------|----------------------|---------------------------------------------|
| Saldo Insuficiente                         | Número do cartão  | 4000 0000 0000 0119          | processing_error     | Insufficient Limit                          |
| Cartão inválido ou com restrição           | Número do cartão  | 4000 0000 0000 0002          | card_declined        | Card declined                               |
| Número de cartão incorreto                 | Número do cartão  | 4242 4242 4242 4241          | incorrect_number     | Incorrect card number                       |
| Mês de expiração do cartão incorreto       | Mês de expiração  | 13                           | invalid_expiry_month | Incorrect card expiry month                 |
| Ano de expiração do cartão incorreto       | Ano de expeiração | 1970                         | invalid_expiry_year  | Incorrect card expiry year                  |
| CVC do cartão inválido                     | CVC               | 99                           | invalid_cvc          | Incorrect card cvc                          |
| Transação com alta probabilidade de fraude | email do cliente  | example_bad@smartcoin.com.br | card_error           | The card was declined on suspicion of fraud |
| Transação com suspeita de fraude           | email do cliente  | example_sup@smartcoin.com.br | card_error           | The card was declined on suspicion of fraud |

Precisa de algum erro que não está na tabela? Fale com a gente social@smartcoin.com.br.
