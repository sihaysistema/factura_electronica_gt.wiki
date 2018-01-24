# Factura Electronica Guatemala

## 1. Purpose
This application is designed to allow the creation of signed electronic invoices as per Guatemalan requirements through an **Electronic Invoice Generation Service Provider** (EIGSP). Many local companies offer Electronic Invoice Generation services through their own web portals, which despite the advantages of using signed electronic invoices (little or no paper usage), make it cumbersome to keep records centralized and unified. Any company operating their accounting, stock and price lists on their own enterprise management software will have to duplicate data entry on the EIGSP web portal if they already have an accounting system. This makes it cumbersome and time consuming to keep records centralized and unified. This application resolves this, building upon ERPNext's existing Sales Invoice DocType, greatly automating the process of generating a Signed Electronic Invoice. 

## 2. Features
* Easily generate an electronic invoice with the click of a button. Adds only one step to the workflow for managing Sales Invoices.
* Minimal dialog generation: Only serious errors will generate dialogs.
* Simple error management: You either generate the electronic invoice or you don't. Errors in dialog will point you in the right direction for fast resolution.
* Separate Application Icon on the Desk (can hide it if desired)
* Single configuration pane
* Keeps individual transaction data for each invoice generated (for auditing and verification purposes)
* Allows you to match EIGSP DocTypes with your ERPNext DocTypes based on the Naming Series prefix through a dropdown menu. 
* Allows you to enter the required three digit alphanumeric UOM codes required by the EIGSP and tax authority, directly on the Unit of Measure
## Extra features
These features were added because it is a requirement for each electronic invoice to notify if any excise taxes are present.
* Configure excise taxes on a per item basis (Tax per Unit of Measure)
* Specify the account on which the excise tax for a Sales Invoice or a Purchase Invoice will be tallied.
* Automatically estimate and account for the correct taxes when items with excise taxes are present on the Sales or Purchase Invoices 
* Automatically sets the pre-configured account for recording excise taxes for Sales and Purchase invoices.

## 3. Requirements
An account with monthly service with any of the EIGSP companies is required for this application to work. Such a service costs approximately $40 a month as of 2017.

## 4. Installation
To install this application, you must have ERPNext up and running.
### 4.1 Login to your ERPNext server vía SSH

`ssh [user]@[server-address]`

### 4.2 Go to the frappe-bench directory

`cd /home/frappe/frappe-bench/`

### 4.3 Change to the frappe user, (or the user different from root that you installed erpnext with)

`su frappe`

### 4.4 Use the bench get-app command

`bench get-app https://github.com/sihaysistema/factura_electronica_gt.git`

### 4.5 Install the application - Part 1

`bench install-app factura_electronica`

### 4.6 Install the application - Part 2

**4.6.1** On the web browser, start a session on erpnext (login to erpnext)

**4.6.2** Go to **Setup > Applications > Application Installer**

**4.6.3** Click on **Select Category...**

**4.6.4** Select **Not set**

**4.6.5** You will see the icon for our app and **Factura Electronica**, with a purple **Install** button. Click on it.

**4.6.6** Done!

## 5. Configuration

### 5.1 Units of Measure

You must modify all frequently units of measure to have three digit codes, as per INFILE's Units of Measure Catalog: "Catalogo Unidades de Medida". Please see the Wiki Page listing the accepted Units of Measure code.
To do this: 
**Desk > Stock > Tools > Unit of Measure (UOM)**

Click on the desired **Unit of Measure** Example: _Nos._ or _Unit_

You will now see a new field: "Codigo Unidad de Medida"

Select **one** of any of these acceptable three digit codes, without leading or trailing spaces from the Units of Measure Catalog:
* **UN**
* **UND**
* **UNI**

Save

### 5.2 Series configuration
You need to add the series given to you by your Electronic Invoice Service provider to the **Sales Invoice** DocType

**Setup > Data > Naming Series**

Where it says Select Transaction, select **Sales Invoice**

Follow the rules to enter the series on each separate line, using data furnished by your Electronic Invoice Service Provider, for example:

FACE63XX.
NDE65XYZ.
NCE64XYZ.

Mark the check that says "User must always select".

Click Update


For each Sales Item UOM, you need to manually enter the suggested three digit code.
For each Item which has an excise tax, you need to enter the amount per UOM, and the account where you wish to record the tax. Taxes for sales items usually go on a Liability account designed for that purpose: "Excise Tax Payable". Taxes for purchase items usually go on an Expense account for that purpose: "Excise Taxes Paid".
In the configuration pane, the credentials to access the EIGSP's API service must be entered. Some other configurations mus t be set (*more to come*).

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
This confirms that the Tax Authority has received notice of the Sales Invoice and has it on record.
If no public key has been returned, the Electronic Invoice has not been created.

### Existing Sales Invoices (prior to installation)
For pre-submitted or Validated invoices existing in ERPNext when you begin using the service:
Open each invoice and click on "Generate Electronic Invoice".
 
## 6. Upcoming Features
* POS Support: Generate the electronic invoice automatically upon registering a sale form the POS module, and print it immediately. Requires a working internet connection service for proper functioning.
* Automated selection of three digit codes based on existing UOMs (Bayesian or AI derived selection?)

## 7. Supported Electronic Invoice Generation Services
* [Infile](https://www.infile.com/app/index.php)

Note: Currently we support only this service provider, but it is not meant as an endorsement of their services. It is simply because it is the first and most readily available service at hand. In the future, we expect to add more Electronic Invoice Generation Service Providers.