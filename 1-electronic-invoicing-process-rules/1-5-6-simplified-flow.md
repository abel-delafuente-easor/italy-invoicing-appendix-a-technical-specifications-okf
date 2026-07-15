---
type: Technical Specification Section
title: 1.5.6 Simplified flow
description: Section 1.5.6 from source pages 25–25.
resource: references/source.pdf#page=25
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 25-25
---

# 1.5.6 Simplified flow

Parent: [1.5 MODES OF INTERACTION WITH THE EXCHANGE SYSTEM](1-5-modes-of-interaction-with-the-exchange-system.md)

## Source content

The adoption of the simplified flow for delivering invoice files is dependent on the fulfilment of all the following conditions:
- the buyer/orderer must have registered the preferred “telematic address” for receiving the files, using the registration service referred to in paragraph 1.5.1.2 above;
- the “telematic address” referred to in the previous point must be one of the channels requiring registration (“web-service or SFTP, see para. 1.5.3) and cannot be a Certified Email Mailbox;
- the invoice file must be received by the ES via the same channel corresponding to the “telematic address” referred to in the previous point;
- when registering, the subject that registered the channel must have stated that it also intends to use the simplified flow.
The simplified flow is based on the transmitting subject being the same as the receiving subject, and consists of the following steps:
- the ES receives the invoice file;
- the ES carries out the tests on the invoice file received;
- if the tests are not passed, the ES sends the transmitting subject a rejection receipt;
- if the tests are passed, the ES sends the delivery receipt without transmitting the invoice file.

## Citation

- [source.pdf, pages 25–25](../references/source.pdf#page=25)
