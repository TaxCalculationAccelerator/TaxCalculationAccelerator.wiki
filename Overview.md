# Background 
Revenue Cloud hasn’t provided OOTB function to calculate tax without integrating with a 3rd party tax engine.

# Introduction
Tax Calculator is a tool that automatically calculates tax based on the configured shipping or billing address on quotes, orders, or invoices without the need for any third-party integration. 

This solution eliminates dependency on 3rd party tax engine and it uses your own configurable tax rates to apply tax based on geographic criteria.

It suits the country with simple tax scheme. For example: goods and service tax in Australia 10%, New Zealand 15%, Singapore 8% etc

Note:

The MVP doesn’t support multiple taxes applied to the same product. (i.e. GST+ stamp duty, CGST+ SGST/UTGST)

# Key Benefits
💡 No External Integration Required – Fewer points of failure, and no third-party costs or maintenance.

🔒 Greater Control & Configuration - Configure and manage tax rates within your own system. Allows for quick updates if tax rates change with future date, without relying on external systems.

📍 Address-Based Logic – Calculate tax dynamically using configured shipping or billing address fields across standard Salesforce objects like Quotes, Orders, and Invoices.

⚙️ Flexible Matching – Match address with tax rate using country/country code, state/state code,Tax Code to support difference combinations of these fields

🚀 Seamless Workflow Integration – Embed directly into your existing quote-to-cash process without disrupting user experience in Revenue Cloud.


# Post Deployment
## 1. Setup context definition
1.1 Check extended context definition for Sales Transaction

1.2 Go to Mapping “QuoteEntitiesMapping“ to check if SalesTransactionItemTax is mapped with object QuoteItemTaxItem, if not, map to object first per below

![Context Definition Mapping](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/b250af2be20b9d39f51952c302bd601583d9b9a3/screenshots/contextdefinitionmapping.png)

1.3 Map the attribute to fields per below

| Attribute Name under node “SalesTransactionItemTax” | Fields Name on Object “QuoteItemTaxItem”|
| --- | --- |
| SalesTransactionItemTaxParent | QuoteteLineItemId |
| SalesTransactionItemTaxName | Name |
| SalesTranxItemTaxType | Type |
| TaxEffectiveDate | TaxEffectiveDate |
| SalesTranxItemTaxAmount | Amount |
| SalesTranxItemTaxRate | Rate |
| SalesTranxItemTaxDescription | Description |
 
## 2. Set up tax engine
2.1 Create a mock named credential per below
![Name Credential1](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/b250af2be20b9d39f51952c302bd601583d9b9a3/screenshots/namecredential1.png)

![Name Credential2](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/b250af2be20b9d39f51952c302bd601583d9b9a3/screenshots/namecredential2.png)

2.2 Create a legal entity record

Here is the sample
![Legal Entity](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/b250af2be20b9d39f51952c302bd601583d9b9a3/screenshots/legalentity.png)

2.3 Create a tax engine provider record per below details
![Tax Engine Provider](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/b250af2be20b9d39f51952c302bd601583d9b9a3/screenshots/taxengineprovider.png)
If you can't find 'MockTaxAdapter' apex class in the apex adapter lookup field, please perform below steps:
1. run query SELECT Id FROM TaxEngineProvider 
2. click the record id which will redirect you to the classic view
3. update apex adapter field per the sequence marked on the below screenshot
![Tax Enginer Provider Apex Adapter](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/53f053cff99ff25aafbfdea21c400ab2dfe430b1/screenshots/taxengineproviderapexadapter1.png)

2.4 Create a tax engine record per below details
![Tax Engine](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/main/screenshots/taxengine.png)

2.5 Create a tax policy per below details
![Tax Policy Creation](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/b250af2be20b9d39f51952c302bd601583d9b9a3/screenshots/taxpolicy.png)

2.6 Create a tax treatment per below details
![Tax Treatment](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/b250af2be20b9d39f51952c302bd601583d9b9a3/screenshots/taxtreatment.png)

2.7 Update Tax Policy
Update default tax treatment and update status to active
![Activate Tax Policy](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/a155f22a498657cc9c1780db4fd9f78aa902ddaf/screenshots/activatetaxpolicy.png)

## 3. Allow Modify Custom Metadata field value
![Custom Metadata Tax Address](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/606f12fe9dec56dc7e2fd62b314b9a3e8ff5cf3b/screenshots/custommetadatataxaddress.png)
If any user without system admin profile needs to change value of Tax Address field, need to create a custom permission set to enable system permission 'Customize Application'. 

**Note**: This system permission will allow to modify all the fields in custom metadata created via managed package with 'Any user with the Customize Application permission’ enabled

# Solution
## New Object and Fields
| Object Name | Field Name | Field API Name | Data Type | Help Text | Comments |
| --- | --- | --- | --- | --- | --- |
|Tax Rate | Name | Name | Text (80) | Unique name for the Tax Rate entry. |  
|Tax Rate | Tax Rate | cwxt__Tax_Rate__c | Percent(5,2) | The percentage rate for tax application. |  
|Tax Rate | Tax Code | cwxt__Tax_Code__c | Text | Code used for identifying the type of tax. |  
|Tax Rate | Country | cwxt__Country__c | Picklist | The country where the tax rate applies. | a Picklist Value Sets for country |
|Tax Rate | Country Code | cwxt__Country_Code__c| Picklist | The country code where the tax rate applies. | a new Picklist Value Sets for country Code |
|Tax Rate | State | cwxt__State__c | Picklist | The state where the tax rate applies (if applicable). | a Picklist Value Sets for all the states with dependency on country | 
|Tax Rate | State Code | cwxt__State_Code__c| Picklist | The state code where the tax rate applies (if applicable). | a Picklist Value Sets for state code | 
|Tax Rate | Expiration Date | cwxt__Expiration_Date__c | Date | The date when the tax rate expires. |  
|Tax Rate | Start Date | cwxt__Start_Date__c | Date | The date when the tax rate becomes effective. |  

