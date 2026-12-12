# Price Match for CS-Cart

**🛑 PREMIUM ADD-ON: This repository does not contain the open-source code. It serves as the official listing and documentation page for the WebGraphiq premium add-on.**

**Price Match** (Competitor Price Intelligence & Margin Protection Suite) is a product-page price-match add-on for CS-Cart and Multi-Vendor. A shopper who found the same item cheaper elsewhere submits the competitor link and price; the shop and the customer both get the request by email.

## [🛒 Buy & View Live Demo](https://www.webgraphiq.com/price-match.html)

One-time license. The current price and the live demo are on the product page.

## Why store owners use it

- The form sits on the product page: name, email, competitor product link, competitor price, and an optional message.
- The letter includes the product name, SKU, storefront product link, competitor link, competitor price, and the shopper’s note.
- The shop copy also includes the client IP. The customer copy is a thank-you that you will be in contact.
- Recipients: a company department, the vendor on Multi-Vendor, an optional extra address, and the customer.
- Honeypot is on by default. Google reCAPTCHA follows the shop’s Custom forms setting (Add-ons → Google reCAPTCHA).
- When Appearance → Email templates mode is **New**, the letter is the editable Twig template **Price Match request** (`wg_price_match`) under Design → Email templates. Old mode keeps the file template.
- No CS-Cart core file edits.

## Who gets the mail

| Recipient | Setting |
|---|---|
| Department | None, User department (default), Site administrator, Order department, or Help/Support |
| Vendor | Multi-Vendor only. Default is off |
| Custom address | Optional. Leave empty to skip |
| Customer | Always, as the confirmation copy |

## What you control

- License key on **Add-ons → Wg Price Match**.
- Honeypot.
- Notify department.
- Notify vendor (Multi-Vendor).
- Custom email.
- The request letter, when the shop uses the new email template mode.

## Requirements

- CS-Cart or Multi-Vendor **4.12.1** or newer, including **4.21**
- PHP **8.3** or a current 8.x release used by that shop
- Optional: Google reCAPTCHA add-on for Custom forms anti-bot on the form

## This repository

<p align="center">
  <a href="https://www.webgraphiq.com/price-match.html">
    <img alt="Buy and view the live demo" src="https://img.shields.io/badge/CS--Cart-Buy%20%26%20View%20Live%20Demo-28a745?style=for-the-badge&labelColor=1A365D">
  </a>
</p>

<p align="center"><strong>One-time license · customers report a lower price</strong></p>

This is the public product listing. The add-on package, license checks, and source files are not published here. After purchase, the package is readable PHP under the WebGraphiq commercial license, installed from your WebGraphiq account.

Support: [webgraphiq.com](https://www.webgraphiq.com) · webgraphiq@gmail.com

© WebGraphiq. All rights reserved. [License](https://www.webgraphiq.com/license.html)

## Other Premium CS-Cart Add-ons by WebGraphiq

More CS-Cart and Multi-Vendor add-ons are listed on the [WebGraphiq GitHub profile](https://github.com/webgraphiq).
