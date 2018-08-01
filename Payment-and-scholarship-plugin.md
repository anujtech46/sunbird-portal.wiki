This plugin has divided into the different module.
1. Shopping cart plugin
2. Scholarship plugin
3. Payment plugin
4. Payment provider plugin

# Shopping cart plugin
   ### Do:
 It will provide api's to create/update/read/delete the order. Basically you can perform CRUD operation.
   ### Don't: 
It will not do payment.
   ## Schema
# Scholarship plugin
   ### Do:
 It will provide the api's to get the scholarship
   ### Don't: 
It will not do anything with order and payment.
   ## Schema
# Payment plugin
   ### Do:
 It will provide the api's related to collect the payment.
   ### Don't: 
It will not do anything with order and scholarship.
   ## Schema

Goals: 
1- paid course 
2- collect payment
5- Give scholarship
3- payment gateway
4 Any payment gateway

Background:Before starting 
  upi 

Assumption:
  1- Ekstep bank
  2- pay only for 1 at a time
  3- Security
    1: https

Proposal:

Design: 
  Server to Server

  Client to Server
    


   