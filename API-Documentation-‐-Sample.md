Welcome to the Saranya-TW-Portfolio wiki!

# API Documentation - Sample 
## Introduction of API
API documentation is a technical content deliverable, which contains instructions about how to access the API, authorize, and effectively use and integrate with an API. It’s kind of a manual containing all the information required to work with the API, with details about the functions, resources, request and response parameters, return types, and more. 

## Overview of Card Management System (CMS)
Card Management Suite is a comprehensive state-of-the-art card issuance and management system that can manage multi-application EMV smart cards and magnetic stripe cards. It is a one-stop-shop to manage the end-to-end life cycle of cards from application processing to reissuance or account closure. It is a robust and secure suite that enables issuers to create various programs/products for debit and credit cards.

## How to Access with API
To connect with the API, you need to use the **https://api.cmssample.com/** URL. You need to register for an account to get full access.

## API Authentication 
Follow the below procedure to authorize and authenticate yourself.
### Get API Keys
1. Log on to the **CMS Account**.
1. Open the **Developer Mode** and select the respective **API folder**.
1. Search for the **API keys** folder.
1. Copy your **Secret key**.

### Create New Environment
1. Log on to the **Postman** application.
1. Go to the **Collection **menu and add the new **APIs** to the collection.
1. Create a Fork for the added API to make a copy of it.
1. Go to the Environment menu and create a new environment.
1. Select the **variable** and provide input as "secret_key".
1. In the **Current value**, paste the secret API Key, which you copied.
1. Click **Save**. 
### Authorization
1. Under the **Collection** menu click on the forked API collection.
1. Under the **Authorization ** tab, you can select the authorization **Type** as **Bearer Token**.
1. In **Token**, type **{{** and select the variable name **secret_key** which you created in the environment. 
1. Click **Save**. 
Now your API setup is ready to authenticate your API calls.

## List of Response Codes

| Code  | Description | 
| :---: |    :---:    | 
|`200`  | Standard response for successful request |
|`404`  | The request resource could not be found |

## Card Management API Functions
As a developer, you can perform the following using the Card Management API:
1. Issue New Card
1. Block/Unblock Card
1. Set Card Limit
1. Report Lost/Stolen Card

### Issue New Card API
Using this API, you can send the request to issue a new card to the customer with the card type, limit, and expiry date.
#### Method(s) Used:
The `POST` method only can be used.
#### Endpoints
`{{base_url}}/cards/issue`
#### Response
The success response (code 200) is shown below:
`{`
    `"cardId": "ABC123",`
    `"customerId": "123456789",`
    `"cardType": "debit",`
    `"limit": 1000,`
    `"expiryDate": "2025-12-31"`
`}`
#### Parameters
| Parameters | Description | Type | Value |
| :---:      |    :---:    | :---:| :---: |
| cardId    | This is the 6-digit alphanumeric card identification number generated during card issuance | Mandatory| For example; Abs123 |
| customerID    | This is the 9-digit numeric customer identification number | Mandatory| For example; 123456789|
| cardType   | This is the type of the card | Mandatory| For example; debit or credit |
| limit  | This is the Card debit/credit card limit| Mandatory| For example; 1000 |
| expiryDate  | This is the Card expiry details | Mandatory| For example; 2025-12-31 |

### Block/Unblock API
Using this API, you can send the request to block/unblock the payment card such as a credit or debit card issued to the customer to enhance security and provide users with control over their cards.
#### Method(s) Used:
The `PUT` method only can be used.
#### Endpoints
`{{base_url}}/cards/block-unblock`
#### Response
The success response (code 200) is shown below:
`{`
    `"cardId": "ABC123",`
    `"customerId": "123456789",`
    `"cardType": "debit",`
    `"blocked": true,`
    `"expiryDate": "2025-12-31"`
`}`
#### Parameters
| Parameters | Description | Type | Value |
| :---:      |    :---:    | :---:| :---: |
| cardId    | This is the 6-digit alphanumeric card identification number | Mandatory| For example; Abs123 |
| customerID    | This is the 9-digit numeric customer identification number | Mandatory| For example; 123456789|
| cardType   | This is the type of the card | Mandatory| For example; debit or credit |
| blocked  | This is to block the payment card | Mandatory| For example; true/false |
| expiryDate  | This is the Card expiry details | Mandatory| For example; 2025-12-31 |


### Set Card Limit API
Using this API, you can send the request to set or update the daily or monthly limit associated with a payment card, such as a credit or debit card. 
#### Method(s) Used:
The `PUT` method only can be used.
#### Endpoints
`{{base_url}}/cards/set-limits`
#### Response
The success response (code 200) is shown below:
`{`
    `"cardId": "ABC123",`
    `"customerId": "123456789",`
    `"cardType": "debit",`
    `"dailyLimit": 500,`
    `"monthlyLimit": 2000,`
    `"expiryDate": "2025-12-31"`
`}`
#### Parameters
| Parameters | Description | Type | Value |
| :---:      |    :---:    | :---:| :---: |
| cardId    | This is the 6-digit alphanumeric card identification number | Mandatory| For example; Abs123 |
| customerID    | This is the 9-digit numeric customer identification number | Mandatory| For example; 123456789|
| cardType   | This is the type of the card | Mandatory| For example; debit or credit |
| dailyLimit| This is to set or update daily limit | Mandatory| For example; 500 |
| monthlyLimit  | This is to set or update monthly limit | Mandatory| For example; 2000 |
| expiryDate  | This is the Card expiry details | Mandatory| For example; 2025-12-31 |

### Report Lost/Stolen Card API
Using this API, you can send a request to report the loss or theft of a payment card, such as a credit or debit card to secure payment instruments. The 
#### Method(s) Used
The `POST` method only can be used.
#### Endpoints
`{{base_url}}/cards/report-lost-stolen`
#### Response
The success response (code 200) is shown below:
`{`
    `"cardId": "ABC123",`
    `"customerId": "123456789",`
    `"cardType": "debit",`
    `"reportType": "lost",`
    `"expiryDate": "2025-12-31"`
`}`
#### Parameters
| Parameters | Description | Type | Value |
| :---:      |    :---:    | :---:| :---: |
| cardId    | This is the 6-digit alphanumeric card identification number | Mandatory| For example; Abs123 |
| customerID    | This is the 9-digit numeric customer identification number | Mandatory| For example; 123456789|
| cardType   | This is the type of the card | Mandatory| For example; debit or credit |
| reportType| This is to mention the report type | Mandatory| For example; lost or stolen |
| expiryDate  | This is the Card expiry details | Mandatory| For example; 2025-12-31 |

