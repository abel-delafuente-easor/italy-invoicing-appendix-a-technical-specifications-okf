---
type: Technical Specification Section
title: 1 TYPES OF CHECK AND CHECKING PROCEDURES
description: Section 1 from source pages 101–114.
resource: references/source.pdf#page=101
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 101-114
---

# 1 TYPES OF CHECK AND CHECKING PROCEDURES

Parent: [APPENDIX 1: LIST OF ERROR CODES - ORDINARY AND SEMPLIFIED INVOICE](overview.md)

## Source content

The types of checks performed are aimed at verifying:
- the name and the unique nature of the file transmitted;
- file size;
- intact nature of the document, if signed with technologies listed at paragraph 1.2.1;
- authenticity of the signature certificate, when it’s existing;
- compliance with the invoice data format;
- coherence and validity of the invoice data content;
- uniqueness of the invoice;
- deliverability of the invoice.
The name and the unique nature of the file transmitted
The check is performed in order to intercept and prevent the sending of a file already transmitted; through a check on the name of the file received, the ES verifies that the file name complies with the previous paragraph 1.2.2 and that a file with the same name has not already been sent (every file sent to the Exchange System must have a file name different from any other file previously sent); if the check is unsuccessful (file name already present in the ES or non-compliant file name) the file is rejected with the following reasons:
- Code: 00001
Description: Invalid file name
(it applies both ordinary and simplified invoices)
- Code: 00002
Description: Duplicate file name
(it applies both ordinary and simplified invoices)

File size
The check is performed in order to ensure that the received file don’t exceed max size allowed.
- Code: 00003
Description: File size exceeds the allowed one
(it applies both ordinary and simplified invoices)
Intact nature of the document, if signed
In the case of signed file, the check is performed in order to ensure that the received document has not been modified after signature; through a check on the signature, the ES checks the integrity of the document; if the received document doesn’t match with the signed file, the document is rejected with the following reasons:
- Code: 00102
Description: Not intact file (not valid signature)
(it applies both ordinary and simplified invoices)
Authenticity of the signature certificate
In the case of signed file, the check is performed in order to ensure the authenticity of the signature certificate used; through the use of the informations made available by “Certification Authorities”, the ES checks the validity of signature certificate: it must not be expired, revoked or suspended; in case of invalid signature certificate, the document is rejected with the following reasons:
- Code: 00100
Description: Expired signature certificate
(it applies both ordinary and simplified invoices)
- Code: 00101
Description: Revoked signature certificate
(it applies both ordinary and simplified invoices)

- Code: 00104
Description: Not reliable CA (Certification Authority)
(it applies both ordinary and simplified invoices)
- Code: 00107
Description: Invalid signature certificate
(it applies both ordinary and simplified invoices)
Compliance with the invoice data format
The check is performed in order to ensure that the content of the document is represented according to the rules defined in the technical specifications; if it results a not respect of the rules, the document il rejected with the following reasons:
- Code: 00103
Description: The digital signature affixed hasn’t the time reference (if the file is signed with qualified electronic signature)
(it applies both ordinary and simplified invoices)
- Code: 00105
Description: The time reference of the digital signature is not coherent (if the file is signed with qualified electronic signature)
(it applies both ordinary and simplified invoices)
- Code: 00106
Description: Empty or corrupt file/compressed file
(it applies both ordinary and simplified invoices)
- Code: 00200
Description: File not compliance with format (in the description of the message there is the punctual indication of the error)
(it applies both ordinary and simplified invoices)
- Code: 00201

Description: There are more than 50 format errors (in this case the errors after the fiftieth aren’t present in the rejection receipt)
(it applies both ordinary and simplified invoices)
Coherence of the invoice data content
The check is performed to ensure the coherence of the invoice data content, according to the technical specifications; if it results a not respect of the rules, the document il rejected with the following reasons:
- Code: 00400
Description in case of ordinary invoices: 2.2.1.14 <Natura> not filled while 2.2.1.12 <AliquotaIVA> equal zero
Description in case of semplified invoices: 2.2.4 <Natura> not filled while 2.2.3.2 <Aliquota> equal zero
(if the value of IVA rate is equal zero, the nature of transaction must be mandatorily indicated, because it must be justified the not taxable operation)
- Code: 00401
Description in case of ordinary invoices: 2.2.1.14 <Natura> filled while 2.2.1.12 <AliquotaIVA> different from zero
Description in case of simplified invoices: 2.2.4 <Natura> filled while 2.2.3.2 <Aliquota> different from zero
(if the IVA rate is not equal zero, the transaction is taxable and then it isn’t allowed the presence of element <Natura> except when the DocumentType element takes a value of TD16)
- Code: 00403
Description: 2.1.1.3 <Data> after the date of receipt (the invoice date cannot be later than the date on which it’s received by the ES)
(it applies both ordinary and simplified invoices)
- Code: 00411
Description: 2.1.1.5 <DatiRitenuta> not filled while at least one block 2.2.1 <DettaglioLinee> has 2.2.1.13 <Ritenuta> equal ‘SI’ (if it exists an invoice line subject to withholding tax, the block <DatiRitenuta> must be present)

