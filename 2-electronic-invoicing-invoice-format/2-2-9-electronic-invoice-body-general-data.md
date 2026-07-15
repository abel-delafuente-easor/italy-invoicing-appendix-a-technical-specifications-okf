---
type: Technical Specification Section
title: '2.2.9 Electronic invoice body: General data'
description: Section 2.2.9 from source pages 71–83.
resource: references/source.pdf#page=71
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 71-83
---

# 2.2.9 Electronic invoice body: General data

Parent: [2.2 PART TWO](2-2-part-two.md)

## Source content

Figure 18: Element DatiGenerali
The complex element Dati Generali consists of fields illustrated in figure 18 and described below.

### Source page 71 image

![Rendered source page 71](/assets/page-071.png)

2.2.9.1 Dati Generali Documento
Figure 19: Element DatiGeneraliDocumento

### Source page 72 image

![Rendered source page 72](/assets/page-072.png)

The complex element DatiGeneraliDocumento consists of following fields:
TipoDocumento: alphanumeric format; length of 4 characters; the values allowed are::
TD01 Invoice
TD02 Advance/down payment on invoice
TD03 Advance/down payment on fee
TD04 Credit Note
TD05 Debit Note
TD06 Fee
TD16 Reverse charge internal invoice integration
TD17 Integration/self invoicing for purchase services from abroad
TD18 Integration for purchase of intra UE goods
TD19 Integration/self invoicing for purchase of goods ex art.17 c.2 DPR 633/72
TD20 Self invoice invoicing for regularization and integration of invoices (ex article 6 c.9-bis d.lgs. 471/97 or article 46 c.5 d.l. 331/93)
TD21 Self invoicing for splaphoning
TD22 Extractions of goods from VAT Warehouse
TD23 Extractions of goods from VAT Warehouse with payment of VAT
TD24 Deferred invoice ex art.21, c.4, third period lett. a) DPR 633/72
TD25 Deferred invoice ex art.21, c.4, third period lett. b) DPR 633/72
TD26 Sale of depreciable assets and for internal transfers (ex art.36 DPR 633/72)
TD27 Self invoicing for self consumption or for free transfer without recourse
TD28 Purchases from San Marino with VAT (paper invoice)

TD29 Communication for omitted or irregular invoicing (article 6, paragraph 8, Legislative Decree 471/97)
Divisa: this element must be indicated according to ISO 4217 alpha-3:2001 standard (es.: EUR, USD, GBP, CZK………).
Data: the date must be represented according to ISO 8601:2004 format, with the precision YYYY-MM-DD.
Numero: alphanumeric format; max length 20 characters.
DatiRitenuta that consists of:
TipoRitenuta: alphanumeric format; length of 4 characters; the values allowed
are:
RT01 Witholding tax natural persons
RT02 Witholding corporate entities
RT03 INPS contribution
RT04 ENASARCO contribution
RT05 ENPAM contribution
RT06 Other social security contribution
ImportoRitenuta: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 15 characters.
AliquotaRitenuta: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 6 characters.
CausalePagamento: alphanumeric format; max length 2 characters; the values allowed are those of CU (see compilation instructions of CU model), if applicable. Until 31 december 2020, the use of code “Z” is also allowed.
DatiBollo that consists of:
BolloVirtuale: alphanumeric format; length of 2 characters; the value allowed is
SI duty stamp paid under MEF decree 16 june 2014 (article 6)
ImportoBollo: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 15 characters.
DatiCassaPrevidenziale  that consists of:

TipoCassa: alphanumeric format; length of 4 characters; the values allowed are:
TC01 National Pension and Welfare Fund for Lawyers and Solicitors
TC02 Pension fund for accountants
TC03 Pension and welfare fund for surveyors
TC04 National pension and welfare fund for self-employed engineers and architects
TC05 National fund for solicitors
TC06 National pension and welfare fund for bookkeepers and commercial experts
TC07 National welfare board for sales agents and representatives (ENASARCO - Ente Nazionale Assistenza Agenti e Rappresentanti di Commercio)
TC08 National pension and welfare board for employment consultants (ENPACL - Ente Nazionale Previdenza e Assistenza Consulenti del Lavoro)
TC09 National pension and welfare board for doctors (ENPAM - Ente Nazionale Previdenza e Assistenza Medici)
TC10 National pension and welfare board for pharmacists (ENPAF - Ente Nazionale Previdenza e Assistenza Farmacisti )
TC11 National pension and welfare board for veterinary physicians (ENPAV - Ente Nazionale Previdenza e Assistenza Veterinari)
TC12 National pension and welfare board for agricultural employees (ENPAIA - Ente Nazionale Previdenza e Assistenza Impiegati dell'Agricoltura)
TC13 Pension fund for employees of shipping companies and maritime agencies)
TC14 National pension institute for Italian journalists (INPGI - Istituto Nazionale Previdenza Giornalisti Italiani)
TC15 National welfare board for orphans of Italian doctors (ONAOSI - Opera Nazionale Assistenza Orfani Sanitari Italiani)

