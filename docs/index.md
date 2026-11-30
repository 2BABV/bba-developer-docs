---
title: Developer Documentation
hide:
  - navigation
---

<section class="docs-intro" aria-labelledby="welcome-to-2ba-developer-documentation" markdown>

<div class="docs-intro__copy" markdown>

# 2BA Developer Documentation { #welcome-to-2ba-developer-documentation }

Connect your software to 2BA.
{ .docs-intro__lead }

Explore the APIs for product and environmental data, get an access token, or find the integration guide for your platform.

[Browse APIs :octicons-arrow-down-16:](#apis-specifications){ .md-button .docs-intro__action }

</div>

</section>

## APIs & Specifications

<div class="grid cards" markdown>

-   :material-api:{ .lg .middle } **Product Data OpenAPI**

    ---

    REST API specifications based on the ETIM xChange datamodel — product data, trade items, designed for programmatic consumption.

    [:octicons-arrow-right-24: Explore the OpenAPI](https://product-data-openapi.2ba.nl/){ target=_blank }

-   :material-code-braces:{ .lg .middle } **2BA WCF API**

    ---

    WCF-based web services (SOAP and JSON) for accessing 2BA product data, classifications, and trade item information.

    [:octicons-arrow-right-24: General documentation](api/wcf-introduction.md)  
    [:octicons-arrow-right-24: API documentation](https://api.2ba.nl/1/docs/index.html?url=/1/docs/swagger.json){ target=_blank }

-   :material-leaf:{ .lg .middle } **Environmental Data API**

    ---

    2BA's implementation of the Ketenstandaard API Specs for environmental data (Milieudata).

    [:octicons-arrow-right-24: Explore the API](https://environmental.api.2ba.nl/scalar/v1){ target=_blank }

</div>

## Identity & Security

<div class="grid cards" markdown>

-   :material-shield-key:{ .lg .middle } **OAuth2 / Identity**

    ---

    Shared authorization layer used across 2BA products (WCF API, Unifeed, and more). Learn how to acquire and refresh access tokens.

    [:octicons-arrow-right-24: OAuth2 documentation](oauth2/index.md)

</div>

## Integrations & Platforms

<div class="grid cards" markdown>

-   :material-swap-horizontal:{ .lg .middle } **Unifeed**

    ---

    Unifeed is 2BA's platform for standardised product data exchange. Integrate your ERP or e-commerce system with Unifeed to sync product information automatically.

    [:octicons-arrow-right-24: Unifeed documentation](https://www.2ba.nl/documentatie/unifeed/introductie/){ target=_blank }

</div>

## Need help?

Contact us at [helpdesk@2ba.nl](mailto:helpdesk@2ba.nl), visit our [contact page](https://www.2ba.nl/contact/){ target=_blank }, or open an issue on [GitHub](https://github.com/2BABV/developer-docs/issues).
