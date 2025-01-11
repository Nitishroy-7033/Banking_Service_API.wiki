Key Features
## Account Management
* Open Account
* Login 
* Edit Account
* Delete Account
* Block Account
## Account Types
* Current Account
* Savings Account
## Card Services
* Credit Card Management
* Debit Card Management
* PIN Services (Create, Change, Forgot)
## ATM Services
* Withdraw Money
* Check Balance
## Phone Banking
* Create Phone Banking Access
* Update Phone Banking Information
* Block Phone Banking
* Change Phone Banking PIN
## Internet Banking
* Create Internet Banking Access
* Update Internet Banking Information
* Block Internet Banking
* Change Internet Banking PIN
## UPI Services
* Create UPI ID
* Fetch UPI ID
* Delete UPI ID
* Block UPI ID
## Reward Points System
* Earn Reward Points (e.g., from shopping)
## Transaction History
* View Transaction History

# Database Schema
## User
`{
    "userId": "UUID",                     
    "firstName": "String",                
    "lastName": "String",                 
    "email": "String",                    
    "phoneNumber": "String",              
    "passwordHash": "String",             
    "accounts": [],
    "cards": [],
    "isVerified": "Boolean",              
    "verificationDate": "DateTime",       
    "createdAt": "DateTime",              
    "updatedAt": "DateTime"               
  }`

## Account 
`{
    "accountId": "a1b2c3d4-5678-9101-1121-314151617181",
    "userId": "u1b2c3d4-5678-9101-1121-314151617181",
    "accountType": "SAVING",
    "accountName": "Emergency Fund",
    "balance": 8000.50,
    "currency": "USD",
    "interestRate": 2.5,
    "overdraftLimit": null,
    "accountStatus": "ACTIVE",
    "blockedReason": null,
    "blockedAt": null,
    "lastTransactionDate": "2025-01-10T15:45:00Z",
    "minimumBalance": 500.00,
    "rewardPoints": 120,
    "createdAt": "2024-12-01T10:00:00Z",
    "updatedAt": "2025-01-10T15:45:00Z",
    "closedAt": null
}
  `