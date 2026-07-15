---
type: Technical Specification Section
title: 3.2.4 PURCHASES FROM SAN MARINO WITH VAT (PAPER INVOICE) – TD28
description: Section 3.2.4 from source pages 99–100.
resource: references/source.pdf#page=99
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 99-100
---

# 3.2.4 PURCHASES FROM SAN MARINO WITH VAT (PAPER INVOICE) – TD28

Parent: [3.2 METHOD OF PREPARING FILES FOR THE TRANSMISSION OF PASSIVE TRANSACTIONS](3-2-method-of-preparing-files-for-the-transmission-of-passive-transactions.md)

## Source content

Description of the transaction: the VAT taxable person resident or established in Italy who receives a paper invoice9 with tax debit from a person residing in the Republic of San Marino, must prepare a document with Document Type TD28 and send it through SdI to comply with the communication obligation referred to in Article 1, paragraph 3-bis, of Legislative Decree 5 August 2015,  No 127.In the presence of a paper invoice issued by a supplier of San Marino with charge of the tax, the TD28 document must be used and not the TD19 which, instead, must be used for the fulfillment of the tax pursuant to Article 17, second paragraph of Presidential Decree 26 October 1972, n. 633, in the event that the invoice received from the San Marino operator (electronic or paper) is without charge of the tax.
The TD28 type of document can also be used to fulfill the communication obligation referred to in article 1, paragraph 3-bis, of legislative decree 5 August 2015, n. 127 in the case referred to in article 6, paragraph 9-bis. 1, of Legislative
9 Starting from 1 July 2022, in application of the provisions of the Ministerial Decree of 21 June 2021, in exchanges with the Republic of San Marino invoices will be only electronic, except in the case of exemption. In fact, the Delegated Decree no. 147 of 5 August 2021 of the Republic of San Marino establishes that: "Economic operators established or identified in the territory of the Republic of San Marino who have declared revenues in the previous calendar year for an amount of less than € 100,000.00 (one hundred thousand / 00) are excluded from the obligation to issue the electronic invoices referred to in paragraph 3. They can still decide for the issuance of electronic invoices by presenting a specific option”

Decree no. 471/97 in which the buyer/orderer, instead of paying the tax with the reverse charge regime, receives a paper invoice with the charge of the reverse tax from the non-established supplier, even if identified in Italy.
3.2.4.1 Compiling the TD28 XML Document in the case of purchases from San
Marino with VAT (paper invoice)
- <CedentePrestatore>: data of the seller/provider resident in the Republic of San Marino issuing the paper invoice with tax charge.
• <CessionarioCommittente>: data of the Italian buyer/orderer.
- <Data> of the "Date Generali" section: the date of execution of the operation indicated in the paper invoice issued by the San Marino seller/provider .
- <Numero>: it is advisable to use a progressive numbering chosen by the sender (for example the protocol of the purchase register).
- <DatiFattureCollegate>: number and date of the original paper invoice issued by the San Marino supplier.
• Indication of taxable amount and tax, as indicated in the paper invoice received.
3.2.4.2 Compilation of the TD28 XML document in the hypothesis of the art. 6,
paragraph 9-bis. 1, of Legislative Decree no. 471/97 with a non-resident supplier identified in Italy
- <CedentePrestatore>: data of the foreign seller/provider that issued the invoice with the tax charged via the VAT position opened in Italy (the data must refer to the foreign entity and not to the Italian VAT position).
- <CessionarioCommittente>: data of the Italian buyer/orderer.
- <Data> of the "Date Generali" section: the date of execution of the operation indicated in the paper invoice issued by the seller/provider not established/identified in Italy  .
• <Numero>: it is advisable to use a progressive numbering chosen by the sender
- <DatiFattureCollegate>: number and date of the original paper invoice by the seller/provider not established/identified in Italy
• Indication of taxable amount and tax, as indicated in the paper invoice received.

## Citation

- [source.pdf, pages 99–100](../references/source.pdf#page=99)
