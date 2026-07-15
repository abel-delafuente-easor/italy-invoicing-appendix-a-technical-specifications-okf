---
type: Technical Specification Section
title: Document Status
description: Section DOCUMENT STATUS from source pages 5–9.
resource: references/source.pdf#page=5
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 5-9
---

# Document Status

## Source content

Version Date List of changes
1.1
05/06/2018
1. Correction of misprints 2. Explanations of detailed aspects. Among these, it has been
clarified that the name of the invoice files and of the data files may contain identifiers of subjects other than the transmitter 3. Evidence of the size limit for a single invoice file that can
not exceed 5MB - this limit is necessary to ensure easy usability of electronic invoices via  web 4. Evidence of the behavior of the Exchange System when it
fails to deliver a receipt for unavailability of the transmitter channel 5. Specific use instructions for the optional elements enclosed
in the information block <AltriDatiGestionali> when:
- refueling operations are billed and the car license plate of the vehicle supplied is to be reported on the invoice
- transactions already documented by receipt or commercial document are indicated on invoice 6. Appendix 1 has been updated with the indications, for each
error, of whether it can occur for the ordinary invoice, the simplified invoice or both 7. The xsd schemas and table representation of the ordinary
invoice and the simplified invoice have been introduced 1.2
03/10/2018
A new check has been introduced for simplified invoices in order to verify that the total amount does not exceed, for this type of invoice, the limit set by art. 21 bis of DPR 633/72 (100 euros). The corresponding error code is 00460 (page 137) 1.3
10/10/2018
The PEC address for the first transmission of electronic invoices has been explicitly indicated (page 13) 1.4
26/02/2019
The elements that affect the delivery time of invoices to the recipients and of notifications to the senders,  not dependent by ES, have been  indicated  for each channel. A rule to optimize the transmission/receipt by SDIFTP service has been introduced (valid from next  4 8 april) The times and the delivery attempts of the invoices to the recipients, for SDICoop service, and the transmission attempts of the notifications to the senders, for SDICoop service and for PEC, have been detailed 1.4.1
29/03/2019
The changes introduced with version 1.4 will be valid from next 8 april.

The consequences of exceeding the maximum size for SFTP supports have been clarified (pag. 16, 17) The sending of ER has been made explicit The consequences of PEC and WS delivery failure have been made explicit (pag. 18,19) The delivery method of invoice with SdIFTP channel has been made explicit (pag. 21) The time from which  the invoice is considered delivered to SdI has been made explicit. This time is valid for determining the days within which the possible rejection receipt must be sent (pag. 29) In the event of failure to comply with the rule on the control of excessive fragmentation of FTP supports, the notification via e-mail has been eliminated (it was indicated on pag. 16 of version 1.4) 1.4.2
20/05/2019 The check introduced for simplified invoices (error code 00460) has been modified; the max limit of the total amount is increased to 400 euros (page 140) The policy of retry in case of transmission from ES to SDICoop service has been modified: the attempts go from 3 to 4, with an interval of 6 hours from each other (pag. 19) 1.5
01/07/2019 New checks have been introduced for:
- verify the correct use of the addressee code “XXXXXXX” (error code 00313)
- verify the consistency between VAT number and tax code (if both are present) for both the supplier and the buyer (error codes 00320 and 00324)
- verify the proper filling of tax code, for both the supplier and the buyer, when the VAT number identifies a VAT Group (error codes 00321, 00322, 00325 and 00326)
- in case of self invoice, verify that the VAT number of the supplier aren’t ceased more than 5 years (error code 00323)
- verify that PEC indicated into PECDestinatario field doesn’t correspond to a PEC of ES (error code 00330)
(paragraphs modified: 2.1.1  -  2.1.2  -  2.1.4  -  Appendix 1)
1.6
04/05/2020 The XSD of ordinary invoice is changed as below:
- introduced new attribute “SistemaEmittente”
- changed numerosity of occurrences of DatiRitenuta
- changed the type of Importo in ScontoMaggiorazioneType
- changed enumeration of CausalePagamentoType, TipoDocumentoType, TipoRitenutaType, NaturaType and ModalitaPagamentoType
- changed the complex field <DatiBollo> (the field <ImportoBollo> become optional)
- introduced String35LatinExtType
- changed definition of EmailType.
The XSD of simplified invoice is changed as below:

