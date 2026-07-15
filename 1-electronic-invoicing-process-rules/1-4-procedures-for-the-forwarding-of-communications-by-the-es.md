---
type: Technical Specification Section
title: 1.4 PROCEDURES FOR THE FORWARDING OF COMMUNICATIONS BY THE ES
description: Section 1.4 from source pages 21–22.
resource: references/source.pdf#page=21
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 21-22
---

# 1.4 PROCEDURES FOR THE FORWARDING OF COMMUNICATIONS BY THE ES

Parent: [1 ELECTRONIC INVOICING – PROCESS RULES](overview.md)

## Source content

The communications produced by the ES are forwarded through the same channel used for the transmission of the invoice file. The communications consist of electronically signed XML files, with XAdES Baseline B (XML Advanced Electronic Signatures) signature in "enveloped" mode as required by the European legislation in force on electronic signatures; the files are transmitted as attachments to the messages provided for the various transmission channels. The XML structure of the communication files is detailed in the "SDI Communication File Format" in the appendix.
In particular:
- for the “Certified Email Service”, communications are sent to the certified email address of the sender or the addressee of the invoice file; certified email messages are made up of a “Human Readable” version (the body of the message) and the attached XML file;
- for the “SDICoop Service”, the agreement provides for offering a similar service, by the entity which sent or received the invoice file, which can be used by the ES to send communications as XML files attached to SOAP messages;
- for the “SDIFTP Service”, communications are forwarded using the same protocol and via the same channel (for bidirectional channels) or a dedicated channel (for unidirectional channels)
- for telematic transmission via the services offered on the “Fatture e corrispettivi” (Invoices and payments) service user web interface, communications can be

received as XML files, via the monitoring functionality available on the interface specified above.

## Citation

- [source.pdf, pages 21–22](../references/source.pdf#page=21)