TC16 Autonomous supplementary welfare fund for Italian journalists (CASAGIT - Cassa Autonoma Assistenza Integrativa Giornalisti Italiani)
TC17 Pension board for industrial experts and graduate industrial experts (EPPI - Ente Previdenza Periti Industriali e Periti Industriali Laureati)
TC18 National multi-category pension and welfare board (EPAP - Ente Previdenza e Assistenza Pluricategoriale)
TC19 National pension and welfare board for biologists (ENPAB - Ente Nazionale Previdenza e Assistenza Biologi)
TC20 National pension and welfare board for the nursing profession (ENPAPI - Ente Nazionale Previdenza e Assistenza Professione Infermieristica)
TC21 National pension and welfare board for psychologists (ENPAP - Ente Nazionale Previdenza e Assistenza Psicologi)
TC22 National Social Security Institute (INPS - Istituto Nazionale della Previdenza Sociale)
AlCassa: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 6 characters.
ImportoContributoCassa:  numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 15 characters.
ImponibileCassa: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 15 characters.
AliquotaIVA: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 6 characters.
Ritenuta: alphanumeric format; length of 2 characters; the value allowed is:
SI fund contribution subject to withholding
Natura:  alphanumeric format; min length 2 and max length 4 characters; the values allowed are:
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
N7 VAT paid in other EU countries (telecommunications, tele- broadcasting and electronic services provision pursuant to Art. 7 -octies, paragraph 1 lett. a, b, art. 74-sexies Italian Presidential Decree 633/72)
RiferimentoAmministrazione: alphanumeric format; max length 20 characters.
ScontoMaggiorazione  that consists of:
Tipo: alphanumeric format; length of 2 characters; the values allowed are:

SC discount
MG supplement
Percentuale: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 6 characters.
Importo: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 21 characters.
ImportoTotaleDocumento:  numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 15 characters.
Arrotondamento:  numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 15 characters.
Causale: alphanumeric format; max length 200 characters.
Art73:  alphanumeric format; length of 2 characters; the value allowed is:
SI document issued according to procedures and terms established by MD pursuant to Art. 73 Prime Ministerial Decree 633/72.
2.2.9.2 Ordine Acquisto, Contratto, Convenzione, Ricezione e Fatture Collegate
Figure 20: Elements DatiOrdineAcquisto, DatiContratto, DatiConvenzione, DatiRicezione and
DatiFattureCollegate.
All this five elements use DatiDocumentiCorrelatiType type, described below.

### Source page 78 image

![Rendered source page 78](/assets/page-078.png)

Figure 21: Type DatiDocumentiCorrelatiType
RiferimentoNumeroLinea: numeric format; max length 4 characters.
IdDocumento: alphanumeric format; max length 20 characters.
Data: the date must be represented according to ISO 8601:2004 format, with precision YYYY-MM-DD.
NumItem: alphanumeric format; max length 20 characters.
CodiceCommessaConvenzione: alphanumeric format; max length 100 characters.
CodiceCUP:  alphanumeric format; max length 15 characters.
CodiceCIG: alphanumeric format; max length 15 characters.
2.2.9.3 Dati Sal
This block must be filled in in the case of an invoice for an intermediary state of progress
Figure 22: Element DatiSal
RiferimentoFase: numeric format; max length 3 characters.

### Source page 79 image

![Rendered source page 79](/assets/page-079.png)

2.2.9.4 Dati Ddt (Documento Di Trasporto)
Figure 23: Element DatiDDT
NumeroDDT: alphanumeric format; max length 20 characters.
DataDDT: the date must be represented according to ISO 8601:2004 format, with precision YYYY-MM-DD.
RiferimentoNumeroLinea: numeric format; max length 4 characters.

### Source page 80 image

![Rendered source page 80](/assets/page-080.png)

2.2.9.5 Dati Trasporto
Figure 24: Element DatiTrasporto
The element DatiTrasporto consists of:

### Source page 81 image

![Rendered source page 81](/assets/page-081.png)

DatiAnagraficiVettore that consists of:
IdFiscaleIVA: it uses the IdFiscaleType structure, described at paragraph 2.2.4.1 to which reference should be made.
CodiceFiscale: alphanumeric format; min length 11 and max length  16 characters.
Anagrafica: it uses AnagraficaType structure, described at paragraph 2.2.4.1 to which reference should be made.
NumeroLicenzaGuida: alphanumeric format; max length 20 characters.
MezzoTrasporto: alphanumeric format; max length 80 characters.
CausaleTrasporto: alphanumeric format; max length 100 characters.
NumeroColli: alphanumeric fumerico; max length 4 characters.
Descrizione: alphanumeric format; max length 100 characters.
UnitaMisuraPeso: alphanumeric format; max length 10 characters.
PesoLordo: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 7 characters.
PesoNetto: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 7 characters.
DataOraRitiro: the date must be represented according to ISO 8601:2004 format, with precision YYYY-MM-DDTHH:MM:SS.
DataInizioTrasporto: the date must be represented accordin to ISO 8601:2004 format, with precision YYYY-MM-DD.
TipoResa: code of term ‘resa’ (Incoterms) according to ICC-Camera di Commercio Internazionale standard (alphanumeric format, length of 3 characters)
IndirizzoResa that consists of the same fields of Sede of CedentePrestatore element, described at paragraph 2.2.4.2 (IndirizzoType).
DataOraConsegna the date must be represented according to ISO 8601:2004 format, with precision YYYY-MM-DDTHH:MM:SS.
2.2.9.6 Fattura Principale

Figure 25: Element FatturaPrincipale
NumeroFatturaPrincipale: alphanumeric fromat; max length 20 characters.
DataFatturaPrincipale: the date must be represented according to ISO 8601:2004 format, with precision YYYY-MM-DD.

### Source page 83 image

![Rendered source page 83](/assets/page-083.png)

## Citation

- [source.pdf, pages 71–83](../references/source.pdf#page=71)