(it only applies to ordinary invoices)
- Code: 00413
Description: 2.1.1.7.7 <Natura> not filled while 2.1.1.7.5 <AliquotaIVA> equal zero (if the value of IVA rate is equal zero, the nature of pension fund contribution must be mandatorily indicated, because it must be justified the not taxable contribution)
(it only applies to ordinary invoices)
- Code: 00414
Description: 2.1.1.7.7 <Natura> filled while 2.1.1.7.5 <AliquotaIVA> different from zero (if the IVA rate is not equal zero, the pension fund contribution is taxable and then it isn’t allowed the presence of element <Natura>)
(it only applies to ordinary invoices)
- Code: 00415
Description: 2.1.1.5 <DatiRitenuta> not filled while 2.1.1.7.6 <Ritenuta> equal ‘SI’ (if exists a pension fund contribution subject to withholding tax, the block <DatiRitenuta> must be present)
(it only applies to ordinary invoices)
- Code: 00417
Description in case of ordinary invoices: 1.4.1.1 <IdFiscaleIVA> and 1.4.1.2 <CodiceFiscale> not filled
Descriziption in case of simplified invoices: 1.3.1.1 <IdFiscaleIVA> and 1.3.1.2 <CodiceFiscale> not filled
(it must be filled at least one between VAT number and tax code of buyer/orderer)
- Code: 00418
Description in case of ordinary invoices: 2.1.1.3 <Data> before 2.1.6.3 <Data>
Description in case of simplified invoices: 2.1.1.3 <Data> before 2.1.2.2 <DataFR>
(the invoice date cannot be precedent to date of related document)
- Code: 00419

Description: 2.2.2 <DatiRiepilogo> not filled for at least a value of 2.1.1.7.5 <AliquotaIVA> or 2.2.1.12 <AliquotaIVA> (for every IVA rate indicated it must exist corresponding block <DatiRiepilogo>)
(it only applies to ordinary invoices)
- Code: 00420
Description: 2.2.2.2 <Natura> filled with a type N6 value while 2.2.2.7 <EsigibilitaIVA> equal S (split payment) (the split payment regime is not compatible with reverse charge regime)
(it only applies to ordinary invoices)
- Code: 00421
Description: 2.2.2.6 <Imposta> not calculated according to the rules defined in the technical specifications (the value of <Imposta> element must match the result of the following operation:
( AliquotaIVA   *   ImponibileImporto )   ∕  100 )
The result must be rounded to the second decimal place, by default if the third decimal place is less than 5, for excess if it is equal or greater than 5; the ±1 eurocent tolerance it’s allowed)
(it only applies to ordinary invoices)
- Code: 00422
Description: 2.2.2.5 <ImponibileImporto> not calculated according to the rules defined in the technical specifications (for any distinct value of IVA rate, the value of <ImponibileImporto> element must match the result of following operation:
t
n m
Σ PrezzoTotale[y] +  Σ ImportoContributoCassa[x] + Σ Arrotondamento[z]
y=1
x=1 z=1
where n is the number of the detail rows with the same VAT rate, m is the number of blocks <DatiCassaPrevidenziale> with the same VAT rate, t is the number of blocks <DatiRiepilogo> with the same VAT rate; the ±1 eurocent tolerance is allowed)
(it only applies to ordinary invoices)
- Code: 00423

