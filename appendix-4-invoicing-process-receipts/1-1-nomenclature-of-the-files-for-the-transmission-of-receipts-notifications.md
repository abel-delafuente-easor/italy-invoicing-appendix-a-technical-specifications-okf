---
type: Technical Specification Section
title: 1.1 NOMENCLATURE OF THE FILES FOR THE TRANSMISSION OF RECEIPTS/NOTIFICATIONS
description: Section 1.1 from source pages 165–165.
resource: references/source.pdf#page=165
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 165-165
---

# 1.1 NOMENCLATURE OF THE FILES FOR THE TRANSMISSION OF RECEIPTS/NOTIFICATIONS

Parent: [1 DESCRIPTION AND RULES FOR COMPLETION](1-description-and-rules-for-completion.md)

## Source content

Name of the file received with
Message type Sequential unique code
no extension
The name of the files for the transmission of receipts/notifications must comply with the following general nomenclature:
The Name of the invoice file received with no extension must comply with the rules defined in paragraph 1.2.2. If the filename is not compliant and its length is more than 36 characters the name will be truncated and the characters after the 36th will not be present in the rejection notice. The Message type can have the following values:
Value Description RC Delivery receipt NS Rejection receipt MC Failed delivery receipt MT Metadata notice
The sequential unique code must be an alphanumeric string with a maximum length of 3 characters, with permitted values [a-z], [A-Z], [0-9] that uniquely identify each notice/receipt relative to the file sent. The character used to separate the elements making up the file name is the underscore (“_”), code ASCII 95, and the extension is always “.xml”. If the ES has received a compressed file, as specified in paragraph 1.2.2, sub- para. b), above (e.g.: ITAAABBB99T99X999W_00001.zip) and it is not possible to access its contents because it is “corrupted”, the file with which the SE sends the rejection notice to the transmitting entity will have the following file name: ITAAABBB99T99X999W_00001_NS_001.xml

## Subsections

- [1.1.1 Delivery receipt for file sent to addressee](1-1-1-delivery-receipt-for-file-sent-to-addressee.md)
- [1.1.2 Rejection receipt](1-1-2-rejection-receipt.md)
- [1.1.3 Failed delivery receipt](1-1-3-failed-delivery-receipt.md)
- [1.1.4 Metadata of the invoice file sent to the addressee](1-1-4-metadata-of-the-invoice-file-sent-to-the-addressee.md)

## Citation

- [source.pdf, pages 165–165](../references/source.pdf#page=165)
