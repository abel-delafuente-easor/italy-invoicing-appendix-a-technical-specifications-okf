---
type: Technical Specification Section
title: 3.2.3 Integration/self-invoice for the purchase of goods pursuant to art. 17
  para.2 of Italian Presidential Decree 633/72 - TD19
description: Section 3.2.3 from source pages 97–99.
resource: references/source.pdf#page=97
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 97-99
---

# 3.2.3 Integration/self-invoice for the purchase of goods pursuant to art. 17 para.2 of Italian Presidential Decree 633/72 - TD19

Parent: [3.2 METHOD OF PREPARING FILES FOR THE TRANSMISSION OF PASSIVE TRANSACTIONS](3-2-method-of-preparing-files-for-the-transmission-of-passive-transactions.md)

## Source content

Description of the transaction: the T/P that is not resident and without a permanent establishment in the territory of the State issues an invoice for the sale of goods already present in Italy (therefore they are not imports or intra-community purchases) to the T/C resident or established in the territory national, indicating the taxable amount but not the related tax as the transaction seen from the issuer's side is not subject to taxation, is taxable in Italy and the tax is paid by the transferee7.
7 Pursuant to art. 17, fourth paragraph, of Italian Presidential Decree 633/72 the reverse charge does not apply (and the TD19 must not be used) if the transfer of territorially relevant assets has been carried out by the non-resident subject through a permanent establishment in the territory of the State.

The buyer/orderer pursuant to Article 17, second paragraph of Presidential Decree no. 633 of 26 October 1972, must supplement the document received (in the case of intra-EU Sellers/Providers) or issue a self-invoice (in the case of extra-EU Sellers/Providers) to indicate the tax due which must then flow into its liquidation.
In order to fulfill the communication obligations referred to in Article 1, paragraph 3-bis, of Legislative Decree 5 August 2015, n. 127, for operations carried out from 1 July 2022, the buyer/orderer must prepare another document, containing both the data necessary for the integration and the details of the invoice received from the foreign supplier,  and send it via the ES with TD19 document type that will be delivered only to the issuer. The transmission of a type of TD19 document also makes it possible to fulfill the obligation of integration pursuant to Article 17, second paragraph, of Presidential Decree no. 633 of 26 October 1972.
The transmission to the ES of a TD19 document type may be carried out by the buyer/orderer also in the case of issuing a self-invoice for the purchase of goods from the Vatican City State pursuant to Article 17, second paragraph of Presidential Decree no. 633 of 26 October 1972. The TD19 must instead be used in the case of purchase of goods from the Republic of San Marino pursuant to Article 17, second paragraph of Presidential Decree no. 633 of 26 October 1972 in order to supplement the invoice issued by the San Marino supplier in electronic format (cf. Circular no. 26 of 13/07/22).
The TD19 code must also be used in the case of:
- integration/self-invoice pursuant to article 17 paragraph 2 of Italian Presidential Decree 633/72 for purchases from non-established subjects, of goods already present in Italy with introduction in a VAT warehouse (article 50-bis, para. 4, letter c)
- for purchases from non-established subjects of goods (or services on goods) that are inside a VAT warehouse using nature N3.6.
- to communicate data relating to the purchase, by a non-established person, of goods located abroad (not relevant for VAT purposes in Italy) made by an Italian taxable person.
For transactions carried out until 30 June 2022, as an alternative to the transmission of the TD19 via ES, the buyer/orderer can manually integrate the invoice or issue a paper or electronic self-invoice extra ES and is obliged to communicate the data of the transaction received from the foreign supplier, integrated with that of the tax, through the old method of communication of the esterometro.
3.2.3.1 Compilation of the document XML xTD19
• <CedentePrestatore>: data of the foreign transferor indicating the country of residence
of the same8
8 Please note that if the T/P issues an invoice showing the Italian VAT number opened through a tax representative or direct identification pursuant to art. 35-ter of Italian Presidential Decree 633/72. The document issued will have no relevance for VAT purposes (resolution no. 89/E of 25 August 2010). Therefore, if the T/P is non-EU, the T/C must send a TD19 with a self-invoice value indicating the foreign identification of the T/P; if, instead, the T/P is resident in an EU country, the T/C must transmit a TD19 with the value of integration of the invoice issued through the foreign VAT position having relevance for VAT purposes, indicating the foreign identification of the T/P.

• <CessionarioCommittente>: data of the T/C that performs the integration or issues the
self-invoice
- <Data>of the "Dati Generali" section:
- the date of receipt of the invoice issued by the EU supplier or by the supplier resident in the Republic of San Marino (or in any case a date falling within the month of receipt of the invoice itself)
- the date of execution of the transaction with the non-EU supplier or with a supplier resident in the Vatican City State, in the case of issuance of the self-invoice
- For each transaction: fill in the section<DettaglioLinee> with the characteristic data of
each transaction respecting the obligatory nature of the fields which if not fulfilled with result in discarding, indication of the taxable amount present in the invoice sent by the T/P and the related tax calculated by the T/C or of the Nature in case it is not a taxable transaction (for example, for non-taxable persons with use of the Ceiling, N3.5 must be indicated, in the case of purchases from non-established subjects of goods already present in Italy with introduction into a VAT warehouse (article 50-bis, para. 4, letter c)) or for purchases from non-established subjects of goods (or services on goods) that are in a VAT warehouse, Nature N3.6 must be indicated.  In the case of the purchase of goods not relevant for VAT purposes in Italy, Nature N2.2 must be indicated
- <DatiFattureCollegate>: the details of the reference invoice, for example the ESId
attributed to it by the ES
- <Numero>: it is advisable to use ad hoc progressive numbering

## Citation

- [source.pdf, pages 97–99](../references/source.pdf#page=97)