Description: 2.2.1.11 <PrezzoTotale> not calculated according to the rules defined in the technical specifications (the value of <PrezzoTotale> element must match the result of the following operation:
(PrezzoUnitario ± ScontoMaggiorazione) * Quantita
the ±1 eurocent tolerance is allowed)
(it only applies to ordinary invoices)
- Code: 00424
Description in case of ordinary invoices: 2.2.1.12 <AliquotaIVA> or 2.2.2.1 <AliquotaIVA> or 2.1.1.7.5 <AliquotaIVA> not expressed in percentage terms
Description in case of simplified invoices: 2.2.3.2 <Aliquota> not expressed in percentage terms
(the VAT rate must be always expressed in percentage terms; for example, a VAT rate 10% must be expressed as 10.00 and not as 0.10)
- Code: 00425
Description: 2.1.1.4 <Numero> not containing numeric characters (the invoice number must contain at least one numeric character)
(it applies both ordinary and simplified invoices)
- Code: 00427
Description: 1.1.4 <CodiceDestinatario> is of 7 characters while 1.1.3 <FormatoTrasmissione> is FPA12 or 1.1.4 <CodiceDestinatario> is of 6 characters while 1.1.3 <FormatoTrasmissione> is FPR12
(it only applies to ordinary invoices)
- Code: 00428
Description: 1.1.3 <FormatoTrasmissione> not consistent with VERSION attribute
(it applies both ordinary and simplified invoices)
- Code: 00429

Description: 2.2.2.2 <Natura> not filled while 2.2.2.1 <AliquotaIVA> equal zero (if the block <DatiRiepilogo> contains a VAT rate equal zero, you must fill the <Natura> element)
(it only applies to ordinary invoices)
- Code: 00430
Description: 2.2.2.2 <Natura> filled while 2.2.2.1 <AliquotaIVA> different from zero (a VAT rate different from zero qualifies the summary data as data referred to taxable transaction; therefore the <Natura> elementi is not allowed except when the DocumentType element takes a value of TD16)
(it only applies to ordinary invoices)
- Code: 00437
Description: 2.1.1.8.2 <Percentuale> and 2.1.1.8.3 <Importo> not filled while 2.1.1.8.1 <Tipo> filled (the filling of <Tipo> element in the block <ScontoMaggiorazione> makes the filling of at least one between <Percentuale> and <Importo> elements mandatory)
(it only applies to ordinary invoices)
- Code: 00438
Description: 2.2.1.10.2 <Percentuale> and 2.2.1.10.3 <Importo> not filled while 2.2.1.10.1 <Tipo> filled (the filling of <Tipo> element in the block <ScontoMaggiorazione> makes the filling of at least one between <Percentuale> and <Importo> elements mandatory)
(it only applies to ordinary invoices)
- Code: 00443
Description: the values indicated in the fields  2.2.1.12 <AliquotaIVA> or 2.1.1.7.5 <AliquotaIVA> don’t correspond to those of field 2.2.2.1 <AliquotaIVA> (all VAT rate values in the detail lines of an invoice or in the pension fund data must also be present in the summary data)
(it only applies to ordinary invoices)
- Code: 00444
Description: the values indicated in the fields  2.2.1.14 <Natura> or 2.1.1.7.7 <Natura> don’t correspond to those of field 2.2.2.2 <Natura> (all tha values of the transaction nature in the detail lines of an invoice or in the pension fund data must also be present in the summary data)

(it only applies to ordinary invoices)
- Code: 00445 (check in force from 1 January 2021)
Description in case of ordinary invoices: the generic value N2, N3 or N6 is no longer permitted as nature code of the transaction
Description in case of simplified invoices: the generic value N2 or N3 is no longer permitted as nature code of the transaction (from 1 January 2021 it’s no longer permitted to use the 'father' nature codes but only the detailed codes, where applicable; in particular, for ordinary invoices the codes N2, N3 and N6 can no longer be used, and for simplified invoices the codes N2 and N3 can no longer be used)
- Code: 00460
Description: Total amount exceeding the limit established for simplified invoices pursuant to Presidential Decree 633/72, article 21 bis (in simplified invoices the value of the <Importo> element, or the sum of the values of this element if present several times, cannot exceed the limit of 400 euros, except in the case in which the invoice is issued under the flat-rate regime (RF19 - Flat-rate regime (art. 1, c. 54-89, L. 190/2014)) or under the cross-border VAT exemption regime 121 (RF20 - Cross-border VAT exemption regime (EU Directive 2020/285)), and except in the case in which an already issued invoice is being modified and therefore the <DatiFatturaRettificata> block is entered) (applies only to simplified invoices)
- Code: 00471
Description: for the value indicated in the field  2.1.1.1 <TipoDocumento> the transferor/provider cannot be equal to the transferee/purchaser (if the document type is equal to values TD01, TD02, TD03,TD06, TD16, TD17, TD18,TD19,TD20, TD24, TD25,TD28 and TD29 – ordinary invoices – and TD07 for simplified invoices it isn’t allowed the presence of the same subject as supplier and customer)
(it only applies to ordinary invoices)
- Code: 00472
Description: for the value indicated in the field  2.1.1.1 <TipoDocumento> the transferor/provider must be equal to the transferee/purchaser (if the document type is equal to values TD21 and TD27 it isn’t allowed the presence of  a supplier different from the customer)
(it only applies to ordinary invoices)
- Code: 00473

