---
type: Technical Specification Section
title: 3.2 METHOD OF PREPARING FILES FOR THE TRANSMISSION OF PASSIVE TRANSACTIONS
description: Section 3.2 from source pages 94–95.
resource: references/source.pdf#page=94
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 94-95
---

# 3.2 METHOD OF PREPARING FILES FOR THE TRANSMISSION OF PASSIVE TRANSACTIONS

Parent: [3 TRANSACTIONS TO AND FROM SUBJECTS NOT ESTABLISHED IN ITALY - PROCESS RULES](overview.md)

## Source content

The xml file of the invoice, compiled for communication of the data of passive transactions (sales or services received from subjects not established in Italy), must be prepared in such a way that it passes the checks carried out by the ES.
Regarding the fields to be filled in for the purpose of receiving the file, the element <CodiceDestinatario> can be filled with:
- a code relating to a channel accredited to the ES (web services channel or SFTP);
- '0000000', in cases where a PEC address is indicated as the receiving channel and this has been indicated in the PECDestinatario;
- '0000000', not filling in the PECDestinatario field; in this case the file will be delivered to the address that the transferee/customer has registered as the channel for receiving electronic invoices or will be made available in the reserved area of the Invoices and Fees portal.
For example the <CodiceDestinatario> element can be filled with the value that the transferee/customer normally uses to receive electronic invoices.

Communication of the data of the passive transactions must not be carried out if a customs declaration has been issued or an electronic invoice has been received through ES.
The types of documents that can be used are as follows:
TD17 Integration/self-invoice for the purchase of services from abroad
TD18 Integration for the purchase of intra-Community goods
TD19 Integration/self-invoice for the purchase of goods pursuant to art.17 paragraph 2 of Italian Presidential Decree 633/72
The Transferee/Customer transmits the xml file prepared for the communication of data to the Exchange System (ES) by the fifteenth day of the month following that of receipt of the document proving the transaction (in the case of intra-EU transactions) or the execution of the transaction (in case of non-EU transactions).
The rules for compiling the file are shown below.

## Subsections

- [3.2.1 Integration/self-invoice for the purchase of services from abroad - TD17](3-2-1-integration-self-invoice-for-the-purchase-of-services-from-abroad-td17.md)
- [3.2.2 Integration for the purchase of intra-Community goods - TD18](3-2-2-integration-for-the-purchase-of-intra-community-goods-td18.md)
- [3.2.3 Integration/self-invoice for the purchase of goods pursuant to art. 17 para.2 of Italian Presidential Decree 633/72 - TD19](3-2-3-integration-self-invoice-for-the-purchase-of-goods-pursuant-to-art-17-para-2-of-italian-pr.md)
- [3.2.4 PURCHASES FROM SAN MARINO WITH VAT (PAPER INVOICE) – TD28](3-2-4-purchases-from-san-marino-with-vat-paper-invoice-td28.md)

## Citation

- [source.pdf, pages 94–95](../references/source.pdf#page=94)
