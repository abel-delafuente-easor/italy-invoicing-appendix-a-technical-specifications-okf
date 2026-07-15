---
type: Technical Specification Section
title: 2.2.2 Root element “fattura elettronica”
description: Section 2.2.2 from source pages 54–56.
resource: references/source.pdf#page=54
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 54-56
---

# 2.2.2 Root element “fattura elettronica”

Parent: [2.2 PART TWO](2-2-part-two.md)

## Source content

XML file is entirely delimited by root element FatturaElettronica and it’s composed by sequence of 3 complex types:
FatturaElettronicaHeader

FatturaElettronicaBody
Ds:Signature
The first, FatturaElettronicaHeader, is mandatory and only can be entered once in the electronic invoice. It contains the following data macroblocks:
DatiTrasmissione
CedentePrestatore
RappresentanteFiscale
CessionarioCommittente
TerzoIntermediarioOSoggettoEmittente
SoggettoEmittente
The second, FatturaElettronicaBody, is mandatory and can be entered more than once in the electronic invoice, if you want transmit an invoices batch. It contains the following data macroblocks:
DatiGenerali
DatiBeniServizi
DatiVeicoli
DatiPagamento
Allegati
The third, ds:Signature, is not mandatory and referring the following namespace:
http://www.w3.org/2000/09/xmldsig# .
It’s used for signing with XAdES technology.
A general view of what described above can be obtained from the following figure:

Figure 1: Root element Fattura Elettronica: Header, Body and ds:Signature
In the following paragraphs will be analyzed and described all the elements of the first and the second "macroblock".
Attention is drawn to a graphic peculiarity of the figures presented below: the continuous line frames represent MANDATORY elements, those with dashed lines represent OPTIONAL elements.

### Source page 56 image

![Rendered source page 56](/assets/page-056.png)

## Citation

- [source.pdf, pages 54–56](../references/source.pdf#page=54)