Description: for the value indicated in element 2.1.1.1 <TipoDocumento> the value present in element 1.2.1.1.1 <IdPaese> is not permitted (values TD17, TD18, TD19 and TD28 of the document type do not allow the indication of an Italian seller on the invoice. The value TD29 of the document type does not allow the indication of a value other than "IT" in the element 1.2.1.1.1 <IdPaese>. In the cases of TD17 and TD19, the indication of the value 'OO' in element 1.2.1.1.1 <IdPaese> is permitted for operations carried out by entities resident in Livigno and Campione d'Italia.
(applies only to ordinary invoices)
Code: 00474
Description: for the value indicated in the field  2.1.1.1 <TipoDocumento> the field 2.2.1.12 <AliquotaIVA> cannot be equal to zero (if the document type is ‘self invoicing for splaphoning’ all the invoice lines must contain a VAT rate not equal to zero)
(it only applies to ordinary invoices)
- Code: 00475
Description: for the value indicated in the field  2.1.1.1 <TipoDocumento> the element 1.4.1.1 <IdFiscaleIVA> for the transferee/purchaser must be filled (document types TD16, TD17, TD18, TD19, TD20, TD22, TD23, TD28 and TD29 require the transferee/purchaser VAT code)
(it only applies to ordinary invoices)
- Code: 00476
Description in the case of ordinary invoices: elements 1.2.1.1.1 <IdPaese> and 1.4.1.1.1 <IdPaese> cannot both be valued with code other than IT.
Description in the case of simplified invoices: elements 1.2.1.1 <IdPaese> and 1.3.1.1.1 <IdPaese> cannot both be valued with code other than IT
(an invoice bearing at the same time in the country field of the tax identification number of the transferor / supplier and the transferee / customer a value other than IT is not allowed)
- Code: 00477
Description: invoice bearing the title of non-taxability for VAT purposes pursuant to art. 8, paragraph 1, letter. c) Presidential Decree 26 October 1972, n. 633, with invalidated Declaration of Intent

Validity of the invoice data content
The check is performed to ascertain the presence and validity of necessary data for correct delivery of the document and to prevent situations of wrong and/or not processable data; in particular it’s checked:
- the existence of addressee code, if it’s different from the default value (“0000000”) and if the buyer/orderer’s VAT number is not registered according to the modalities described at paragraph 1.5.1.2
- the validity of tax codes and VAT numbers of transmitter, seller/provider, buyer/orderer, tax representative, by a check of existence in Tax Register; this check isn’t performed on tax identifications assigned by foreign authorities
- the consistency between VAT number and tax code for both the supplier and the buyer whern if both are present and/or in cases of VAT group.
If at least one of these checks fails, the document is discarded with the following reasons:
- Code: 00300
Description: 1.1.1.2 <IdCodice> noy valid
(it applies both ordinary and simplified invoices)
- Code: 00301
Description in case of ordinary invoices: 1.2.1.1.2 <IdCodice> not valid
Description in case of simplified invoices: 1.2.1.2 <IdCodice> not valid
- Code: 00303
Description in case of ordinary invoices: 1.3.1.1.2 <IdCodice> or 1.4.4.1.2 <IdCodice> not valid
Description in case of simplified invoices: 1.2.8.1.2 <IdCodice> or 1.3.2.6.1.2 <IdCodice> not valid
- Code: 00305
Description in case of ordinary invoices: 1.4.1.1.2 <IdCodice> not valid
Description in case of simplified invoices: 1.3.1.1.2 <IdCodice> not valid
- Code: 00306
Description in case of ordinary invoices: 1.4.1.2 <CodiceFiscale> not valid
Description in case of simplified invoices: 1.3.1.2 <CodiceFiscale> not valid

