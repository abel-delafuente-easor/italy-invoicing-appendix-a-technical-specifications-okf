---
type: Technical Specification Section
title: '2.1.8 ELECTRONIC INVOICE BODY: Goods/services data'
description: Section 2.1.8 from source pages 46–52.
resource: references/source.pdf#page=46
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 46-52
---

# 2.1.8 ELECTRONIC INVOICE BODY: Goods/services data

Parent: [2.1 PART ONE](2-1-part-one.md)

## Source content

<DatiBeniServizi>
DettaglioLinee

NumeroLinea: number that identifies the detail line of the goods/service shown in the document.
TipoCessionePrestazione: code that identifies the type of sale/provision if this is a discount, bonus, rebate, ancillary expense; it can only be completed in these cases.
CodiceArticolo
CodiceTipo: indicates the article code type (i.e.:TARIC, CPV, EAN, SSC, ...). If the invoice relates to the sale of diesel oil or petrol, the element must entered with the wording “CARB” [FUEL].
CodiceValore: value of the article code corresponding to the type. If the CodiceTipo [Type Code] element is entered as “CARB”, the CodiceValore element must contain one of the following codes:
- “27101245” (for the sale of unleaded petrol with octane rating => 95 and < 98);
- “27101249” (for the sale of unleaded petrol with octane rating => 98);
- “27101942” (for “Gas oils, intended for other uses, with a sulfur content by weight less than or equal to 0.001% - With a carbon content of biological origin equal to at least 80% by weight”);
- “27101944” (for “Gas oils, intended for other uses, with a sulfur content by weight less than or equal to 0.001% - Other”, to indicate diesel fuel with carbon of non-biological origin);
- “27102011” (for the sale of denatured diesel oil with a sulphur content, by weight, in the diesel oil =< 0.001%)
reported in the relevant table TA13, for energy products - published on the Customs Agency website [Agenzia delle Dogane]
Descrizione: nature and quality of the goods/service involved in the sale/provision; it can also refer to a previous document issued by way of deposit/advance.
Quantita: number of units sold/provided; can not be entered in cases in which the service is not quantifiable.
UnitaMisura: unit of measurement in which the Quantità field is expressed.
DataInizioPeriodo: starting date of the reference period to which any service provided refers.

DataFinePeriodo: end date of the reference period to which any service provided refers.
PrezzoUnitario: unit price of the goods/service; in the case of goods sold with a discount, bonus or rebate, the amount indicated represents the "normal value".
ScontoMaggiorazione
Tipo: indicate whether this is a discount or supplement.
Percentuale: percentage discount or supplement.
Importo: amount of the discount or supplement.
PrezzoTotale: total amount of the goods/service. The entered value must correspond to the product of the previous element PrezzoUnitario, increased or decreased on the basis of the presence of the ScontoMaggiorazione element, for the Quantita element. If the aforementioned correspondence is not confirmed and the difference is more than ±1 euro cent (permitted tolerance), the file is rejected with error code 00423
AliquotaIVA: VAT applied to the sale/provision. This must be expressed as a percentage (e.g. 10% is expressed as 10.00 and not as 0.10), otherwise, the file is rejected with error code 00424. If this is not applicable, the field must be entered as zero: if entered as zero, the system verifies that the Natura element is present; otherwise, the file is rejected with error code 00400.
Ritenuta: indicates whether the invoice line refers to a sale/provision subject to tax withholding. If subject to withholding (element entered as SI (YES)), the system checks for the presence of the DatiRitenuta  block referred to in paragraph 2.1.7: if this block is absent, the file is rejected with error code 00411.
Natura: code which expresses the nature of transactions which are not taxable or cases of a reverse charge. This must be present only if the AliquotaIVA element is entered as zero. If it is present, with a value other than zero entered for the AliquotaIVA element, the file is rejected with error code 00401. If, on the other hand, the TipoDocumento element assumes the value TD16, it is possible to indicate both the nature of the operations and a non-zero value for the Tax Rate element
RiferimentoAmministrazione: any references of use to the addressee for automation of the administrative management of the invoicing transaction (expense item, income statement, etc.).
AltriDatiGestionali: this optional information block allows you to represent data useful for the automatic management of the electronic invoice and data contained therein. The following elements can be used for exchange of informations agreed between the parties. You can enter more blocks AltriDatiGestionali for each invoice line (there isn’t an established limit on the number of blocks that can be enter, but the entire invoice must not "weigh"

more than 5MB). For specific operations, the following elements can be used to comply with regulations, as indicated below.
TipoDato: code identifying the type of information.
In order to enter the car license plate on the invoice (example  D.P.R. 09/06/2000 n. 277), this element must be fill with the string "TARGA".
In order to enter the reference to receipt3 (D.M. 30/03/1992) or to a commercial document 4 (defined on Provision of Revenue Agency Director 28/10/2016), this element must be fill with the string "N.DOC.COMM".
In order to enter the reference to operations referred to in article 21, comma 6 bis letter a) DPR 633/72, this element must be fill with the string "INVCONT".
In order to enter the reference to non-taxable transactions pursuant to art 8, paragraph 1, lett. c) of Decree no. 633 of the President of the Republic of October 26, 1972, to be transmitted to the ES, with respect to an habitual exporter, the TipoDato element must be fill with the string "INTENT".
In order to show on the invoice the information about the regularization of the tax due with the payment via the F24 payment model during the periodic settlement of the VAT, the TipoDato element must be fill with the string "F24".
In the case of removal of goods from VAT Deposit transactions, string in order to enter the correct tax period of the transaction the TipoDato element shall be filled with the string:
- “NellAnno" if the removal from the VAT deposit takes place in the same tax period in which the entry or purchase of the good was made;
- "AnniPreced" if  the removal from the VAT deposit takes place in a tax period subsequent to that in which the purchase was made without payment of tax.
If you want to represent operations which, although formally included in the application field of stamp duty, must not be subject to the tax due to specific regulatory provisions, this element must be fill:
3 pursuant to DM 30.03.1992 4 Defined in the Provision of the Director of the Revenue Agency of  October 28, .2016

