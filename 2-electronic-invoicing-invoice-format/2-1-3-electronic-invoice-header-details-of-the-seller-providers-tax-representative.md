---
type: Technical Specification Section
title: 2.1.3 ELECTRONIC INVOICE HEADER – Details of the seller/provider’s tax representative
description: Section 2.1.3 from source pages 35–36.
resource: references/source.pdf#page=35
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 35-36
---

# 2.1.3 ELECTRONIC INVOICE HEADER – Details of the seller/provider’s tax representative

Parent: [2.1 PART ONE](2-1-part-one.md)

## Source content

To be entered if the seller/provider makes use of a tax representative in Italy, under the terms of Italian Presidential Decree No. 633 of 1972 and subsequent amendments and supplements.
<RappresentanteFiscale>

DatiAnagrafici
IdFiscaleIVA (the following elements enable the VAT number of the tax representative of the seller/provider to be entered)
IdPaese: country code of the country which assigned a tax identity to the representative.
IdCodice: tax ID number or code of the tax representative. If the IdPaese is IT, the system checks that it is present in the Tax Register: if it does not exist as a VAT number (partita IVA), the file is rejected with error code 00303.
CodiceFiscale: taxpayer identification code (codice fiscale) of the seller/provider’s tax representative. The system verifies that it is present in the Tax Register: if it does not exist as a taxpayer identification code (codice fiscale), the file is rejected with error code 00304.
Anagrafica
Denominazione: firm, trading name or company name of the tax representative of the seller/provider to be entered if a non-natural person.
Nome: name of the seller/provider’s tax representative to be entered in the case of a natural person.
Cognome: surname of the seller/provider’s tax representative to be entered in the case of a natural person.
Titolo: honorary title of the seller/provider's tax representative.
CodEORI: : number of the EORI (Economic Operator Registration and Identification) Code on the basis of Regulation (EC) no. 312 of 16 April 2009. In force since 1 July 2009 this code identifies economic operators in relations with customs authorities over the entire territory of the European Union.

## Citation

- [source.pdf, pages 35–36](../references/source.pdf#page=35)