## Page Layout
Page layout name: Tax Rate Page Layout

## Tab
Tab name: Tax Rate

## Permission Set
| Name | Type | Note |
| --- | --- | --- |
| Tax Calculation Admin User | Permission Set | Grants full access to tax calculation functionality. Object:  Tax Rate, Field Level Security (FLS): Read/Edit for new fields on Tax Rate, Apex Classes: access to relevant apex classes |
| Tax Calculation Standard User | Permission Set | Grants limited access to tax calculation. Object: Tax Rate, Field Level Security (FLS): Read Only for new fields on Tax Rate, Apex Classes: access to relevant apex classes |

## Configuration
Have a custom metadata with name ‘'Configure Address for Tax Calculation’' to allow configure calculate tax based on different address
| Field Name | Data Type | Note |
| --- | --- | --- |
| Tax Address | Picklist (Default to Billing Address)Shipping Address Billing Address | If billing address is selected, then tax calculation for quote will be based on billing address on quote tax calculation for order will be based on billing address on order tax calculation for invoice will be based on billing address on invoice line similar logic for shipping address

## Automation on Quote & Order
###  * Find the corresponding Tax Rate
![Process](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/b12e54ec93383f3aca96a9c1f8ed29050124554e/screenshots/process.jpeg)

1. Retrieve the tax rate where:

* The start date is today or earlier, or the start date is blank (no value),
* The expiration date is today or later, or the expiration date is blank,
* Country or country code matches the country from Quote, Order or Invoice.

2. Find the matched tax rate per below sequence
                  
| Logic Sequence | Using Exact Match for below fields | Logic |
| -- | -- | -- |
| 1 | Tax Code, Country/CountryCode, State/StateCode | IF Tax Code is not blank, THEN Find exact match for the combination, ELSE IF there is more than 1 result, THEN use latest modified one ELSE IF no result is found, THEN move to next logic (2) |
| 2 | Country/CountryCode and Tax Code | IF Tax Code is not blank, THEN Find exact match for the combination, ELSE IF more than 1 result, THEN use latest modified one ELSE IF no result is found, THEN move to next logic (3) |
| 3 | Country/CountryCode and State/StateCode | IF Tax Code is blank, THEN Find exact match for the combination, ELSE IF more than 1 result, THEN use latest modified one ELSE IF no result is found, THEN move to next logic (4) |
| 4 | Country/CountryCode | IF Tax Code is blank, THEN Find exact match for the combination, ELSE IF more than 1 result, THEN use latest modified one ELSE IF no result is found, THEN move to next logic (5) |
| 5 | 0% |  default to 0% |

TaxCode,State,Expiration Date and Start Date can be blank on Tax Rate, here is the matrix for an additional logic to find the tax rate
| Tax Treatment Scenario| Tax Rate with Tax Code | Tax Rate without Tax Code |
| --- | --- | --- |
| Tax Treatment with Tax Code | only logic 1, logic 2 and logic 5 applicable | No Match Result |
| Tax Treatment without Tax Code | No Match Result | only logic 3, logic 4 and logic 5 applicable |

| Quote/Order Scenario| Tax Rate with State | Tax Rate without State|
| --- | --- | --- |
| Quote Line Item/Order Product with State | State - Exact Match only logic 1, logic 3 and logic 5 applicable | Ignore State only logic 2, logic 4 and logic 5 applicable |
| Quote Line Item/Order Product without State | State - Exact Match only logic 5 applicable | Ignore State only logic 2, logic 4 and logic 5 applicable |

Note: Address is based on the metadata configuration

### Automation on Tax Rate
* Auto populate country code and state code based on the selected country and state

During tax rate creation or update, when country and state are updated, then update country code and state code. This is to support for the environment where address lookup feature on quote or or order is enabled or disabled. 

* Validation
  *Country is required
  *Expiration Date cannot be earlier than Start Date

# User Guide
## Configure Address for Tax Calculation
1. Go to Set up
![Set Up](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/ee7e554977ba732a24d5b0425655400ad929dab5/screenshots/userguide-configurecustommetadata1.png)
2. Search Custom Metadata Type
![Search Custom Metadata Type](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/ee7e554977ba732a24d5b0425655400ad929dab5/screenshots/userguide-configurecustommetadata2.png)
3. Click Custom Metadata Type
![Click Custom Metadata Type](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/ee7e554977ba732a24d5b0425655400ad929dab5/screenshots/userguide-configurecustommetadata3.png)
4. Click 'Configure Address for Tax Calculation'
![Click Configure Address for Tax Calculation](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/ee7e554977ba732a24d5b0425655400ad929dab5/screenshots/userguide-configurecustommetadata4.png)
Click Manage Configure Address for Tax Calculation button
5. Click 'Manage Configure Address for Tax Calculation'
![Click Manage Configure Address for Tax Calculation button](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/ee7e554977ba732a24d5b0425655400ad929dab5/screenshots/userguide-configurecustommetadata5.png)
6. Click Edit
![Click Edit](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/ee7e554977ba732a24d5b0425655400ad929dab5/screenshots/userguide-configurecustommetadata6.png)
7. Modify the value in field 'Tax Address'
![Modify the value in field Tax Address](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/ee7e554977ba732a24d5b0425655400ad929dab5/screenshots/userguide-configurecustommetadata7.png)

## Configure Tax Rate
Sample record 
![Sample Tax Rate](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/d8c1e183dda05da173c096f640b259c92e81a49d/screenshots/sampletaxrate.png)