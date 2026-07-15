---
type: Technical Specification Section
title: 3.2.1 Integration/self-invoice for the purchase of services from abroad - TD17
description: Section 3.2.1 from source pages 95–96.
resource: references/source.pdf#page=95
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 95-96
---

# 3.2.1 Integration/self-invoice for the purchase of services from abroad - TD17

Parent: [3.2 METHOD OF PREPARING FILES FOR THE TRANSMISSION OF PASSIVE TRANSACTIONS](3-2-method-of-preparing-files-for-the-transmission-of-passive-transactions.md)

## Source content

Description of the transaction: the transferor/provider (T/P) not resident and without a permanent establishment in the territory of the State (also resident in the Republic of San Marino or in the Vatican City State) issues an invoice for the provision of services to the transferee/customer (T/C) resident or established in the national territory indicating the taxable amount but not the related tax as the transaction, seen from the issuer's side, is not subject to taxation and is taxable in Italy and the tax is paid by the customer resident or established in Italy stabilito in Italia5.
The buyer/orderer, pursuant to Article 17, second paragraph, of Presidential Decree no. 633 of October 26 1972, must supplement the document received (in the case of intra-EU services) or issue a self-invoice (in the case of non-EU services) to indicate the tax due which must then flow into its liquidation.
In order to fulfill the communication obligations referred to in Article 1, paragraph 3-bis, of Legislative Decree 5 August 2015, n. 127, for transactions carried out starting from July the first 2022, the buyer/orderer must prepare another document, to supplement the invoice received from the EU taxable person, and send it via the ES with document type TD17 which will be delivered only to the issuer (given that it is the latter who is required to integrate the invoice with VAT). The transmission of a document of type TD17 also makes it possible to fulfill the obligation of integration pursuant to Article 17, second paragraph, of Presidential Decree no. 633 of 26 October 1972.
5 Pursuant to art. 17, fourth paragraph, of Presidential Decree no. 633/72, the reverse charge does not apply (and the TD17 must not be used) if the provision of services territorially relevant has been carried out by the non-resident subject through a permanent establishment in the territory of the State.

The TD17 must also be used to communicate data relating to the provision of services (not relevant for VAT purposes in Italy) carried out by a non-established person received from an Italian taxable subject.
For transactions carried out until June 30 2022, as an alternative to the transmission of the TD17 via the ES, the buyer/orderer  can manually integrate the invoice or issue a paper or electronic self-invoice extra ES and is obliged to communicate the data of the transaction received from the foreign supplier, integrated with that of the tax, through the old communication mode of the esterometro
3.2.1.1 Compilation of the XML document with code TD17
• <CedentePrestatore>: data of the foreign lender indicating the country of residence of the
same6
- <CessionarioCommittente>: data of the T/C that performs the integration or issues the
self-invoice
- <Data>of the "Dati Generali" section:
- the date of receipt (or in any case a date falling within the month of receipt of the invoice issued by the foreign supplier), in the case of issue of the supplementary document relating to the purchase of intra-EU services
- the date of execution of the transaction, in the case of issue of the self- invoice relating to the purchase of non-EU services or purchases of services from a service provider resident in the Republic of San Marino or in the Vatican City State.
- For each transaction: fill in the <DettaglioLinee> section with the characteristic data of
each transaction respecting the mandatory nature of the fields which if not fulfilled will result in discarding (indication of the taxable amount present in the invoice sent by the T/P and the related tax calculated by the T/C or of the Nature in case it is not a taxable transaction, for example code N3.4 in case of non-taxability, code N4 in case of exemption, code N2.2 in case of purchase of goods not relevant for VAT purposes in Italy)
- <DatiFattureCollegate>: the details of the reference invoice and, for this purpose, the
ESId attributed to it by the interchange system, when available
- <Numero>: it is advisable to use ad hoc progressive numbering

## Citation

- [source.pdf, pages 95–96](../references/source.pdf#page=95)
