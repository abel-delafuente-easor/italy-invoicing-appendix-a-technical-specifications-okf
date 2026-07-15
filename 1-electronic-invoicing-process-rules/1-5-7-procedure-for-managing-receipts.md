---
type: Technical Specification Section
title: 1.5.7 Procedure for managing receipts
description: Section 1.5.7 from source pages 26–27.
resource: references/source.pdf#page=26
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 26-27
---

# 1.5.7 Procedure for managing receipts

Parent: [1.5 MODES OF INTERACTION WITH THE EXCHANGE SYSTEM](1-5-modes-of-interaction-with-the-exchange-system.md)

## Source content

All the transmission channels detailed in the previous paragraph 1.3.1 provide for return messages confirming the success of the transmission; these messages are specific to the communication infrastructure and guarantee that the message and attached files have been “made available” to the recipient by the sender.
In addition to these messages confirming receipt, the ES confirms that the principal phases of the electronic invoice transmission process have been completed by means of a communication system based on the sending of receipts using the procedures and channels outlined in paragraph 1.4 above.
Considering that, for reasons independent of ES, the channel could be temporarily unaivalable, the System:
- for web-services channel (SDICoop – Reception Service), it performs up to a maximum of 6 transmission attempts, distributed over 3 days (one every 12 hours);
- for PEC channel, it performs up to a maximum of 2 transmission attempts; the second one is executed after:
o at least one hour after receipt of the notification of non-delivery by the recipient’s PEC provider;
o at least 40 hours from the first attempt, in the absence of notification by the recipient’s PEC provider.
After the planned attempts, if the channel is still unavailable, the process is closed and the seller can check the invoice status by monitoring and consultation functions.
The procedure for managing receipts involves the following actors:
- the transmitting entity;
- the Exchange System;
- the receiving entity.
The procedure can be broken down into the following points:
a) once it has received the file correctly, the ES assigns an identifier and performs the
required checks (see paragraph 1.6);
b) in the event that the tests are not passed, the ES sends a rejection receipt to the
transmitting subject;
c) in the event that the tests are passed, the ES verifies whether a channel for delivery
has been identified, on the basis of what is specified in paragraph 1.5.5;
o if it has not been possible to identify a delivery channel, the ES makes the invoice available in the buyer/orderer’s private area and sends a failed

delivery receipt, also stating that the invoice has been made available in the buyer/orderer’s authenticated telematic services area;
o if the channel is identified, the ES sends the electronic invoice to the receiving subject; together with the invoice file, the ES also sends a invoice file metadata notice, in XML format, by means of which the information useful for processing and communication by the receiving subject is reported; if the transmission is completed successfully, the ES sends a delivery receipt of the electronic invoice to the transmitting subject and makes an electronic duplicate of the electronic invoice available in the buyer/orderer’s private area;
o in the event that, for technical reasons not attributable to the ES, transmission to the receiving subject is not possible, the ES sends the transmitting subject a failed delivery receipt with which it reports that the invoice has been made available in the buyer/orderer’s authenticated telematic services area; ES also transmits, in the form of an XML file, a notification of the metadata of the invoice file through which the information useful for processing and communication by the receiving party is communicated.
The delivery receipt sent to the transmitting subject when delivery of the invoice has been successful also contains an indication of the invoice delivery date. This data is identified on the basis of the transmission channel, as specified in paragraph 1.7 below. As described in the mentioned paragraph, the invoice delivery process can influence the delivery time of the receipt for reasons not dependent on the ES.
The receipts are prepared according to an XML format; the technical specifications and documentation for those messages are outlined in Appendix 6.

## Citation

- [source.pdf, pages 26–27](../references/source.pdf#page=26)
