---
type: Technical Specification Section
title: 2.1.4 ELECTRONIC INVOICE HEADER – Buyer/orderer details
description: Section 2.1.4 from source pages 36–39.
resource: references/source.pdf#page=36
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 36-39
---

# 2.1.4 ELECTRONIC INVOICE HEADER – Buyer/orderer details

Parent: [2.1 PART ONE](2-1-part-one.md)

## Source content

<CessionarioCommittente>
DatiAnagrafici
IdFiscaleIVA (the entry of this element is a non-exclusive alternative to the entry of the CodiceFiscale element; in other words, it does not have to be entered if the CodiceFiscale element is entered; it is instead mandatory in cases where the TipoDocumento element takes the value TD16, TD17,TD18, TD19, TD20, TD22, TD23, TD28 and TD29 otherwise the file is discarded with error code 00475;  if no value is entered for either, the file is

rejected with error code 00417; the elements of this block make it possible to enter the Italian VAT number for residents in Italy and for identified foreign residents operating in Italy:
✓ through a Stable Organisation
✓ through a tax representative
✓ directly.
In all other cases, they allow the tax ID assigned by the authority of their country to be entered for non-resident subjects)
IdPaese: country code of the country which assigned a tax identity to the buyer/orderer. If it has a value other than IT, the system verifies that the IdPaese of the seller/provider is also not different from IT; otherwise the file is rejected with code 00476.
IdCodice: tax ID number or code of the buyer/orderer. If the IdPaese is IT, the system checks that it is present in the Tax Register: if it does not exist as a taxpayer identification code (codice fiscale), the file is rejected with error code 00305.
CodiceFiscale: the entry of this element is a non-exclusive alternative to the entry of the IdFiscaleIVA element (it does not need to be entered if the IdFiscaleIVAelement is entered; if no value is entered for either, the file is rejected with error code 00417); it makes it possible to enter the taxpayer identification code (codice fiscale) of the buyer/orderer. The system verifies that it is present in the Tax Register: if it does not exist as a taxpayer identification code (codice fiscale), the file is rejected with error code 00306.
In the case of IdFiscaleIVA of a VAT group, the system checks that the CodiceFiscale is also present and that it belongs to one of the participants in the group; if the CodiceFiscale is not present, the file is rejected with error code 00326; if it is present but not of a participant in the VAT group, the file is rejected with error code 00325.
In the case of  a VAT group Tax Code, in the absence of  a VAT Tax ID, the system verifies that the Tax Code belongs to one of the participants in the group; if the Tax Code is present but belongs to the VAT group and not to one of the participants, the file is discarded with error code 00327.
In the case of IdFiscaleIVA not of a VAT group and of presence also of CodiceFiscale, the system checks that they refer to the same subject; otherwise the file is rejected with error code 00324.
Anagrafica
Denominazione: firm, trading name or company name of the buyer/orderer to be entered if a non-natural person.

Nome: name of the buyer/orderer to be entered in the case of a natural person.
Cognome: surname of the buyer/orderer to be entered in the case of a natural person.
Titolo: title of the buyer/orderer.
CodEORI: number of the EORI (Economic Operator Registration and Identification) Code on the basis of Regulation (EC) no. 312 of 16 April 2009. In force since 1 July 2009 this code identifies economic operators in relations with customs authorities over the entire territory of the European Union.
Sede (in the case of the supply of services such as electricity, gas, etc. the data may refer to the location of the facility, pursuant to Ministerial Decree 370/2000)
Indirizzo: address of the buyer/orderer; the name of the street, square, etc. must be entered, including the street number, optionally.
NumeroCivico: street number of the address specified in the preceding element; this can be omitted if already stated in the previous element.
CAP: Postcode relating to the address.
Comune: municipality or city to which the address refers.
Provincia: abbreviation code of the province to which the municipality or city belongs.
Nazione: country code according to the alpha-2 code of the ISO 3166-1 standard.
StabileOrganizzazione (the elements indicated below must be entered only when the buyer/orderer is non-resident and, for the operation to which the document refers, has an organisation resident in Italy.They refer to a stable organisation in Italy)
Indirizzo: address of the stable organisation of the buyer/orderer of the goods/service; the name of the street, square, etc. must be entered, including the street number, optionally.
NumeroCivico: street number of the address specified in the preceding element; this can be omitted if already stated in the previous element.
CAP:Postcode relating to the address.
Comune: municipality or city to which the address refers.
Provincia: abbreviation code of the province to which the municipality or city belongs.
Nazione: country code.

RappresentanteFiscale
IdFiscaleIVA (the following elements enable the VAT number of the tax representative of the buyer/orderer to be entered)
IdPaese: country code of the country which assigned a tax identity to the tax representative.
IdCodice: tax ID number or code of the tax representative.
Denominazione: firm, trading name or company name of the tax representative of the buyer/orderer to be entered if not a natural person.
Nome: name of the buyer/orderer’s tax representative to be entered in the case of a natural person.
Cognome: surname of the buyer/orderer’s tax representative to be entered in the case of a natural person.

## Citation

- [source.pdf, pages 36–39](../references/source.pdf#page=36)