(this check is only performed when the 1.4.1.1.2 <IdCodice> element for ordinary invoices and 1.3.1.1.2 <IdCodice> element for simplified invoices aren’t filled)
- Code: 00311
Description: 1.1.4 <CodiceDestinatario> not valid
(it applies both ordinary and simplified invoices)
- Code: 00312
Description: 1.1.4 <CodiceDestinatario> not active
(it applies both ordinary and simplified invoices)
- Code: 00313
Description in case of ordinary invoice: Element 1.1.4 <CodiceDestinatario> can be valued with “XXXXXXX” to communicate invoice data issued exclusively to non-residents (1.4.1.1 <IdFiscaleIVA> must be valued and 1.4.1.1.1 <IdPaese> must be different from “IT”)
- Code: 00320
Description in case of ordinary invoice: 1.2.1.1 <IdFiscaleIVA> and 1.2.1.2 <CodiceFiscale> not coherent
Description in case of simplified invoice: 1.2.1 <IdFiscaleIVA> and 1.2.2 <CodiceFiscale> not coherent
- Code: 00321
Description in case of ordinary invoice: 1.2.1.2 <CodiceFiscale> of a person not participating in the VAT group
Description in case of simplified invoice: 1.2.2 <CodiceFiscale> of a person not participating in the VAT group
- Code: 00322
Description in case of ordinary invoice: 1.2.1.2 <CodiceFiscale> not present in the presence of 1.2.1.1 <IdFiscaleIVA> of VAT group
Description in case of simplified invoice: 1.2.2 <CodiceFiscale> not present in the presence of 1.2.1 <IdFiscaleIVA> of VAT group
- Code: 00323

Description in case of ordinary invoice: 1.2.1.1.2 <IdCodice> corresponding to a VAT number ceased more than 5 years ago
(it only applies to ordinary invoices)
- Code: 00324
Description in case of ordinary invoice: 1.4.1.1 <IdFiscaleIVA> and 1.4.1.2 <CodiceFiscale> not coherent
Description in case of simplified invoice: 1.3.1.1 <IdFiscaleIVA> and 1.3.1.2 <CodiceFiscale> not coherent
- Code: 00325
Description in case of ordinary invoice: 1.4.1.2 <CodiceFiscale> of a person not participating in the VAT group
Description in case of simplified invoice: 1.3.1.2 <CodiceFiscale> of a person not participating in the VAT group
- Code: 00326
Description in case of ordinary invoice: 1.4.1.2 <CodiceFiscale> not present in the presence of 1.4.1.1 <IdFiscaleIVA> of VAT group
Description in case of simplified invoice: 1.3.1.2 <CodiceFiscale> not present in the presence of 1.3.1.1 <IdFiscaleIVA> of VAT group
- Code: 00327 Description in the case of ordinary invoices: 1.4.1.2 <Tax Code> of a VAT group not referred to a participant, in the absence of <VAT Tax ID> of a VAT group Description in the case of simplified invoices: 1.3.1.2 <Tax Code> of a VAT group not referred to a participant, in the absence of a VAT group <VAT> (The difference occurs if, in the absence of VAT of the transferee/principal, the CF is valued with that of a VAT group and not of one of its subsidiaries. The CF must be valued with the CF of the company participating in the VAT group).
- Code: 00330 Description in case of ordinary invoice: 1.1.6 <PECDestinatario> containing a not allowed value
Description in case of simplified invoice: 1.1.5 <PECDestinatario> containing a not allowed value
Uniqueness of invoice

The check is performed to intercept and prevent the transmission of an invoice already transmitted and processed; if data relating to:
- seller/provider identification
- year of invoice date
- invoice number
are the same of another invoice previously transmitted and not discarded, the document  is rejected with the following reasons:
- Code: 00404 Description: Duplicate invoice (it applies both ordinary and simplified invoices)
- Code: 00409 Description: Duplicate invoice in the lot (it applies both ordinary and simplified invoices)
If the transmitted document is a credit note (TipoDocumento = TD04 for ordinary invoices or TD08 for simplified invoices), the check also considers of document type; therefore the presence of two documents with the same seller/provider, year and number is allowed only if one of them is TD04 for ordinary invoices or TD08 for simplified invoices. Only for ordinary invoices issued according to art. 73 DPR 633/72 and with the <Art73> element equal ‘SI’, the check is performed appliing the precedent rules, considering not only the year of the invoice date, but the full invoice date. Only for ordinary invoices, in the case of invoices issued with TipoDocumento element TD16, TD17, TD18, TD19, TD20, TD22, TD23, TD28 and TD29 the check for uniqueness of the document is carried out on the subject who in the invoice is indicated as the Assignee/Purchaser, the subject who can have effective control over the numbering. If the transmitted file is a lot of invoices (art. 1, comma 3, DLGS 20 february 2004 n. 52), all the checks described in this paragraph involve the acceptance or the rejection of the total file. Otherwise, if the transmitted file is a compressed file (rif. paragraph 1.2.2 lett. b), the checks refer to every contained file.

## Citation

- [source.pdf, pages 101–114](../references/source.pdf#page=101)
