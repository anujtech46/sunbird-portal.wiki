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
      * Server-2-Server [Server -2- Server] (https://www.websequencediagrams.com/#open=403388)
      * [I'm an inline-style link](https://www.google.com)
      * Client-2-Server (https://www.websequencediagrams.com/#open=403646)
  ## Scholarship
      * Server-2-Server (https://www.websequencediagrams.com/#open=403410)
[I'm an inline-style link](https://www.google.com)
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