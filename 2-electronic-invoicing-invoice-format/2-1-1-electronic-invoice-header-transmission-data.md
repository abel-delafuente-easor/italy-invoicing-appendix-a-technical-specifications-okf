---
type: Technical Specification Section
title: '2.1.1 ELECTRONIC INVOICE HEADER: Transmission Data'
description: Section 2.1.1 from source pages 31–32.
resource: references/source.pdf#page=31
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 31-32
---

# 2.1.1 ELECTRONIC INVOICE HEADER: Transmission Data

Parent: [2.1 PART ONE](2-1-part-one.md)

## Source content

These data are essential for the correct delivery of the electronic document; they must therefore be entered on the basis of the criteria described below.
<DatiTrasmissione>
IdTrasmittente (tax identification code of the transmitting subject)
IdPaese: country code of the country which assigned a tax identity to the transmitting entity.
IdCodice: transmitter's taxpayer identification number or code (for subjects resident in Italy, this corresponds to the Codice Fiscale; for non-residents reference is made to the tax ID assigned by the appropriate authorities in the country of residence).“ If the IdPaese is IT, the system checks that it is present in the Tax Register: if it does not exist as a taxpayer identification code (codice fiscale), the file is rejected with error code 00300.

ProgressivoInvio: unique sequence number that the transmitting entity attributes to each file sent to the Exchange System for the sole purpose of its unequivocal identification.
FormatoTrasmissione: identifier code for the type of transmission being performed and the relative format. The value entered is always “FPR12”.
CodiceDestinatario: identifies the telematic channel on which to deliver the invoice; it must contain an alphanumeric value of 7 characters corresponding to:
- one of the codes that the Exchange System attributes to subjects, with a registered receiving channel, who have requested it using the ‘Richiesta codici destinatario B2B’ [Request B2B addressee codes] function on the website www.fatturapa.gov.it;
- ‘0000000’, for invoices addressed to a subject receiving files via certified email (PEC), where this is specified in the PECDestinatario field;
- ‘0000000’, for invoices addressed to a subject for which the telematic channel on which to deliver the file is unknown (certified email or other channel).
- ‘XXXXXXX’, for invoices issued to subjects not established in Italy, and sent to the Exchange System in order to transmit the data referred to in chapter 3; in this case the system checks that IdPaese field of the buyer is filling with a value different from “IT”: otherwise the file is rejected with error code 00313.
ContattiTrasmittente
Telefono: fixed / mobile telephone contact number.
Email: email address.
PECDestinatario: Certified Email Address to which, if specified, the invoice is delivered in cases in which the CodiceDestinatario value is ‘0000000’ and no telematic channel associated with the buyer/orderer’s VAT number is registered. PEC addresses corresponding with PEC of Exchange System (sdixx@pec.fatturapa.it) aren’t allowed; otherwise the file is rejected with error code 00330.

## Citation

- [source.pdf, pages 31–32](../references/source.pdf#page=31)
