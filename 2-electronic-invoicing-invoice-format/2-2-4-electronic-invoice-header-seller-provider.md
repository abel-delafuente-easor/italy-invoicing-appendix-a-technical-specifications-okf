---
type: Technical Specification Section
title: '2.2.4 Electronic invoice header: Seller/provider'
description: Section 2.2.4 from source pages 58–65.
resource: references/source.pdf#page=58
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 58-65
---

# 2.2.4 Electronic invoice header: Seller/provider

Parent: [2.2 PART TWO](2-2-part-two.md)

## Source content

Figure 3: Element CedentePrestatore
The complex element CedentePrestatore consists of fields illustrated in figure 3 and described below.
2.2.4.1 Dati Anagrafici

### Source page 58 image

![Rendered source page 58](/assets/page-058.png)

Figure 4: Element Dati Anagrafici of Cedente Prestatore
The complex element DatiAnagrafici uses the complex type DatiAnagraficiCedenteType, that consists of elements IdFiscaleIVA and Anagrafica whose structures, IdFiscaleType and AnagraficaType, are common to more elements of the schema and described below.

### Source page 59 image

![Rendered source page 59](/assets/page-059.png)

IdFiscaleType
Figure 5: Complex type IdFiscaleType
The complex type IdFiscaleType consists of
IdPaese: country code according to the alpha-2 code of the ISO 3166-1 standard.
IdCodice: alphanumeric format; max length 28 characters.
AnagraficaType
Figure 6: Complex type AnagraficaType
The complex type AnagraficaType consists of
Denominazione: alphanumeric format; max length 80 characters. To be filled in instead of fields Nome and Cognome below.
Nome: alphanumeric format; max length 60 characters. To be filled with field Cognome and in instead of field Denominazione.
Cognome: alphanumeric format; max length 60 characters. To be filled with field Nome and in instead of field Denominazione.

### Source page 60 image

![Rendered source page 60](/assets/page-060.png)

Titolo: alphanumeric format; min length 2 and max length 10 characters.
CodEORI: alphanumeric format; min length 13 and max length 17 characters.
The other fields of complex type DatiAnagraficiCedenteType are:
CodiceFiscale: alphanumeric format; min length 11 and max length 16 characters.
AlboProfessionale: alphanumeric format; max length 60 characters.
ProvinciaAlbo: alphanumeric format; length of 2 characters.
NumeroIscrizioneAlbo: alphanumeric format; max length 60 characters.
DataIscrizioneAlbo: the date must be represented according to ISO 8601:2004 format, with the following precision: YYYY-MM-DD.
RegimeFiscale: alphanumeric format; length of 4 characters; the values allowed are:
RF01 Ordinary;
RF02 Minimum taxpayers (Art. 1, section 96-117, Italian Law 244/07);
RF04 Agriculture and connected activities and fishing (Arts. 34 and 34-bis, Italian Presidential Decree 633/72);
RF05 Sale of salts and tobaccos (Art. 74, section 1, Italian Presidential Decree 633/72);
RF06 Match sales (Art. 74, section 1, Italian Presidential Decree 633/72);
RF07 Publishing (Art. 74, section 1, Italian Presidential Decree 633/72);
RF08 Management of public telephone services (Art. 74, section 1, Italian Presidential Decree 633/72);
RF09 Resale of public transport and parking documents (Art. 74, section 1, Italian Presidential Decree 633/72);
RF10 Entertainment, gaming and other activities referred to by the tariff attached to Italian Presidential Decree 640/72 (Art. 74, section 6, Italian Presidential Decree 633/72);
RF11 Travel and tourism agencies (Art. 74-ter, Italian Presidential Decree 633/72);

RF12 Farmhouse accommodation/restaurants (Art. 5, section 2, Italian law 413/91);
RF13 Door-to-door sales (Art. 25-bis, section 6, Italian Presidential Decree 600/73);
RF14 Resale of used goods, artworks, antiques or collector's items (Art. 36, Italian Decree Law 41/95);
RF15 Artwork, antiques or collector's items auction agencies (Art. 40-bis, Italian Decree Law 41/95);
RF16 VAT paid in cash by P.A. (Art. 6, section 5, Italian Presidential Decree 633/72);
RF17 VAT paid in cash by subjects with business turnover below Euro 200,000 (Art. 7, Italian Decree Law 185/2008);
RF18 Other;
RF19 Flat rate regime (Art. 1, section 54-89, Italian Law 190/2014)
RF20 Cross-border VAT exemption regime (EU Directive 2020/285)
2.2.4.2 Sede
Figure 7: Element Sede of CedentePrestatore
The complex element Sede consists of
Indirizzo: alphanumeric format; max length 60 characters.

### Source page 62 image

![Rendered source page 62](/assets/page-062.png)

NumeroCivico: alphanumeric format; max length 8 characters.
CAP: numeric format; length of 5 characters.
Comune: alphanumeric format; max length 60 characters.
Provincia: alphanumeric format; length of 2 characters.
Nazione: country code according to the alpha-2 code of the ISO 3166-1 standard.
2.2.4.3 Stabile Organizzazione
Figure 8: Element StabileOrganizzazione
The element StabileOrganizzazione consists of the same fields of the element Sede of CedentePrestatore, inside type IndirizzoType and described at paragraph 2.2.4.2.

### Source page 63 image

![Rendered source page 63](/assets/page-063.png)

2.2.4.4 Iscrizione R.E.A.
Figure 9: Element IscrizioneREA
The element IscrizioneREA consists of
Ufficio: alphanumeric format; length of 2 characters.
NumeroREA: alphanumeric format; max length 20 characters.
CapitaleSociale: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 15 characters.
SocioUnico: alphanumeric format; length of 2 characters; the values allowed are:
SU sole shareholder.
SM several shareholders.
StatoLiquidazione: alphanumeric format; length of 2 characters; the values allowed are:
LS in liquidation.
LN not in liquidation.

### Source page 64 image

![Rendered source page 64](/assets/page-064.png)

2.2.4.5 Contatti
Figure 10: Element Contatti
Telefono: alphanumeric format; min length 5 and max length 12 characters.
Fax: alphanumeric format; min length 5 and max length 12 characters.
Email: alphanumeric format; min length 7 and max length 256 characters.
2.2.4.6 Riferimento Amministrazione
The last element inside of CedentePrestatoreType is:
RiferimentoAmministrazione: alphanumeric format; max length 20 characters.

### Source page 65 image

![Rendered source page 65](/assets/page-065.png)

## Citation

- [source.pdf, pages 58–65](../references/source.pdf#page=58)
