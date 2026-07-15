---
type: Technical Specification Section
title: '2.2.10 Electronic invoice body: Goods/services data'
description: Section 2.2.10 from source pages 83–89.
resource: references/source.pdf#page=83
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 83-89
---

# 2.2.10 Electronic invoice body: Goods/services data

Parent: [2.2 PART TWO](2-2-part-two.md)

## Source content

Figure 26: Element DatiBeniServizi
As you can see from the Figure 26, the complex element DatiBeniServizi consists of DettaglioLinee and DatiRiepilogo elements.
Let’s see them in detail below.
2.2.10.1 Dettaglio Linee
It’s a block containing nature, quality and quantity of the goods/services involved in the transaction. Its fields are repeated for every detail row of the document.

### Source page 83 image

![Rendered source page 83](/assets/page-083.png)

Figure 27: Element DettaglioLinee
Descriptions of the fields of Figure 27.
NumeroLinea: numeric format; max length 4 characters.
TipoCessionePrestazione: alphanumeric format; length of 2 characters; the values allowed are:

### Source page 84 image

![Rendered source page 84](/assets/page-084.png)

SC discount
PR bonus
AB rebate
AC ancillary expense
CodiceArticolo that consists of:
CodiceTipo: alphanumeric format; max length 35 characters.
CodiceValore: alphanumeric format; max length 35 characters.
Descrizione: alphanumeric format; max length 1000 characters.
Quantita: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 21 characters.
UnitaMisura: alphanumeric format; max length 10 characters.
DataInizioPeriodo: the date must be represented according to ISO 8601:2004 format, with precision YYYY-MM-DD.
DataFinePeriodo: the date must be represented according to ISO 8601:2004 format, with precision YYYY-MM-DD.
PrezzoUnitario: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 21 characters.
ScontoMaggiorazione that consists of the same fields of ScontoMaggiorazioneType type, described at paragraph 2.2.9.1.
PrezzoTotale: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 21 characters.
AliquotaIVA: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 6 characters.
Ritenuta: alphanumeric format; length of 2 characters; the value allowed is:
SI sale / service subject to witholding
Natura: alphanumeric format; min length 2 and max length 4 characters; the values allowed are:
N1 excluded pursuant to Art. 15 DPR 633/72
N2.1 not subject to VAT under the articles from 7 to 7-septies of DPR 633/72

N2.2 not subject – other cases
N3.1 not taxable – exportations
N3.2 not taxable – intra Community transfers
N3.3 not taxable – transfers to San Marino
N3.4 not taxable – transactions treated as export supplies
N3.5 not taxable – for declaration of intent
N3.6 not taxable – other transactions that don’t contribute to the determination of ceiling
N4 exempt
N5 margin regime
N6.1 reverse charge – transfer of scrap and of other recyclable materials
N6.2 reverse charge – transfer of gold and silver in accordance with law 7/2000 as well as used jewelry to OPO
N6.3 reverse charge – subcontracting in the construction sector
N6.4 reverse charge – transfer of buildings
N6.5 reverse charge – transfer of mobile phones
N6.6 reverse charge – transfer of electronic products
N6.7 reverse charge – provisions in the construction and related sectors
N6.8 reverse charge – transactions in the energy sector
N6.9 reverse charge – other cases
N7 VAT paid in other EU countries (telecommunications, tele- broadcasting and electronic services provision pursuant to Art. 7 -octies, paragraph 1, letter a, b, art. 74-sexies Italian Presidential Decree 633/72)
RiferimentoAmministrazione: alphanumeric format; max length 20 characters.
AltriDatiGestionali that consists of:
TipoDato: alphanumeric format; max length 10 characters.
RiferimentoTesto: alphanumeric format; max length 60 characters.

RiferimentoNumero: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 21 characters.
RiferimentoData: the date must be represented according to ISO 8601:2004 format, with precision YYYY-MM-DD.
2.2.10.2 Dati Riepilogo
The fields contained in this block are repeated for every VAT rate, nature or distinct values of element <Esigibilità>. For this reason, the block has numerosity 0-N.
Figure 28: Element DatiRiepilogo
AliquotaIVA: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 6 characters.
Natura: alphanumeric format; min length 2 and max length 4 characters; the values allowed are:
N1 excluded pursuant to Art. 15 DPR 633/72
N2.1 not subject to VAT under the articles from 7 to 7-septies of DPR 633/72
N2.2 not subject – other cases
N3.1 not taxable – exportations
N3.2 not taxable – intra Community transfers

### Source page 87 image

![Rendered source page 87](/assets/page-087.png)

N3.3 not taxable – transfers to San Marino
N3.4 not taxable – transactions treated as export supplies
N3.5 not taxable – for declaration of intent
N3.6 not taxable – other transactions that don’t contribute to the determination of ceiling
N4 exempt
N5 margin regime
N6.1 reverse charge – transfer of scrap and of other recyclable materials
N6.2 reverse charge – transfer of gold and silver in accordance with law 7/2000 as well as used jewelry to OPO
N6.3 reverse charge – subcontracting in the construction sector
N6.4 reverse charge – transfer of buildings
N6.5 reverse charge – transfer of mobile phones
N6.6 reverse charge – transfer of electronic products
N6.7 reverse charge – provisions in the construction and related sectors
N6.8 reverse charge – transactions in the energy sector
N6.9 reverse charge – other cases
N7 VAT paid in other EU countries (telecommunications, tele- broadcasting and electronic services provision pursuant to Art. 7 - octies, paragraph 1, letter a, b, art. 74-sexies Italian Presidential Decree 633/72)
SpeseAccessorie: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 15 characters.
Arrotondamento: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 21 characters.
ImponibileImporto: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 15 characters.
Imposta: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 15 characters.
EsigibilitaIVA: alphanumeric format; length of 1 character; the values allowed are:

I VAT payable immediately
D unrealized VAT
S split payment
RiferimentoNormativo: alphanumeric format; max length 100 characters.

## Citation

- [source.pdf, pages 83–89](../references/source.pdf#page=83)
