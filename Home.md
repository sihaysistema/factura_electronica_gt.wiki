# Factura Electronica Guatemala

## 1. Purpose
This application is designed to allow the creation of signed electronic invoices as per Guatemalan requirements through an electronic invoice generation service provider (EIGSP). Many local companies offer Electronic Invoice Generation through their own web portals, which despite the advantages of using signed electronic invoices, make it cumbersome to keep records centralized and unified. Any company operating their accounting, stock and price lists on their own enterprise management software separately will have to duplicate data entry if they already have an accounting system. This makes it cumbersome and time consuming to keep records centralized and unified. This application resolves this, building upon ERPNext's existing Sales Invoice DocType, greatly automating the process of generating a Signed Electronic Invoice. 

## 2. Features
* Easily generate electronic invoice with the click of a button. Adds only one step to the workflow for managing Sales Invoices.
* Minimal dialog generation: Only serious errors will generate dialogs.
* Simple error management: You either generate the electronic invoice or you don't. Errors in dialog will point you in the right direction for fast resolution.
* Separate Application Icon on the Desk (can hide it if desired)
* Single configuration pane
* Keeps individual transaction data for each invoice generated (for auditing and verification purposes)
* Allows you to match EIGSP DocTypes with your ERPNext DocTypes based on the Naming Series prefix through a dropdown menu. 
* Allows you to enter the required three digit alphanumeric UOM codes required by the EIGSP and tax authority, directly on the Unit of Measure
## Extra features
* Configure excise taxes on a per item basis (Tax per Unit of Measure)
* Specify the account on which the excise tax for a Sales Invoice or a Purchase Invoice will be tallied.
* Automatically estimate and account for the correct taxes when items with excise taxes are present on the Sales or Purchase Invoices 
* Automatically sets the pre-configured account for recording excise taxes for Sales and Purchase invoices.

## 3. Requirements
An account with monthly service with such a companies is required for this application to work. Such a service costs approximately $40 a month as of 2017.

## 4. Configuration
For each Sales Item UOM, you need to manually enter the desired three digit code.

## 5. Usage
### New Sales Invoices
From the Desk, go to Accounts> Sales Invoice
Click on New
Enter the Customer, Items, Quantity, price, taxes, etc.
Save
Verify data is correct
Submit for validation in ERPNext
Click on "Generate Electronic Invoice"
The data will be automatically sent to the server and a signed public key returned (CAE)

User creates and saves a Sales Invoice in ERPNext.
User Submits the invoice for Validation in ERPNext.
User clicks the Electronic Invoice Generation Button.

### Existing Sales Invoices (prior to installation)

## 6. Upcoming Features
* POS Support
* Automated selection of three digit codes based on existing UOMs  (Bayesian or AI derived selection?)

## 7. Supported Electronic Invoice Generation Services
* [Infile](https://www.infile.com/app/index.php)



