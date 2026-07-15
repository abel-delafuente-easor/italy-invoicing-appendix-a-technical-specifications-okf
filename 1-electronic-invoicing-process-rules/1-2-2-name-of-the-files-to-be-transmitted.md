---
type: Technical Specification Section
title: 1.2.2 Name of the files to be transmitted
description: Section 1.2.2 from source pages 12–13.
resource: references/source.pdf#page=12
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 12-13
---

# 1.2.2 Name of the files to be transmitted

Parent: [1.2 PROCEDURE FOR ISSUING ELECTRONIC INVOICES](1-2-procedure-for-issuing-electronic-invoices.md)

## Source content

Electronic invoices can be transmitted to the ES as detailed below:
a) a file in xml format that complies with the rules detailed in paragraph 2 Electronic
invoicing – Invoice format;
b) several files, compliant with the rules detailed in point a) above, contained in a
compressed file; the accepted compressed format is ZIP format.
In case a), the system checks that the file name complies with the following syntax:
unique identification of the
sequential unique file code country
code
transmitting entity
where:
- the country code shall be indicated following standard ISO 3166-1 alpha-2 code;
- the unique transmitter entity identifier, whether for a natural person or a legal entity, is represented by their tax identification code (tax code in the case of a transmitter entity resident in Italy, identity code in use in the country of residence in the case of a transmitter entity resident outside Italy). The length of this identifier is:
o 11 characters (minimum) and 16 characters (maximum) in the case in which the country code is IT;
1 Error codes: 00100 (Expired Signing Certificate), 00101 (Revoked Signing Certificate), 00104 (Untrusted Certification Authority), 00107 (Invalid Certificate), 00103 (Affixed Digital Signature Lacks Time Reference), 00105 (Affixed Signature Time Reference Is Inconsistent)

o 2 characters (minimum) and 28 characters (maximum) in all other cases;
the identifier used as the file name is not subject to checks on its validity, existence or consistency with the data contained in the invoice.
- the sequential unique file code consists of an alphanumeric string, maximum length 5 characters, with permitted values from [a=z], [A-Z] and [0-9].
The sequential unique file code has the sole purpose of differentiating the name of the files sent to Exchange System by the same subject. They do necessarily need to be strictly sequential and may also use different numbering styles.
If the file is signed electronically (as specified in paragraph 1.2.1 above), on the basis of the electronic signature format adopted, the file extension becomes “.xml” (for XAdES signatures) or “.xml.p7m” (for CAdES signatures).
The separator for the second and third element of the file name is the underscore character (“_”), ASCII code 95.
E.g.:  ITAAABBB99T99X999W_00001.xml
IT99999999999_00002.xml.p7m
In case b), the file name must follow the same syntax; in this case the only accepted extension is .zip.
If using an electronic signature, it is not the compressed (.zip) file that must be digitally signed, but each individual file contained therein.
E.g.:  ITAAABBB99T99X999W_00001. zip
which contains, by way of example:
ITAAABBB99T99X999W_00002.xml
ITAAABBB99T99X999W_00003.xml
ITAAABBB99T99X999W_00004.xml.p7m
The file name, expressed according to the described rules, is kept when the file is forwarded to the receiving subject. If a file of the type specified in case b) (compressed file) is sent to the ES, the ES sends the receiving entity the file or files contained therein, not the compressed file.
Files sent to the ES with a name which does not comply with the rules detailed above, or is the same as the name of a file sent previously, will be rejected2.
2 Error codes: 00001 (invalid file name), 00002 (duplicate file name)

## Citation

- [source.pdf, pages 12–13](../references/source.pdf#page=12)
