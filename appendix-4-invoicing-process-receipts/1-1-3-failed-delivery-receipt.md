---
type: Technical Specification Section
title: 1.1.3 Failed delivery receipt
description: Section 1.1.3 from source pages 170–172.
resource: references/source.pdf#page=170
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 170-172
---

# 1.1.3 Failed delivery receipt

Parent: [1.1 NOMENCLATURE OF THE FILES FOR THE TRANSMISSION OF RECEIPTS/NOTIFICATIONS](1-1-nomenclature-of-the-files-for-the-transmission-of-receipts-notifications.md)

## Source content

This is the receipt sent by the ES to the transmitting subject in cases in which delivery to the addressee has failed.

For all transmission channels, this is represented by a signed xml file (non- qualified electronic signature), containing the following information:
Obbligatorietà
Dim.
Elemento XML Descrizione
funzionale Formati e valori ammessi
e occorrenze
min-max
Identification number assigned by
IdentificativoSDI
Alphanumeric format <1.1> 1 … 36
the ES to the
received file
Name given to the file according to the
NomeFile
Alphanumeric format <1.1> 1 … 50
rules of Technical
Specifications
Hash of the transmitted file,
Hash
Alphanumeric format <1.1> unbounded
calculated with SHA-256 algorithm
Date and time of the
The date format is represented according to
DataOraRicezione
receipt of the file by
ISO 8601:2004 format, with precision
<1.1> 16
ES
YYYY-MM-DD-HH:MM
Date by which the
The date format is represented according to
DataMessaADisposizione
ISO 8601:2004 format, with precision
<1.1> 10
file is made available in the
YYYY-MM-DD-HH:MM
reserved area
Optional. This value
RiferimentoArchivio
Complex element <0.1>
exists when the Receipt refers an invoce contained in
a compressed file.
Descrizione
Alphanumeric format <0.1> 1 … 255
Optional. Description of undelivery reasons
MessageId
Message identification
Alphanumeric format <1.1> 1 … 36
number
Optional. This value exists
PecMessageId
Alphanumeric format <0.1> unbounded
only in case of messages sent by PEC. PEC message
identification
number
Optional. This element contains
Note
Alphanumeric format <0.1> unbounded
additional information
Table 3 The receipt is signed using XAdES technology, and will therefore contain the ds:Signature tag as well as the XML elements indicated above.  This refers to the namespace: http://www.w3.org/2000/09/xmldsig# .

Figure 3

### Source page 172 image

![Rendered source page 172](/assets/page-172.png)

## Citation

- [source.pdf, pages 170–172](../references/source.pdf#page=170)
