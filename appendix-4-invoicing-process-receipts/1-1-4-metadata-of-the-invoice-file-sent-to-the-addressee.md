---
type: Technical Specification Section
title: 1.1.4 Metadata of the invoice file sent to the addressee
description: Section 1.1.4 from source pages 172–174.
resource: references/source.pdf#page=172
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 172-174
---

# 1.1.4 Metadata of the invoice file sent to the addressee

Parent: [1.1 NOMENCLATURE OF THE FILES FOR THE TRANSMISSION OF RECEIPTS/NOTIFICATIONS](1-1-nomenclature-of-the-files-for-the-transmission-of-receipts-notifications.md)

## Source content

This is the file sent by the ES to the receiving entity  together with the invoice file. It contains the main reference data for the file, to aid processing, including the SE identifier.

Dim.
XML Element Functional description Format and allowed values
Mandatory values and numerosity
min-max
Identification number assigned by
IdentificativoSDI
Alphanumeric format <1.1> 1 … 36
the ES to the
received file
NomeFile Name of the file to which this file refers Alphanumeric format <1.1> 1 … 50
Hash of the transmitted file,
Hash
Alphanumeric format <1.1> unbounded
calculated with SHA-256 algorithm
CodiceDestinatario Code of the
addressee Alphanumeric format <1,1> 1 … 7
Formato
Invoice format version identification
Alphanumeric format <1,1> 5
code
Sequential number
that identifies the
transmission. Normally its value is
TentativiInvio
Numeric format <1.1> 1
1; in the case of several delivery
attempts it is
increased
MessageId
Message identification
Alphanumeric format <1.1> 1 … 36
number
Optional. This element contains
Note
Alphanumeric format <0.1> unbounded
additional information
Table 4

Figure 4

### Source page 174 image

![Rendered source page 174](/assets/page-174.png)

## Citation

- [source.pdf, pages 172–174](../references/source.pdf#page=172)
