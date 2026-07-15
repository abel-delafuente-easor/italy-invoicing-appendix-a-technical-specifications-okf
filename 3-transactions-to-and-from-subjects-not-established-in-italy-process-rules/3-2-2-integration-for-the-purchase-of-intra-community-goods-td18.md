---
type: Technical Specification Section
title: 3.2.2 Integration for the purchase of intra-Community goods - TD18
description: Section 3.2.2 from source pages 96–97.
resource: references/source.pdf#page=96
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 96-97
---

# 3.2.2 Integration for the purchase of intra-Community goods - TD18

Parent: [3.2 METHOD OF PREPARING FILES FOR THE TRANSMISSION OF PASSIVE TRANSACTIONS](3-2-method-of-preparing-files-for-the-transmission-of-passive-transactions.md)

## Source content

Description of the transaction: the T/P resident in another EU country issues an invoice for the sale of goods to the T/C resident or established in the national territory indicating the taxable amount but not the related tax as the transaction seen from the side of the issuer is not taxable in the transferor's country of residence, while it is taxable in Italy and the tax is paid by the transferee.
6Please note that if the T/P issues an invoice showing the Italian VAT number opened through a tax representative or direct identification pursuant to art. 35-ter of Italian Presidential Decree 633/72, the document issued will have no relevance for VAT purposes (resolution no. 89/E of 25 August 2010). Therefore, if the T/P is non-EU, the T/C must send a TD17 with a self-invoice value indicating the foreign identification of the T/P; if, instead, the T/P is resident in an EU country, the T/C must transmit a TD17 with the value of integration of the invoice issued through the foreign VAT position having relevance for VAT purposes, indicating the foreign identification of the T/P.

In order to fulfill the communication obligations referred to in Article 1, paragraph 3-bis, of Legislative Decree 5 August 2015, n. 127, for transactions carried out starting from 1 July 2022, the buyer/orderer must prepare another document, to supplement the invoice received from the EU taxable person, and send it via the ES with document type TD18 which will be delivered only to the issuer (given that it is the latter to be required to integrate VAT in invoice).The transmission of a TD18 document type also makes it possible to fulfill the integration obligation pursuant to Article 46 of Legislative Decree no. 331 of 1993.
The TD18 code must also be used for intra-community purchases with the introduction of goods in a VAT warehouse.
For transactions carried out until 30 June 2022, as an alternative to the transmission of TD18 via ES, the buyer/orderer can manually integrate the invoice and is obliged to communicate the invoice data received from the foreign supplier, integrated with the tax data, through the old communication mode of the esterometro.
3.2.2.1 Compilation of the document XML TD18
• <CedentePrestatore>: data of the foreign transferor indicating the country of residence
of the same
- <CessionarioCommittente>: data of the T/C making the integration
- <Data> of the "Dati Generali" section: date of receipt (or in any case a date falling within
the month of receipt of the invoice issued by the foreign supplier)
- For each transaction: fill in the <DettaglioLinee> section with the characteristic data of
each transaction respecting the mandatory nature of the fields which if not fulfilled will result in discarding (indication of the taxable amount present in the invoice sent by the T/P and the related tax calculated by the T/C or of the Nature in case it is not a taxable transaction, for example, for non-taxable purchases with use of the Ceiling, N3.5 must be indicated; in the case of introduction of goods in a VAT warehouse following an intra- community purchase, Nature N3.6 must be indicated; in the case of exempt purchases, Nature N4 must be indicated).
- <DatiFattureCollegate>: the details of the reference invoice and, for this purpose, the
ESId attributed to it by the interchange system, when available
- <Numero>: it is advisable to use ad hoc progressive numbering

## Citation

- [source.pdf, pages 96–97](../references/source.pdf#page=96)
