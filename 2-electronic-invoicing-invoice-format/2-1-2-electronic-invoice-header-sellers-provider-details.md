---
type: Technical Specification Section
title: 2.1.2 ELECTRONIC INVOICE HEADER – Seller’s/provider details
description: Section 2.1.2 from source pages 32–35.
resource: references/source.pdf#page=32
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 32-35
---

# 2.1.2 ELECTRONIC INVOICE HEADER – Seller’s/provider details

Parent: [2.1 PART ONE](2-1-part-one.md)

## Source content

<CedentePrestatore>
DatiAnagrafici
IdFiscaleIVA (the elements in this block allow the Italian VAT number to be entered for residents in Italy and foreign residents operating in Italy and identified:

✓ through a Stable Organisation
✓ through a tax representative
✓ directly.
In all other cases, they allow the tax ID assigned by the authority of their country to be entered for non-resident subjects)
IdPaese: country code of the country which assigned a tax identity to the seller/provider. If the value of information element <IdPaese> is "IT", the value of <TipoDocumento> cannot be  TD17 or TD18 or TD19 or TD28; otherwise the file is rejected with error code 00473. If the information element <IdPaese> has a value different from "IT" and the Document Type is TD29, the file is rejected with error code 00473. If element <IdPaese> has a value different from “IT”, the system verifies that element <IdPaese> of the buyer/orderer is not different from “IT”; otherwise the file is rejected with code 00476.
IdCodice: tax ID number or code of the seller/provider. If the IdPaese is IT, the system checks that it is present in the Tax Register: if it does not exist as a VAT number (partita IVA), the file is rejected with error code 00301. If the VAT number ceased on a date earlier than or equal to the invoice date and if TipoDocumento field is different from TD16, TD20 and TD29 the file is rejected with the same error code. If TipoDocumento field is equal to TD16,  TD20 or TD29 and the VAT number has been removed for more than 5 years from the invoice date, the file is rejected with error code 00323.
CodiceFiscale: taxpayer identification code of the seller/provider. The system verifies that it is present in the Tax Register: if it does not exist as a taxpayer identification code (codice fiscale), the file is rejected with error code 00302.
In the case of IdFiscaleIVA of a VAT group, the system checks that the CodiceFiscale is also present and that it belongs to one of the participants in the group; if the CodiceFiscale is not present, the file is rejected with error code 00322; if it is present but not of a participant in the VAT group, the file is rejected with error code 00321.
In the case of IdFiscaleIVA not of a VAT group and of presence also of CodiceFiscale, the system checks that they refer to the same subject; otherwise the file is rejected with error code 00320.
Anagrafica
Denominazione: firm, trading name or company name of the seller/provider of the goods/services to be entered if a non-natural person.
Nome: name of the seller/provider of the goods/service to be entered in the case of a natural person.

Cognome: surname of the seller/provider of the goods/service to be entered in the case of a natural person.
Titolo: title of the seller/provider.
CodEORI: number of the EORI (Economic Operator Registration and Identification) Code on the basis of Regulation (EC) no. 312 of 16 April 2009. In force since 1 July 2009 this code identifies economic operators in relations with customs authorities over the entire territory of the European Union.
AlboProfessionale: name of the professional roll to which the seller/provider belongs.
ProvinciaAlbo: province of the professional roll.
NumeroIscrizioneAlbo: professional roll registration number.
DataIscrizioneAlbo: professional roll registration date.
RegimeFiscale: tax status of the seller/provider of the goods/service; one of the codes listed in Part II of this document must be entered.
Sede (the elements specified below refer to the registered office for companies and the tax domicile for individual firms and self-employed workers).
Indirizzo: address of the seller/provider of the goods/service; the name of the street, square, etc. must be entered, including the street number, optionally.
NumeroCivico: street number of the address specified in the preceding element; this can be omitted if already stated in the previous element.
CAP: Postcode relating to the address.
Comune: municipality or city to which the address refers.
Provincia: abbreviation code of the province to which the municipality belongs (only to be entered if the registered office is in Italy).
Nazione: country code.
StabileOrganizzazione (the elements indicated below must be obligatorily entered only when the seller/provider is non-resident and makes the transaction to which the document refers through a stable organisation)
Indirizzo: address of the stable organisation of the seller/provider of the goods/service; the name of the street, square, etc. must be entered, including the street number, optionally.
NumeroCivico: street number of the address specified in the preceding element; this can be omitted if already stated in the previous element.

CAP:Postcode relating to the address.
Comune: municipality or city to which the address refers.
Provincia: abbreviation code of the province to which the municipality or city belongs.
Nazione: country code.
IscrizioneREA (the elements specified below must obligatorily be entered only in cases of companies subject to mandatory registration in the companies' register under the terms of Article 2250 of the Italian Civil Code)
Ufficio: abbreviation code of the province where the Companies' Registry Office at which the company is registered is located.
NumeroREA: registration number with which the company is registered in the Companies Register.
CapitaleSociale: indicates the share capital as the amount effectively paid up, as found in the company's latest financial statements; this field is entered only in the case of a joint-stock company (SpA, SApA, SRL).
SocioUnico: this element is entered in cases of public limited companies; indicate whether they have a sole member or several members.
StatoLiquidazione: indication of whether the company is in liquidation or not.
Contatti
Telefono: seller/provider's fixed/mobile telephone contact number.
Fax: seller/provider's fax number.
Email: seller/provider's email address.
RiferimentoAmministrazione: any references of use to the addressee for automating the administrative management of the invoicing transaction.

## Citation

- [source.pdf, pages 32–35](../references/source.pdf#page=32)
