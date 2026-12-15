# Preventivatore Energia

A quotation application for electricity and gas offers, designed to support both customers and shop assistants throughout the quotation process.

**Live application:** https://mbrp95.github.io/Preventivatore/

The interface is in Italian.

## The Problem

Preparing an energy quotation involves more than comparing prices.

The shop assistant needs to collect the customer's current consumption and expenditure, identify which services are relevant (electricity, gas or both), select the applicable offers and promotions, and present the result in a clear document.

Managing these steps manually can make the process slower and increase the risk of inconsistencies, especially when price lists and commercial promotions change.

Customers also need a way to understand the available offers and estimate potential savings without going through the entire consultation process.

## The Solution

Preventivatore Energia brings these activities together in a single application, with two distinct user experiences.

- **Customer:** allows users to explore electricity and gas offers, compare available options and estimate potential savings.
- **Shop Assistant:** provides a guided workflow to collect customer information, enter current consumption and expenditure, configure the quotation and generate a PDF document.

The application separates price-list management from individual quotations. This makes it possible to update commercial offers and promotions without modifying previously created quotations.

## Main Features

- **Two User Experiences:** separate entry points for customers and shop assistants.
- **Customer Data Collection:** records customer, store and consultant information.
- **Consumption Analysis:** supports electricity, gas or combined quotations, using current consumption and expenditure.
- **Offer Comparison:** compares configured tariff options, including Fix, Flex and Flat.
- **Promotion Management:** applies the promotions configured in the price lists.
- **Quotation Preview:** allows the shop assistant to review the result before saving or exporting it.
- **PDF Generation:** creates a document that can be presented to the customer.
- **Local Archive:** stores quotations and customer records in a folder selected on the computer.
- **Price List Editor:** maintains commercial price lists separately from individual quotations.
- **Authentication:** provides separate access for shop assistants and administrators in the online version.

## How It Works

The application follows a guided process:

1. The user selects the Customer or Shop Assistant area.
2. The shop assistant authenticates using the appropriate account.
3. The application records customer, store and consultant information.
4. The assistant selects electricity, gas or both and enters the relevant consumption and current expenditure.
5. The application compares the configured offers and promotions.
6. The quotation can be previewed, saved locally and exported as a PDF.

Price-list publication is handled separately through an administrative workflow.

## Architecture

The application combines browser-based functionality with cloud services for authentication and protected administrative operations.

```text
Browser
  ├─ Customer interface
  ├─ Shop Assistant interface
  ├─ Quotation form and preview
  ├─ PDF generation
  ├─ Local quotation archive
  ├─ Firebase Authentication and Firestore
  └─ Cloudflare Worker
        ├─ Protected session checks
        └─ Price-list publication through GitHub API
```

The local archive and online authentication are separate mechanisms. Quotations are stored in the folder selected by the user, rather than in the Worker session store.

## Technologies

- HTML, CSS and JavaScript
- Firebase Authentication
- Cloud Firestore
- Cloudflare Workers
- Cloudflare KV
- GitHub Contents API
- GitHub Pages
- PDF generation library

## Screenshot

Public application entry page:

![Preventivatore Energia public entry page](docs/screenshots/live-home.webp)

The screenshot shows the two available user experiences without exposing customer information.

## Demonstration and Limitations

The public entry page is available at:

https://mbrp95.github.io/Preventivatore/

The application can also be served locally. The shop-assistant and administrator credentials, together with the signing key, must be configured through the environment variables documented in `.dev.vars.example`.

Commercial calculations depend on the configured price lists. Before using a quotation with a real customer, the applicable commercial conditions must always be checked.

## Project Contribution

My contribution focused on the commercial workflow and the requirements behind the application.

I defined the information needed to prepare a quotation, the distinction between customer and shop assistant activities, the promotion rules and the structure of the final document.

I also designed the application workflow and coordinated AI-assisted development, testing the resulting features against the intended commercial process.
