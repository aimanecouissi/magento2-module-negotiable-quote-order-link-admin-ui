# AimaneCouissi_NegotiableQuoteOrderLinkAdminUi

[![Latest Stable Version](http://poser.pugx.org/aimanecouissi/module-negotiable-quote-order-link-admin-ui/v)](https://packagist.org/packages/aimanecouissi/module-negotiable-quote-order-link-admin-ui) [![Total Downloads](http://poser.pugx.org/aimanecouissi/module-negotiable-quote-order-link-admin-ui/downloads)](https://packagist.org/packages/aimanecouissi/module-negotiable-quote-order-link-admin-ui) [![Magento Version](https://img.shields.io/badge/magento-2.4.x-E68718)](https://packagist.org/packages/aimanecouissi/module-negotiable-quote-order-link-admin-ui) [![License](http://poser.pugx.org/aimanecouissi/module-negotiable-quote-order-link-admin-ui/license)](https://packagist.org/packages/aimanecouissi/module-negotiable-quote-order-link-admin-ui) [![PHP Version Require](http://poser.pugx.org/aimanecouissi/module-negotiable-quote-order-link-admin-ui/require/php)](https://packagist.org/packages/aimanecouissi/module-negotiable-quote-order-link-admin-ui)

Adds related **Order ID** links to negotiable quote views in **Admin → Sales → Quotes**. The module displays the order
relationship in the negotiable quote view when a quote has been converted to an order.

## Installation

```bash
composer require aimanecouissi/module-negotiable-quote-order-link-admin-ui
bin/magento module:enable AimaneCouissi_NegotiableQuoteOrderLinkAdminUi
bin/magento setup:upgrade
bin/magento cache:flush
```

## Usage

Open a negotiable quote from the **Admin → Sales → Quotes** grid. When the quote has a related order, the quote details
include an **Order ID** row with a link to the Admin order view; quotes without an order do not render the row.

## Uninstall

```bash
bin/magento module:disable AimaneCouissi_NegotiableQuoteOrderLinkAdminUi
composer remove aimanecouissi/module-negotiable-quote-order-link-admin-ui
bin/magento setup:upgrade
bin/magento cache:flush
```

## Changelog

See [CHANGELOG](CHANGELOG.md) for all recent changes.

## License

[MIT](LICENSE)
