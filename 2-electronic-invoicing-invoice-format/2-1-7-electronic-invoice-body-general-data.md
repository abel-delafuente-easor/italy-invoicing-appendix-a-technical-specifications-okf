---
type: Technical Specification Section
title: '2.1.7 ELECTRONIC INVOICE BODY: General data'
description: Section 2.1.7 from source pages 40–46.
resource: references/source.pdf#page=40
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 40-46
---

# 2.1.7 ELECTRONIC INVOICE BODY: General data

Parent: [2.1 PART ONE](2-1-part-one.md)

## Source content

<DatiGenerali>
DatiGeneraliDocumento
TipoDocumento: type of document being transmitted (invoice, deposit/advance on invoice, deposit/advance on fee, credit note, debit note, fee, self-invoicing).
Divisa: type of currency used to indicate the amounts.
Data: document date.
Numero: sequential number attributed by the seller/provider to the document. This must contain at least one numerical character. Otherwise, the file is rejected with error code 00425.
DatiRitenuta (the following elements must be entered if tax withholding or social security contributions, that cannot be represented as cash, are applicable)
TipoRitenuta: type of withholding (natural persons, legal persons, social security contribution).
ImportoRitenuta: amount of the withholding.
AliquotaRitenuta: withholding tax rate (expressed as a percentage %).
CausalePagamento: payment reason code (the code corresponds to that used to complete form CU). Until 31 december 2020, the use of code “Z” is also allowed.

DatiBollo (in the event that stamp duty is payable, the field BolloVirtuale must be filled, instead the field ImportoBollo isn’t mandatory)
BolloVirtuale: indicates that stamp duty has been paid pursuant to Decree of the Ministry of the Economy and Finance of 17 June 2014 (virtual stamp duty).
ImportoBollo: amount of stamp duty.
DatiCassaPrevidenziale (the following fields must be entered in the event that pension contributions are payable)
TipoCassa: pension fund of the relevant professional category.
AlCassa: contribution rate (expressed as a percentage %) envisaged for the pension fund.
ImportoContributoCassa:  amount of the contribution relating to the pension fund of the professional category.
ImponibileCassa: total amount of turnover on which to apply the pension fund contribution.
AliquotaIVA: VAT applied to the pension fund contribution This must be expressed as a percentage (e.g. 10% is expressed as 10.00 and not as 0.10), otherwise, the file is rejected with error code 00424. If this is not applicable, the element must be entered as zero: if entered as zero, the system verifies that the element Naturais present; if it is absent, the file is rejected with error code 00413.
Ritenuta: indication of whether the fund contribution is subject to withholding. If subject to withholding (element entered as SI (YES)), the system checks for the presence of the DatiRitenuta  block referred to above: if this block is absent, the file is rejected with error code 00415.
Natura: code which expresses the non-taxable nature of the pension contribution. This must be present only if the AliquotaIVA element is entered as zero. If it is present, with a value other than zero entered for the AliquotaIVA element, the file is rejected with error code 0414.
RiferimentoAmministrazione: any references of use to the addressee for automation of the administrative management of the invoicing transaction (expense item, income statement, etc.).
ScontoMaggiorazione
Tipo: indicate whether this is a discount or supplement.
Percentuale: percentage discount or supplement.

Importo: amount of the discount or supplement.
ImportoTotaleDocumento: total amount of the document including tax charged to the buyer/orderer.
Arrotondamento: amount of any rounding on the document total.
Causale: description of the reason for the document.
Art73: indicates whether the document has been issued according to methods and terms laid down in a ministerial decree pursuant to article 73 of Italian Presidential Decree 633/72 (this enables the seller/provider to issue several documents with the same number in the same year).
DatiOrdineAcquisto (data on the purchase order that led to the sale/provision to which the invoice document refers)
RiferimentoNumeroLinea: number of the line or lines of detail of the invoice to which the purchase order, as identified by the next three elements, (IdDocumento, Data, NumItem) refers; if the purchase order refers to the entire invoice, this element must not be entered.
IdDocumento: number of the purchase order associated with the invoice or with the invoice line/lines indicated in the RiferimentoNumeroLinea element.
Data: date of the purchase order associated with the invoice or with the invoice line/lines indicated in the RiferimentoNumeroLinea element.
NumItem: identity code of the single item (order line) in the purchase order associated with the invoice or with the invoice line/lines indicated in the RiferimentoNumeroLinea element.
CodiceCommessaConvenzione: code of the order or agreement associated with the invoice.
CodiceCUP: code managed by the CIPE (Interministerial Committee for Economic Planning) which characterises every public investment project (Individual Project Code).
CodiceCIG: Tender procedure Identification Code.
DatiContratto (data on the contract that led to the sale/provision to which the invoice document refers)
RiferimentoNumeroLinea: number of the line or lines of detail of the invoice to which the contract, as identified by the next three elements (IdDocumento, Data NumItem), refers; if the contract refers to the entire invoice, this element must not be entered.
IdDocumento: number of the contract associated with the invoice or with the invoice line/lines indicated in the RiferimentoNumeroLinea element.

