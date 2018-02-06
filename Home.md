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
* Given the compliance need for excise taxes such as fuel, tobacco, alcohol, cement, and others, each Item now has three checkboxes to specify if item is fuel, a good or a service. This division allows local accountants to generate a purchase book (Libro de Compras) in the format specified by the local tax authority (SAT), by using these selectors to categorize individual items in the Sales Invoice, adding each category properly, estimating their sales tax, net of excise tax properly, and then simply showing these totals in a Sales Invoice report with the proper fields (columns) chosen.
## 3. Requirements
An account with monthly service with any of the EIGSP companies is required for this application to work. Such a service costs approximately $40 a month as of 2017.

## 4. Installation
To install this application, you must have ERPNext up and running. Please note: This will only work in self-deployed instances of ERPNext installations as of February 2018. Work is underway to bring the excise tax portion to the ERPNext software core.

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

**Desk > Setup > Data > Naming Series**

Where it says Select Transaction, select **Sales Invoice**

Follow the rules to enter the series on each separate line, using data furnished by your Electronic Invoice Service Provider, for example:

FACE63XY.

NDE65XYZ.

NCE64XYZ.

Mark the check that says "User must always select".

Click Update

### SKIP 5.3 Configure excise taxes (Pending, SKIP!!)
For each Item which has an excise tax, you need to enter the amount per UOM, and the account where you wish to record the tax. Taxes for sales items usually go on a Liability account designed for that purpose: "Excise Tax Payable". Taxes for purchase items usually go on an Expense account for that purpose: "Excise Taxes Paid".

### 5.4 Configure your access credentials, parameters and invoice series for the EIGSP

Go to **Desk > Factura Electronica > Setup > Configuracion Factura Electronica**

**5.4.1** Click on "New"

Servicio Factura Electronica: **ACTIVAR**  (Activated)

Generacion Factura: **MANUAL**
*MANUAL: User presses a button in a valid Sales Invoice to generate it. 
*AUTOMATICO: Electronic invoice is immediately generated upon validating a Sales Invoice in ERPNext. This is useful for POS sales where time is of the essence. We estimate it takes 2 seconds to generate it.

**5.4.2** Credentials:

Clave: **A 64 character Hexadecimal value, furnished by EIGSP**
Example: **BCA8C5C85D0FE9BC781AE1E2D7502BF62474B131C3D5AC2A237D23E82A2AAC33**

Usuario:  Username furnished by EIGSP

Validador: **false**

Codigo Establecimiento: **1** (Option to change will be added in the future), verify the pre-agreed number with your EIGSP

Descripcion Otro Impuesto: N/A (Remnants of development, will be removed in future releases)

Importe Exento: 0 (Remnants of development, will be removed in future releases)

Importe Otros Impuestos: 0 (Remnants of development, will be removed in future releases)

ID Dispositivo: **001**  Verify with service provider, will have options for more devices according to POS profiles to enable multiple devices generating invoices.

NIT GFACE: 12521337  (Fixed number, the Tax ID of service provider.)

Importe Total Exento: 0 (Remnants of development, will be removed in future releases)

Afecto al regimen 29-89: YES or NO (Unchecked).  Default: **NO**

Regimen ISR: **RET_DEFINITIVA**  Consult with your accountant to chose the proper value.

**5.4.3** Series configuration

Click on **Add Row** to add a row.

The first item will be a drop down where you can select the series configured previously in Setup (Step 5.2)

Select the Document Type according to EIGSP. For an electronic Sales Invoice, select **FACE**

Enter the Series name furnished by your EIGSP, usually a pair or trio of UPPERCASE letters, such as **XY** as seen on the last digits before the period dividing numbering in the naming series specified previously. Example: For **FACE63XY.** the data in this field would be: **DB**

Enter the resolution number furnished by your EIGSP.  Example: **2018567801913406**

If no more fields are visible, click on the down ▼ arrow to see the remaining fields in a pop up dialog.
Enter the resolution date furnished by your EIGSP. Example: **01-10-2017**

Enter the Fiscal Authority's two digit code for this document type: **63**

Finally, select the Document status: **ACTIVO**. Status can also be **INACTIVO** or inactive.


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
* Porting this application other doctypes such as the purchase invoice so that data is properly calculated from a quotation all the way to the final invoice (Purchase and Sales sides), to provide complete data even before an invoice is created in ERPNext.
* Print format for Purchase Book (Libro de Compras) amd (Libro de Ventas) for tax declaration purposes
* Data format for submitting the Sales and Purchase Book using web based services, manually
* Data format for submitting these tax declarations directly to the tax authority with proper credentials.

## 7. Supported Electronic Invoice Generation Services
* [Infile](https://www.infile.com/app/index.php)

Note: Currently we support only this service provider, but it is not meant as an endorsement of their services. It is simply because it is the first and most readily available service at hand. In the future, we expect to add more Electronic Invoice Generation Service Providers.