# Release Notes

## Overview
Efficient billing processes are critical to the delivery of satisfactory cardholder experiences. Retail CMS provides a set of tools to flexibly manage the complete billing process. This includes configuration of the billing cycle, calculation of fees associated with a specific product catalog, and generation of billing statements.  

## What's New in this Release?
| Feature | Benefits | Description |
| :---:   | :---:    | :---:       |
| Bill Calculation | Ensures accuracy of billing | Automatically calculates the finalized bill including monthly charges and arrears from the previous billing cycle. Issuers can also specify the minimum bill amount to be paid by the cardholder. |
| Bill Statement  | Detailed itemized statement ensures transparency and enables issuers to collect money in time | Generates the finalized bill statement that includes the monthly charges and any cycle arrears for an account |

### How does the Bill Calculation Work?
Retail CMS calculates the total billed amount as well as the minimum due amount to be paid by cardholders.
#### Calculate the Total Bill Amount
Retail CMS calculates the total billed amount for each cardholder. The system automatically retrieves account bill units -- current month transactions, unpaid amounts from the previous billing cycle, unpaid revolving amounts, and current month transactions to generate the bill amount.
| `Total Billed Amount = Total Minimum due amount + Total revolving amount + Current month's transaction amount + Sum of unpaid bucket amounts+ Total revolving amount` |
| :---:   |

#### Calculate the Minimum Due Bill Amount  
FSS Retail CMS calculates the minimum due amount for the billing month. Whilst calculating the minimum due amount, the system considers the current month's transactions performed by the cardholder as well as any due percentage applicable to outstanding transactions.
| `Total Minimum Due = Calculated minimum due amount of that month's transactions + Unpaid minimum due amount of previous month transactions + Minimum due percentage applied on the previous month revolving transactions` |
| :---:   |

### How Does the Bill Statement Work?
When the billing is run, Retail CMS generates the billing statement that includes the monthly bill and any account-related arrears. The billing statement is e-mailed to the customer and is also accessible to customer care staff to answer any bill-related queries.
#### Bill Statement Details
* Balance from the previous billing cycle
* Summary and detailed list of payments, credits, purchases, balance transfers, cash advances, fees, interest, and other transactions
* Breakdown of the types of balances on the card account and the interest rate and charges for each
* Minimum payment due
* Payment due date
* Card holder’s credit limit and available credit 
* Domestic transactions including the date, description of the transaction, and the amount.
* Number of days in the billing period
* Total amount of interest and fees paid year-to-date
* Contact information for the credit card issuer
* Rewards earned or redeemed, if applicable 
 
