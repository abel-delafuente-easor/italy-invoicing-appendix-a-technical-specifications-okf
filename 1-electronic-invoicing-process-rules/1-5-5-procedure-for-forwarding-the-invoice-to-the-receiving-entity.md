---
type: Technical Specification Section
title: 1.5.5 Procedure for forwarding the invoice to the receiving entity
description: Section 1.5.5 from source pages 24–25.
resource: references/source.pdf#page=24
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 24-25
---

# 1.5.5 Procedure for forwarding the invoice to the receiving entity

Parent: [1.5 MODES OF INTERACTION WITH THE EXCHANGE SYSTEM](1-5-modes-of-interaction-with-the-exchange-system.md)

## Source content

The procedure for forwarding the electronic invoice from the ES to the receiving entity involves the following actors:
- the Exchange System;
- the receiving entity.
Once the required checks have been carried out, the ES forwards the electronic invoice via the channels and using the procedures referred to in paragraph 1.3.2 above.
To identify the channel to which to send the invoice file, the ES uses the following procedure:
- if the receiving subject has registered the mode by which it wishes to receive electronic invoices, it delivers it according to the instructions provided;
- if the CodiceDestinatario data element on the invoice file contains a value corresponding to an active transmission channel, it sends the invoice file to the identified channel;

- if the CodiceDestinatario data element on the invoice file contains the value “0000000” and the data element PECDestinatario,  contains a value, the ES sends the file to the identified certified email mailbox;
- if the CodiceDestinatario data element on the invoice file contains the value “0000000” and the data element PECDestinatario does not contain a value, the ES makes the invoice file available in the buyer/orderer’s authenticated telematic services area.
In cases in which a single subject performs the role of intermediary for both the sender of the electronic invoice and the receiving subject simultaneously via the same transmission channel, it is possible to adopt a simplified flow, the details of which are included in paragraph 1.5.6 below.

## Citation

- [source.pdf, pages 24–25](../references/source.pdf#page=24)