- introduced new attribute “SistemaEmittente”
- introduced the field <BolloVirtuale> and the type BolloVirtualeType
- changed enumeration of NaturaType
- changed definition of EmailType.
The XSD of cross border invoice data is changed as below:
- changed enumeration of NaturaType. The description of error 00420 for invoices is changed. New checks on invoices with error code 00443, 00444, 00445, 00471, 00472, 00473 and 00474 are introduced. The criteria of the checks with error code 00323, 00404 and 00409 on invoices are changed. The description of error 00400 for cross border invoice data is changed. New checks on cross border invoice data with error code 00321, 00325 and 00448 are introduced.
(paragraphs modified: 2.1.2 - 2.1.7  -  2.1.8  -  2.2.9.1 – 2.2.10.1 – 2.2.10.2 – 2..2.12 - 4.2.1.2.2 – 4.2.1.3.2  -  Appendix 1 – Appendix 2 – Appendix 3 – Appendix 4 – Appendix 5)
1.6.1 01/10/2020 The end validity date for the codes N2, N3 and N6 of field Natura is indicated (paragraphs 2.2 and 4.2)
The effective date of the checks with error code 00445 (Appendix 1) and 00448 (Appendix 2) is changed 1.6.2 23/11/2020 Some typos have been corrected. The criteria of the checks with error code 00404 and 00409 are changed: the case SoggettoEmittente = “CC” is cancelled. The use of the code “Z” for CausalePagamento is reintroduced but only for invoices emitted until 31 Dec 2020. 1.6.3 02/07/2020 Some typos have been corrected. The description of the codes N6.2, TD24 and TD25 are changed. New codes for TipoDato are added (INVCONT, NB1, NB2, NB3, N.DOC.COMM). The criteria of the checks on invoice data with error code 00401 and 00460 are changed. The criteria of the check with error code 00404 and 00409 for TD16, TD17, TD18, TD19, TD20, TD22, TD23 are changed 1.6.3 02/07/2020 Some typos have been corrected. The description of the codes N6.2, TD24 and TD25 are changed. New codes for TipoDato are added (INVCONT, NB1, NB2, NB3, N.DOC.COMM). The criteria of the checks on invoice data with error code 00401 and 00460 are changed. The criteria of the check with error code 00404 and 00409 for TD16, TD17, TD18, TD19, TD20, TD22, TD23 are changed

1.6.4 01/01/2022 New codes have been introduced for the AltriDatiGestionali block for non-taxable transactions against a habitual exporter. The new check code 00475 has been introduced on invoices. The 00313 control for simplified invoices has been updated. 1.7 01/07/2022 Technical specifications are updated in order to be compliant with the new methods of communicating transactions to and from subjects not established in Italy from 1 July 2022, through the use of the ordinary electronic invoicing trace and elimination of indications for sending data on cross-border transactions (Esterometro) using the invoice data layout. 1.7.1 01/10/2022 The XSD scheme of the ordinary invoice has changed for the introduction of a new type of document (TD28) to communicate purchase transactions of goods from San Marino for which paper invoices have been received with the indication of VAT. The check policy for error 00471 for document types TD01, TD02,TD03,TD06,TD24,TD25 and TD28 (ordinary invoice) and TD07 (simplified invoice) has changed. The check policy for error 00472 for TD27 document types has changed. N7 nature description has been updated. New codes have been introduced for AltriDatiGestionali block to report on the invoice the information about the regularization of the debit tax with payment through the F24 payment model and to report on the invoice the reference to the correct tax period of the transaction in the case of transactions of extraction of goods from VAT deposit. New check has been introduced on the invoice with code 00476. Description of error codes 00401, 00430, 00473, 00475 has been updated. Some typos have been corrected in chapter 3 1.8 12/12/2023 New codes have been introduced for the AltriDatiGestionali block for agricultural producers under the special regime New check has been introduced to reject invoices with invalidated declaration of intent 00477 The indications for the use of the TD28 for operations to and from subjects not established in Italy have been updated The description of IdPaese has been integrated in the supplier (CedentePrestatore) DatiAnagrafici 1.9 31/01/2025 The XSD scheme of the ordinary invoice has changed for the introduction of new document type TD29 for the communication to the Revenue Agency of omitted or irregular invoicing The XSD scheme of the ordinary and simplified invoice has changed for the introduction of the new cross-border VAT exemption regime RF20 (EU Directive 2020/285) The description of the TD20 document type has changed The value codes for diesel or fuel sales invoices have changed, in accordance with the new coding provided by ADM (the customs and monopolies agency) in the TA13 table (Energy products table) The description of error codes 00471, 00473 and 00475 has changed The verification criterion for error codes 00404 and 00409 has been modified

Control code 00460 has been modified for the removal of the 400 euros limit on total amount of the simplified invoice in case the Seller/Provider issues invoices in a flat rate regime (article 1, c. 54-89, L. 190/2014) or in a cross-border VAT exemption regime (EU Directive 2020/285). 1.9.1 31/03/2026 Introduced a new check on the invoice with code 00327 Update of WS and SFTP channel accreditation procedures Introduced new coding for the AltriDatiGestionali block for income invoiced exemptly by sports workers Updated the maximum number of available recipient codes

## Citation

- [source.pdf, pages 5–9](references/source.pdf#page=5)