- with the string "NB1" if the stamp duty is not applicable to insurance documents as it is absorbed in the insurance tax;
- with the string "NB2" if the stamp duty is not applicable to documents issued by subjects belonging to the third sector;
- with the string "NB3" if the stamp duty is not applicable to documents issued between the bank and the current account customer, since the stamp duty on these documents is already absorbed into the stamp duty on the account statement.
In the case of sales of goods and services carried out by an agricultural producer under the special regime referred to in Article 34 of the Presidential Decree. of 1972 n. 633, the TipoDato element can be valued, in an optional way useful for the automatic management of VAT settlement:
- with the string “ALI-COMP”, in the case of sales of agricultural and fish products included in the first part of Table A of the Presidential Decree. of 1972 n. 633 (in the presence of this string the RiferimentoNumero element must also be completed with the percentage of compensation applicable to the agricultural or fish products sold);
- with the string “NO-COMP”, in the case of sales of agricultural and fish products not included in the first part of Table A of the Presidential Decree. of 1972 n. 633;
- with the string “OCC34BIS”, in the case of occasional operations falling within the regime referred to in article 34- bis of the Presidential Decree. of 1972 n. 633 carried out by the agricultural producer.
In order to report on the invoice the reference to fees referring to the field of amateur sports work referred to in Article 36, paragraph 6 of Legislative Decree 36 of 2021, which enjoy an exemption from taxable income up to 15,000.00 euros per year, the DataType element can be valued with the string "ESENZSPORT".
RiferimentoTesto: alphanumeric value relating to the type of information.
In order to enter the car license plate on the invoice (D.P.R. 09/06/2000 n. 277), this element must be fill with the number of car license plate.
In order to enter the reference to receipt or to a commercial document, this element must be fill with the relative alphanumeric id.

In order to enter the reference to a declaration of intent, the element <ReferimentoTesto> should be filled with the receipt protocol of the declaration of intent and its sequential number separated by the character "-" or "/" (e.g. 08060120341234567-000001). If the declaration of intent indicated is invalidated, the invoice will be rejected with error code 00477.
RiferimentoNumero: numeric value relating to the type of information. In the case of sales of agricultural and fish products included in the first part of Table A of the Presidential Decree of 1972 n. 633 carried out by an agricultural producer under the special regime referred to in article 34 of the same decree, the RiferimentoNumero element must be valued with the compensation percentage established by decree of the Minister of Finance in agreement with the Minister for agricultural policies, for the group of reference products of the transferred good (this element must be filled in when the TipoData field is filled in with "ALI-COMP").
RiferimentoData: date relating to the type of information.
In order to enter the reference to receipt or to a commercial document, this element must be fill with the relative emission date, with format ISO 8601:2004, precision YYYY-MM-DD. In order to include the reference to a declaration of intent on the invoice, the RiferimentoData element must report the date of the electronic receipt issued by the Revenue Agency and containing the protocol of the declaration of intent. If the declaration of intent indicated is invalidated, the invoice will be rejected with error code 00477.
DatiRiepilogo (mandatory data; this block must be entered for each VAT rate and tax payment method (“splitting of payments” or ordinary), and/or for each nature; otherwise, the file is rejected with error code 00443 or 00444).
AliquotaIVA: VAT rate. This must be expressed as a percentage (e.g. 10% is expressed as 10.00 and not as 0.10), otherwise, the file is rejected with error code 00424.
Natura: code which expresses the nature of transactions which are not taxable. If the AliquotaIVA element is zero, the Natura  element is obligatory; conversely, it must not be present if the AliquotaIVA  element is not zero except when the TipoDocumento element is TD16;   otherwise, the file is rejected with error codes 00429 and 00430, respectively. Neither must it have the type N6 value (reverse charge) if the next element EsigibilitaIVA is entered as S (splitting of payments); otherwise, the file is rejected with error code 00420.
SpeseAccessorie: payments relating to ancillary sales, (e.g. packaging etc.) if present.
Arrotondamento: rounding on the taxable base or amount, if present.
ImponibileImporto: value that represents the taxable base, for transactions subject to VAT, or the amount for transactions not 'taxable'. The entered

value must, for each different VAT rate, correspond to the sum of the following elements:
✓ PrezzoTotale entered in DettaglioLinee
✓ ImportoContributoCassa entered in DatiCassaPrevidenziale (if
present)
✓ Arrotondamento entered in DatiRiepilogo
If the aforementioned correspondence is not present and the difference is more than ±1 euro (permitted tolerance), the file is rejected with error code 00422.
Imposta: tax corresponding to application of the VAT rate to the relevant taxable base. The entered value must correspond to the product of the previous elements AliquotaIVA and ImponibileImporto, divided by 100, rounded to two decimal places (down if the third decimal place is less than 5, up if the third decimal place is equal to or greater than 5). If the aforementioned correspondence is not confirmed and the difference is more than ±1 euro cent (permitted tolerance), the file is rejected with error code 00421.
EsigibilitaIVA: code that expresses the VAT chargeability system (deferred or immediate) or the tax payment method (splitting of payments). It must not have the value S (splitting of payments) if the previous element Natura is entered as a type N6 code; otherwise, the file is rejected with error code 00420.
RiferimentoNormativo: reference legislation (obligatory in cases of transactions as described in the Naturaelement).

## Citation

- [source.pdf, pages 46–52](../references/source.pdf#page=46)
