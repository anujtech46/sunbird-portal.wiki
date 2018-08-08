# Goals

To develop a payment plugin for Sunbird which would enable the organisations providing the course to 

   * Collect payment for courses through UPI payment address or other means like credit card, debit card or netbanking.
   * Provide the ability for institutions to sponsor scholarships for students who successfully complete a paid course
   * Integrate with any payment provider such as a bank or a payment gateway


# Background

Sunbird provides functionality for courses to created and for students to enrol and complete a course. For the 500k.ai project we are looking for methods where courses can be subscription based, i.e. the student must pay some money for the course material.

This document describes the design and implementation of a plugin which would enable course administrators to collect payment for their course.

# Assumptions
Some assumptions are made for this plugin at the present time. These are

    * Student will purchase one course at a time, this constraint can be relaxed in future versions to allow checkout for a basket of items
    * At present the payment gateways integrated with only support Indian currency
    * We verify the paying user's Sunbird account details via the Sunbird Keycloak SSO module

# Proposal
    
We divided the functionality into different plugins to maximise the ability to compose plugins.
    1. *Shopping cart plugin* which maintains the state of what a student wishes to purchase
    1. *Payment plugin* which manages the state of one or more payments against an order
    1. *Provider plugin* which manages the transaction with the payment gateway or bank

# Design

## Collect payment

There are two different modes of collecting a payment -
1. The payment collection UI in the browser initiates API calls with the provider's backend APIs and completes the transaction in the UI. The UI then updates the Sunbird backend to indicate that the transaction is complete. We call this mode Client-2-Gateway (C2G) collection.

2. The payment collection UI in the browser routes the API calls with the provider's backend APIs via an intermediate backend server and completes the transaction in the Sunbird backend. The backend then indicates to the UI that the transaction is complete. We call this mode Server-2-Gateway (S2G) collection.

### [Server-2-Gateway] (https://www.websequencediagrams.com/?lz=dGl0bGUgc2VydmVyLTItAAMGIENvbGxlY3QgcGF5bWVudCBmbG93CgpOb2RlanMgLT4gREI6IEluc2VyABkKZGF0YSB3aXRoIHN0YXR1cyAKREIgLT4gAC8GOiBTdWNjZXNzL0ZhaWx1ZXIAQgtQAF4HR2F0ZXdheTogSW5pdGlhdGUAdglyZXF1ZXN0IChJZiBzAEIGcykKICAgACwQAGUMUmVzcG9uc2UgKABZCGkAUQdkIG9yIG5vdCkKbm90ZSByaWdodCBvZgCBJAcAUwVJZiBzb21laG93IG5vdCBhYmxlIHRvIGdldCByAFEHAHsFd2l0aGluIGVsYXBzZSB0aW1lKDUgbWluKS4gV2Ugd2lsbCBjYWxsIGdldACBKwUAghUHYXBpAEcIdGhlAIIrBwplbmQgbm90ZQCCAhogOiBHZXQgUwCCXQUoaWYAbQUgaXMgbW9yZSB0aGFuIDVtaW4pCgCCCBAAgn0NAIMaBnJlc3VsdACDRg9VcGRhdACBCAkAgzYMIACDOQpmAIM-BQCCIxppZiBkYiBvcGVyYXRpb24gZmFpbGVkIHdlIHB1AIQiB2luIACCCgZvbWUgZmlsZSBhbmQgdQByDCB1c2luZyBjcm9uIGpvYgCCFAoAgUwRAIEYDENhbGxiYWNrIEFQSSAoAIFkB29mAINxCwCERgcAg0c2YwBYBwCCUIEtAINXJSAAg3QJAIRYBgCHKBcAg3cFcgCDAnsK&s=roundgreen)

### [Client-2-Gateway] (https://www.websequencediagrams.com/?lz=dGl0bGUgQ2xpZW50IC0yLSBTZXJ2ZXIgY29sbGVjdCBwYXltZW50CgphdXRvbnVtYmVyOwpQb3J0YWwtPk5vZGVqczogU3RhcnQgUAAkBwAQBiAtPgAKCCBHYXRld2F5IDogQ3JlYXRlIG9yZGVyIAoAEBAgLT4gAEwIUmVzcG9uc2Ugd2l0aAAqB2RhdGEAVAtEQjogSW5zZXJ0ABQMREIAOwxTdWNjZXNzL0ZhaWx1cmUAgREMAIFABTogUmV0dXJuIHIAaQcKAIFVCSsAOgpibWkAgUwUREI6IFVwZGF0ZSBzdGF0dXMgb2YgTwCBVwVJZCAAbhxlcgB3E0lmIGYAgSEGIChyAIERBSkAgjMaOiBpZgCBVgggKEluaXRpYXRlAIMoCCkAgksRAIJQCwCBJg0oAIMdCGkAPAdkIG9yIG5vdCkKbm90ZSByaWdodCBvZgCDEgcKICAgIElmIHNvbWVob3cgbm90IGFibGUgdG8gZ2V0AII9CiAgIACDNgVpbiBlbGFwc2UgdGltZSg1IG1pbikuIFdlIHdpbGwgY2FsbCBnZXQAUwUAgj4HYXBpAEcIdGgAglMICmVuZCBub3QAgzYNAIRPEUdldCBTAIFSBmlmAG0FIGlzIG1vcmUgdGhhbiA1bWluAIIKEgCEJA0Ag0MGcmVzdWwAg08dAIRcDSAAhGAKAIM-BWUAgiMaaWYgZGIgb3BlcmF0aW9uAINuBWVkIHdlIHB1dACFXgUgaW4gAIIKBm9tZSBmaWxlIGFuZCB1AIRdDXVzaW5nIGNyb24gam9iAIILEy0AhVIPAIJABwCHNgYgLT4gAIVXCVB1bGxpbmcAhTkLAIRJBmx0ZWQgdHhuAIQyGiA6IENhbGxiYWNrIEFQSSAoAII3B29mAIREC3R4bgCEFjZjAFQHAIMfgS0AhCYlIACILwkAhScGAIkeFwCIBwcAg0qBAiAAhEYHIACKJgkAgTEHCgo&s=roundgreen&h=J9SQ4gYJO3EaXGmb)

### Failure handling
    * How we have to handle failure case. Suppose we are getting the response from payment provider, But update status in DB failed.


## Scholarship
* [Server-2-Server] (https://www.websequencediagrams.com/#open=403410)

## Interfaces
    

## Security
    * Https
    * JWT token
    * keyCloak user token

## Privacy
    * Payment detail (We are not storing any payment detail in DB as well as logs)
    * User identity (We are storing the only sunbird'ids in logs)

# UX

# Question

# Not Doing