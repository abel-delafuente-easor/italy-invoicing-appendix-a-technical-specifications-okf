---
type: Technical Specification Section
title: 1.2.1 Electronic signature formats and time reference
description: Section 1.2.1 from source pages 11–12.
resource: references/source.pdf#page=11
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 11-12
---

# 1.2.1 Electronic signature formats and time reference

Parent: [1.2 PROCEDURE FOR ISSUING ELECTRONIC INVOICES](1-2-procedure-for-issuing-electronic-invoices.md)

## Source content

ES manages both electronic invoices without an electronic signature and electronic invoices to which an electronic signature is affixed.
If you choose to affix the electronic signature, ES verifies that the electronic invoices are:
- digitally signed with a qualified electronic signature certificate issued by an accredited certifier, present in the public list of certifiers managed by the Agency for Digital Italy as governed by art. 29, paragraph 1, of Legislative Decree no. 82 of 7 March 2005 and subsequent amendments. The formats allowed for signing the invoice electronically are the following:
o CAdES Baseline B (CMS Advanced Electronic Signatures),
hereinafter CAdES, as required by the current European legislation on advanced electronic signatures; o XAdES Baseline B (XML Advanced Electronic Signatures),
hereinafter XAdES, as required by the current European legislation on advanced electronic signatures;
- signed in CAdES format with an electronic signature certificate issued by the Revenue Agency. The certificate is issued to users of the Entratel Service and used on their own systems or on their PC through Telematic Desktop or Entratel Multifile. It should be noted that the Revenue Agency is not a qualified Certification Authority and that, therefore, the verification of an electronic signature based on the public signature and encryption keys issued by the Revenue Agency would highlight that the CA is not reliable. It is therefore appropriate that those who affix this type of electronic signature to the invoices they issue

make their customers aware of this circumstance and of the fact that the verification of this type of signature can
be done only using the verification service of the Revenue Agency (https://telematici.agenziaentrate.gov.it/Abilitazione/IVerificaFile.jsp).
Within the XML signature format, the only accepted mode is the "enveloped" one.
As a time reference for checking the signature, ES means the enhancement of the "signing time" attribute which must be present in the electronic signature affixed to the document and cannot be subsequent to the moment of receipt.
The failure of this verification determines the rejection of file1.

## Citation

- [source.pdf, pages 11–12](../references/source.pdf#page=11)
