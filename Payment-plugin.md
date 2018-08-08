# Goals

To develop a payment plugin for Sunbird which would enable the organisations providing the course to 

   * Enable & collect payment for courses through UPI or other means like credit card, debit card or netbanking.
   * Provide scholarship for users who successfully complete the course
   * The plugin can be integrated with any payment provider


# Background

# Assumptions
    * We can purchase one item at a time.
    * Accept only Indian currency
    * Accept amount in paisa
    * Verify user token with keycloak SSO.

# Proposal
    * We divided into several plugins.
       * Shopping cart plugin
       * Payment plugin
       * Payment provider plugin

# Design
  ## Collect payment
    There are two way to collect payment
* [Server -2- Server] (https://www.websequencediagrams.com/?lz=dGl0bGUgc2VydmVyLTItAAMGIENvbGxlY3QgcGF5bWVudCBmbG93CgpOb2RlanMgLT4gREI6IEluc2VyABkKZGF0YSB3aXRoIHN0YXR1cyAKREIgLT4gAC8GOiBTdWNjZXNzL0ZhaWx1ZXIAQgtQAF4HR2F0ZXdheTogSW5pdGlhdGUAdglyZXF1ZXN0IChJZiBzAEIGcykKICAgACwQAGUMUmVzcG9uc2UgKABZCGkAUQdkIG9yIG5vdCkKbm90ZSByaWdodCBvZgCBJAcAUwVJZiBzb21laG93IG5vdCBhYmxlIHRvIGdldCByAFEHAHsFd2l0aGluIGVsYXBzZSB0aW1lKDUgbWluKS4gV2Ugd2lsbCBjYWxsIGdldACBKwUAghUHYXBpAEcIdGhlAIIrBwplbmQgbm90ZQCCAhogOiBHZXQgUwCCXQUoaWYAbQUgaXMgbW9yZSB0aGFuIDVtaW4pCgCCCBAAgn0NAIMaBnJlc3VsdACDRg9VcGRhdACBCAkAgzYMIACDOQpmAIM-BQCCIxppZiBkYiBvcGVyYXRpb24gZmFpbGVkIHdlIHB1AIQiB2luIACCCgZvbWUgZmlsZSBhbmQgdQByDCB1c2luZyBjcm9uIGpvYgCCFAoAgUwRAIEYDENhbGxiYWNrIEFQSSAoAIFkB29mAINxCwCERgcAg0c2YwBYBwCCUIEtAINXJSAAg3QJAIRYBgCHKBcAg3cFcgCDAnsK&s=roundgreen)
* [Client-2-Server] (https://www.websequencediagrams.com/?lz=dGl0bGUgQ2xpZW50IC0yLSBTZXJ2ZXIgY29sbGVjdCBwYXltZW50CgphdXRvbnVtYmVyOwpQb3J0YWwtPk5vZGVqczogU3RhcnQgUAAkBwAQBiAtPgAKCCBHYXRld2F5IDogQ3JlYXRlIG9yZGVyIAoAEBAgLT4gAEwIUmVzcG9uc2Ugd2l0aAAqB2RhdGEAVAtEQjogSW5zZXJ0ABQMREIAOwxTdWNjZXNzL0ZhaWx1cmUAgREMAIFABTogUmV0dXJuIHIAaQcKAIFVCSsAOgpibWkAgUwUREI6IFVwZGF0ZSBzdGF0dXMgb2YgTwCBVwVJZCAAbhxlcgB3E0lmIGYAgSEGIChyAIERBSkAgjMaOiBpZgCBVgggKEluaXRpYXRlAIMoCCkAgksRAIJQCwCBJg0oAIMdCGkAPAdkIG9yIG5vdCkKbm90ZSByaWdodCBvZgCDEgcKICAgIElmIHNvbWVob3cgbm90IGFibGUgdG8gZ2V0AII9CiAgIACDNgVpbiBlbGFwc2UgdGltZSg1IG1pbikuIFdlIHdpbGwgY2FsbCBnZXQAUwUAgj4HYXBpAEcIdGgAglMICmVuZCBub3QAgzYNAIRPEUdldCBTAIFSBmlmAG0FIGlzIG1vcmUgdGhhbiA1bWluAIIKEgCEJA0Ag0MGcmVzdWwAg08dAIRcDSAAhGAKAIM-BWUAgiMaaWYgZGIgb3BlcmF0aW9uAINuBWVkIHdlIHB1dACFXgUgaW4gAIIKBm9tZSBmaWxlIGFuZCB1AIRdDXVzaW5nIGNyb24gam9iAIILEy0AhVIPAIJABwCHNgYgLT4gAIVXCVB1bGxpbmcAhTkLAIRJBmx0ZWQgdHhuAIQyGiA6IENhbGxiYWNrIEFQSSAoAII3B29mAIREC3R4bgCEFjZjAFQHAIMfgS0AhCYlIACILwkAhScGAIkeFwCIBwcAg0qBAiAAhEYHIACKJgkAgTEHCgo&s=roundgreen&h=J9SQ4gYJO3EaXGmb)
  ## Scholarship
* [Server-2-Server] (https://www.websequencediagrams.com/#open=403410)
  ## Failure handling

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
    * How we have to handle failure case. Suppose we are getting the response from payment provider, But update status in DB failed.

# Not Doing