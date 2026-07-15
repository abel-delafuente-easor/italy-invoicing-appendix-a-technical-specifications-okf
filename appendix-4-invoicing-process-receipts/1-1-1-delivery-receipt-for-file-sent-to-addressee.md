---
type: Technical Specification Section
title: 1.1.1 Delivery receipt for file sent to addressee
description: Section 1.1.1 from source pages 165–168.
resource: references/source.pdf#page=165
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 165-168
---

# 1.1.1 Delivery receipt for file sent to addressee

Parent: [1.1 NOMENCLATURE OF THE FILES FOR THE TRANSMISSION OF RECEIPTS/NOTIFICATIONS](1-1-nomenclature-of-the-files-for-the-transmission-of-receipts-notifications.md)

## Source content

This is the receipt sent by the ES to the transmitting entity to report that the file has been delivered to the addressee. For all transmission channels, this is represented by a signed xml file (non-qualified electronic signature), containing the following information:

Dim.
XML Element Functional description Format and allowed values
Mandatory values and numerosity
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
The date format is represented according to ISO
DataOraRicezione
receipt of the file by
8601:2004 format, with precision
<1.1> 16
ES
YYYY-MM-DD-HH:MM
The date format is represented according to ISO
DataOraConsegna Date and time of the
8601:2004 format, with precision
<1.1> 16
delivery by ES
YYYY-MM-DD-HH:MM
Block containing
Destinatario
information of addressee (Codice
Complex element <1.1>
and Denominazione)
Optional. This value
RiferimentoArchivio
Complex element <0.1>
exists when the Receipt refers an invoce contained in
a compressed file.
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
Table 1 The receipt is signed using XAdES technology, and will therefore contain the ds:Signature tag as well as the XML elements indicated above.  This refers to the namespace: http://www.w3.org/2000/09/xmldsig# .

### Source page 167 image

![Rendered source page 167](/assets/page-167.png)

Figure 1

## Citation

- [source.pdf, pages 165–168](../references/source.pdf#page=165)
