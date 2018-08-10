# Goals

To develop a payment plugin for Sunbird which would enable the organizations providing the course to 

* Collect payment for courses through UPI payment address or other means like the credit card, debit card or net banking.
* Provide the ability for institutions to sponsor scholarships for students who successfully complete a paid course
* Integrate with any payment provider such as a bank or a payment gateway


# Background

Sunbird provides functionality for courses to created and for students to enroll and complete a course. For the 500k.ai project we are looking for methods where courses can be subscription based, i.e. the student must pay some money for the course material.

This document describes the design and implementation of a plugin which would enable course administrators to collect payment for their course.

# Assumptions
Some assumptions are made for this plugin at the present time. These are

    * Student will purchase one course at a time, this constraint can be relaxed in future versions to allow checkout for a basket of items
    * At present the payment gateways integrated with only support Indian currency
    * We verify the paying user's Sunbird account details via the Sunbird Keycloak SSO module

# Proposal
    
We divided the functionality into different plugins to maximize the ability to compose plugins.
    1. *Shopping cart plugin* which maintains the state of what a student wishes to purchase
    2. *Payment plugin* which manages the state of one or more payments against an order
    3. *Provider plugin* which manages the transaction with the payment gateway or bank

# Design

## Collect payment

There are two different modes of collecting a payment -
1. The payment collection UI in the browser initiates API calls with the provider's backend APIs and completes the transaction in the UI. The UI then updates the Sunbird backend to indicate that the transaction is complete. We call this mode Client-2-Gateway (C2G) collection.

2. The payment collection UI in the browser routes the API calls with the provider's backend APIs via an intermediate backend server and completes the transaction in the Sunbird backend. The backend then indicates to the UI that the transaction is complete. We call this mode Server-2-Gateway (S2G) collection.
### Client-2-Gateway
 * Workflow: (https://tinyurl.com/ycjv7jvk)
 * Failure handling
    * If the failure happens between step 1-6. The user can restart the payment.
    * If the failure happens between step 8-9. <https://www.tinyurl.com/y9qxeb78>
    * If the failure happens in step 10. (Need suggestions)
    * If the failure happens between 11-14. We store the order id with status in the file and update the status using cron job.

### Server-2-Gateway
 * Workflow: (https://tinyurl.com/yc3ohnm6)
 * Failure handling
    * If the failure happens between step 1-11. The user can restart the payment.
    * If the failure happens between step 12-14. (Need suggestions)
    * If the failure happens between step 15-16. (Need suggestions)
    * If the failure happens between 17-18 and 21-22. We store the order id with status in the file and update the status using cron job.


## Scholarship
 * Workflow: (https://tinyurl.com/yac7hj28)
 * Failure handling
    * If the failure happens between step 1-11. The user can restart the payment.
    * If the failure happens between step 12-14. (Need suggestions)
    * If the failure happens between step 15-16. (Need suggestions)
    * If the failure happens between 17-18 and 21-22. We store the order id with status in the file and update the status using cron job.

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