Data: date of the contract associated with the invoice or with the invoice line/lines indicated in the RiferimentoNumeroLinea element.
NumItem: identity code of the single item (contract line) in the contract associated with the invoice or with the invoice line/lines indicated in the RiferimentoNumeroLinea element.
CodiceCommessaConvenzione: code of the order or agreement associated with the invoice.
CodiceCUP: code managed by the CIPE (Interministerial Committee for Economic Planning) which characterises every public investment project (Individual Project Code).
CodiceCIG: Tender procedure Identification Code.
DatiConvenzione (data on the agreement linked to the invoice)
RiferimentoNumeroLinea: number of the line or lines of detail of the invoice to which the agreement, as identified by the next three elements (IdDocumento, Data, NumItem), refers; if the agreement refers to the entire invoice, this element must not be entered.
IdDocumento: number of the agreement associated with the invoice or with the invoice line/lines indicated in the RiferimentoNumeroLinea element.
Data: date of the agreement associated with the invoice or with the invoice line/lines indicated in the RiferimentoNumeroLinea element.
NumItem: identity code of the single item (agreement line) in the agreement associated with the invoice or with the invoice line/lines indicated in the RiferimentoNumeroLinea element.
CodiceCommessaConvenzione: code of the order or agreement associated with the invoice.
CodiceCUP: code managed by the CIPE (Interministerial Committee for Economic Planning) which characterises every public investment project (Individual Project Code).
CodiceCIG: Tender procedure Identification Code.
DatiRicezione (data on receipt of the goods/service to which the invoice document refers)
RiferimentoNumeroLinea: number of the line or lines of detail of the invoice to which the receipt, as identified by the next three elements (IdDocumento, Data, NumItem), refers; if the receipt refers to the entire invoice, this element must not be entered.
IdDocumento: number of the receipt associated with the invoice or with the invoice line/lines indicated in the RiferimentoNumeroLinea element.

Data: date of the receipt associated with the invoice or with the invoice line/lines indicated in the RiferimentoNumeroLinea element.
NumItem: identity code of the single item (receipt line) in the receipt associated with the invoice or with the invoice line/lines indicated in the RiferimentoNumeroLinea element.
CodiceCommessaConvenzione: code of the order or agreement associated with the invoice.
CodiceCUP: code managed by the CIPE (Interministerial Committee for Economic Planning) which characterises every public investment project (Individual Project Code).
CodiceCIG: Tender procedure Identification Code.
DatiFattureCollegate (data on the invoice with which the document in question is associated)
RiferimentoNumeroLinea: number of the line or lines of detail of the document to which the associated invoice, as identified by the next three elements (IdDocumento, Data, NumItem), refers; if the associated invoice refers to the entire document, this element must not be entered.
IdDocumento: number of the invoice associated with the document or with the document line/lines indicated in the RiferimentoNumeroLinea element.
Data: date of the invoice associated with the document or with the document line/lines indicated in the RiferimentoNumeroLinea element. It must never be later than the date of the document in question; otherwise, the file is rejected with error code 00418.
NumItem: identifier of the individual entry (associated invoice line) of the invoice associated with the document or with the document line/lines indicated in the element RiferimentoNumeroLinea.
CodiceCommessaConvenzione: code of the order or agreement associated with the invoice.
CodiceCUP: code managed by the CIPE (Interministerial Committee for Economic Planning) which characterises every public investment project (Individual Project Code).
CodiceCIG: Tender procedure Identification Code.
DatiSAL
RiferimentoFase: stage of progress to which the invoice refers.
DatiDDT (in cases in which a transport document associated with the invoice is present, in cases of deferred invoicing, the following elements must be entered for each transport document)

NumeroDDT: Transport Document number.
DataDDT: Transport Document date (expressed according to the ISO 8601:2004 format).
RiferimentoNumeroLinea: number of the line or lines of detail of the invoice to which the Transport Document [DDT] (as identified by the NumeroDDT and DataDDT elements) refers; if the transport document refers to the entire invoice, this element must not be entered.
DatiTrasporto
DatiAnagraficiVettore
IdFiscaleIVA (these elements enable the VAT number to be entered for subjects resident in Italy or the tax ID assigned by the authority of their country to be entered for non-resident subjects)
IdPaese: country code of the country which assigned a tax identity to the carrier.
IdCodice: tax ID number or code of the carrier.
CodiceFiscale: taxpayer identification code (codice fiscale) of the carrier.
Anagrafica
Denominazione: firm, trading name or company name of the carrier if not a natural person.
Nome: name of the carrier if a natural person.
Cognome: surname of the carrier if a natural person.
Titolo: title of the carrier.
CodEORI: number of the EORI (Economic Operator Registration and Identification) Code on the basis of Regulation (EC) no. 312 of 16 April 2009. In force since 1 July 2009 this code identifies economic operators in relations with customs authorities over the entire territory of the European Union.
NumeroLicenzaGuida: ID number of the driving licence.
MezzoTrasporto:means of transport used
CausaleTrasporto: justification for the transport.
NumeroColli: number of packages transported.

Descrizione: description (nature, quality, appearance, etc.) of the packages transported.
UnitaMisuraPeso: unit of measurement of the weight of the goods transported.
PesoLordo: gross weight of the goods.
PesoNetto: net weight of the goods.
DataOraRitiro: date and time of collection of the goods.
DataInizioTrasporto: transport starting date.
TipoResa: code identifying the type of return.
IndirizzoResa
Indirizzo: return address (name of street, square, etc., and any street number).
NumeroCivico: street number of the return address, if not included in the previous field.
CAP: postcode of the return address.
Comune: municipality to which the return address refers.
Provincia: abbreviation code of the province to which the municipality or city belongs.
Nazione: country code.
DataOraConsegna: date and time of delivery of the goods.
FatturaPrincipale (present in the case of an invoice for ancillary transactions, issued by road hauliers to obtain subsidies in VAT registration and payment)
NumeroFatturaPrincipale: number of the invoice in relation to the transport of goods, to be indicated on invoices issued by road hauliers to certify the ancillary transactions.
DataFatturaPrincipale: date of main invoice.

## Citation

- [source.pdf, pages 40–46](../references/source.pdf#page=40)
