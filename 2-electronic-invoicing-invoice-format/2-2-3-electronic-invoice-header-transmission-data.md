---
type: Technical Specification Section
title: '2.2.3 Electronic invoice Header: Transmission data'
description: Section 2.2.3 from source pages 57–58.
resource: references/source.pdf#page=57
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 57-58
---

# 2.2.3 Electronic invoice Header: Transmission data

Parent: [2.2 PART TWO](2-2-part-two.md)

## Source content

Figure 2: Element DatiTrasmissione
The complex element DatiTrasmissione contains the following fields:
IdTrasmittente that consists of
IdPaese: country code according to the alpha-2 code of the ISO 3166-1 standard.
IdCodice: alphanumeric format; max length 28 characters.
ProgressivoInvio: alphanumeric format; max length 10 characters.
FormatoTrasmissione: alphanumeric format; length of 5 characters; only the following values are allowed:
FPR12 invoice to private parties
CodiceDestinatario: alphanumeric format; length of 7 characters.

### Source page 57 image

![Rendered source page 57](/assets/page-057.png)

ContattiTrasmittente that consists of
Telefono: alphanumeric format; min length 5 and max length 12 characters.
Email: alphanumeric format; min length 7 and max length 256 characters.
PECDestinatario: alphanumeric format; min length 7 and max length 256 characters.

## Citation

- [source.pdf, pages 57–58](../references/source.pdf#page=57)
