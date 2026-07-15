---
type: Technical Specification Section
title: '2.2.6 Electronic invoice header: Buyer/orderer'
description: Section 2.2.6 from source pages 66–69.
resource: references/source.pdf#page=66
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 66-69
---

# 2.2.6 Electronic invoice header: Buyer/orderer

Parent: [2.2 PART TWO](2-2-part-two.md)

## Source content

Figure 12: Element CessionarioCommittente
The complex element CessionarioCommittente consists of macroblocks DatiAnagrafici, Sede, StabileOrganizzazione e RappresentanteFiscale described below.

### Source page 66 image

![Rendered source page 66](/assets/page-066.png)

2.2.6.1 DatiAnagrafici
Figure 13: Element DatiAnagrafici of CessionarioCommittente
The DatiAnagrafici macroblock consists of
IdFiscaleIVA: it uses IdFiscaleType structure, described at paragraph 2.2.4.1 to which reference should be made.
CodiceFiscale: alphanumeric format; min length 11 and max length 16 characters.
Anagrafica: it uses AnagraficaType structure, described at paragraph 2.2.4.1 to which reference shoulb be made.
2.2.6.2 Sede

### Source page 67 image

![Rendered source page 67](/assets/page-067.png)

Figure 14: Element Sede of CessionarioCommittente
The element Sede consists of the same fields of the element Sede of CedentePrestatore contained in the IndirizzoType type and described at paragraph 2.2.4.2.
2.2.6.3 Stabile Organizzazione
Figure 15: Element StabileOrganizzazione of CessionarioCommittente
The element StabileOrganizzazione consists of the same fields of the element StabileOrganizzazione of CedentePrestatore contained in the IndirizzoType type and described at paragraph 2.2.4.2.

### Source page 68 image

![Rendered source page 68](/assets/page-068.png)

2.2.6.4 Rappresentante Fiscale
Figure 16: Element RappresentanteFiscale of CessionarioCommittente
The element RappresentanteFiscale consists of the following fields:
IdFiscaleIVA: it uses IdFiscaleType structure, described at paragraph 2.2.4.1 to which reference should be made.
Denominazione:  alphanumeric format; max length 80 characters. To be filled in instead of fields Nome and Cognome below.
Nome: alphanumeric format; max length 60 characters. To be filled with the field Cognome and in instead of field Denominazione.
Cognome: alphanumeric format; max length 60 characters. To be filled with the field Nome and in instead of field Denominazione.

### Source page 69 image

![Rendered source page 69](/assets/page-069.png)

## Citation

- [source.pdf, pages 66–69](../references/source.pdf#page=66)
