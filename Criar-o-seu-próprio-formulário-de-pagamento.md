``

``
var smartcoin_checkout = function() {
    var month = ($('input#cartaocreditoform-validade').val().split('/')[0]); // this is the easiest way to check selected in mobile browsers and this will work in desktop as well
    var year  = ($('input#cartaocreditoform-validade').val().split('/')[1]); // this is the easiest way to check selected in mobile browsers and this will work in desktop as well
    var card_holder_name = $('input#cartaocreditoform-nomecartao').val();
    var card_number = $('input#cartaocreditoform-numerocartao').val();
    var card_cvc = $('input#cartaocreditoform-codigoseguranca').val();
    var customer_email = $('input#cartaocreditoform-email').val();

    if (!$.payment.validateCardNumber(card_number))
        $('.smartcoin-payment-errors').text($('#smartcoin-wrong-card').text() + ' ' + $('#smartcoin-please-fix').text());
        else if (!card_holder_name.length > 0)
    $('.smartcoin-payment-errors').text($('#smartcoin-wrong-name').text() + ' ' + $('#smartcoin-please-fix').text());
    else if (!$.payment.validateCardExpiry(month, year))
        $('.smartcoin-payment-errors').text($('#smartcoin-wrong-expiry').text() + ' ' + $('#smartcoin-please-fix').text());
    else if (!$.payment.validateCardCVC(card_cvc,$.payment.cardType(card_number)))
        $('.smartcoin-payment-errors').text($('#smartcoin-wrong-cvc').text() + ' ' + $('#smartcoin-please-fix').text());
    else if (!customer_email.length > 0)
        $('.smartcoin-payment-errors').text($('#smartcoin-wrong-name').text() + ' ' + $('#smartcoin-please-fix').text());
    else {
        $('.smartcoin-payment-errors').hide();
        $('#smartcoin-payment-form').hide();
        $('.smartcoin-card-wrapper').hide();
        $('#smartcoin-ajax-loader-cc').show();
        $('.smartcoin-submit-button').attr('disabled', 'disabled'); /* Disable the submit button to prevent repeated clicks */

        _user_id = customer_email;
        smartcoin_token_params = {
            name:       card_holder_name,
            number:     card_number,
            cvc:        card_cvc,
            exp_month:  month,
            exp_year:   year,
        };
    }
    SmartCoin.create_token(smartcoin_token_params, smartcoin_response_handler);