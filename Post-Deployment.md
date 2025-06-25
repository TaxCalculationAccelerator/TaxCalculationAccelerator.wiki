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

Note: if Tax Code is blank on Tax Treatment, Tax Code needs to be blank on Tax Rate record as well, otherwise it will not be able to find any matched tax rate record.

2.7 Update Tax Policy
Update default tax treatment and update status to active
![Activate Tax Policy](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/a155f22a498657cc9c1780db4fd9f78aa902ddaf/screenshots/activatetaxpolicy.png)

## 3. Allow Modify Custom Metadata field value
![Custom Metadata Tax Address](https://github.com/TaxCalculationAccelerator/TaxCalculationAccelerator/blob/606f12fe9dec56dc7e2fd62b314b9a3e8ff5cf3b/screenshots/custommetadatataxaddress.png)
If any user without system admin profile needs to change value of Tax Address field, need to create a custom permission set to enable system permission 'Customize Application'. 

**Note**: This system permission will allow to modify all the fields in custom metadata created via managed package with 'Any user with the Customize Application permission’ enabled