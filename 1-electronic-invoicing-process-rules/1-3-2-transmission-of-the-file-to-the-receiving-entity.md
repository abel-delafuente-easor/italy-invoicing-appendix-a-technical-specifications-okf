---
type: Technical Specification Section
title: 1.3.2 Transmission of the file to the receiving entity
description: Section 1.3.2 from source pages 18–21.
resource: references/source.pdf#page=18
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 18-21
---

# 1.3.2 Transmission of the file to the receiving entity

Parent: [1.3 PROCESS FOR TRANSMITTING INVOICES AND RECEIPTS](1-3-process-for-transmitting-invoices-and-receipts.md)

## Source content

The ES sends the receiving entity the invoice by forwarding the incoming file received, using transmission channels similar to those used for receipt.
The modes provided for forwarding the files are:
- a certified email system, hereinafter referred to as the “PEC Service”;
- application cooperation system, on the Internet, with a service using a “web service” model via HTTPS protocol, hereafter “SDICoop service - Receipt”;
- data transmission system using remote terminals using the SFTP protocol, hereafter “SDIFTP service”;
- a web service made available in the authenticated area of the telematic services.
Certified Email (PEC service)
Entities which, to receive electronic invoices from the ES, intend to use certified email must use a manager to maintain a relationship specifically for the provision of the certified email service. Said manager must be included in the specific public list managed by the Agency for Digital Italy, as governed by Articles 14 and 15 of Presidential Decree no. 68 of 11 February 2005 (“Regulation containing provisions for the use of certified email, pursuant to Article 27 of Law no. 3 of 16 January 2003” - Official Gazette no. 97 of 28 April 2005).
The forwarded file is the attachment to the email message; the ES will also send the “notification of invoice file metadata” file (see paragraph 1.5.7) attached to the same email message: every email message will have a single “invoice file” and a single “metadata file” attached.
If the sending and receiving process is completed successfully, the normal flow of communication via certified email provides for the ES being sent two receipts to its own certified email inbox: one recording acceptance by its own email manager, and one confirming delivery by the addressee’s email manager; the latter confirms that the message and the relative attachments have been “deposited” in the receiving entity’s certified email inbox, and, for the ES, confirms that the “invoice has been made available

to the addressee” and therefore leads to the “delivery receipt” being sent to the transmitting entity (see paragraph 1.5.7).
ES considers sending failed, sends a failed delivery receipt (see paragraph 1.5.7) and makes the invoice available in the authenticated area of buyer/orderer telematics services, if:
- it receives a notification of non-delivery by the addressee’s email manager;
- it doesn’t receive any notification by the addressee’s email manager within a maximum time of 40 hours.
Application cooperation on the Internet (SDICoop service - Receipt)
The use of this method is possible for subjects who make available on the Internet a web service that allows the ES, by calling this service, to transmit the invoice file and the file of "notification of the metadata of the invoice file" as an attachment to a SOAP message.
In consideration of the fact that, for reasons beyond the control of the ES, the service may be temporarily unavailable, the System makes up to a maximum of 4 transmission attempts, one every 6 hours, at the end of which the ES considers the transmission to have failed, sends a receipt of impossibility of delivery (described in paragraph 1.5.7) and makes the invoice available in the area Authenticated of the Services Telematics of the transferee/principal.
This mode of reception includes:
- accreditation to the ES of the transmission channel through the Accreditation System;
- the request for certificates (also valid for production) on the Accreditation System in order to make it possible to interview with the ES;
- the completion of the interoperability tests provided for by the channel;
- the acknowledgement of the Service Agreement made available on the Accreditation system at the end of the interoperability tests successfully concluded;
- the transition to production, an operation through which the channel is officially recognized as an accredited channel;
- the ability to manage digital certificates.
The Service Agreement defines the rules of communication between the ES and the receiving party.
The service described above has the following features:
- HTTPS protocol as transport on coded channel TLS 1.2;
- SOAP (with attachments) as standard for messages;

- MTOM (Message Transmission Optimization Mechanism);
- WSDL (Web Services Description Language) to describe the web service’s public interface;
- authentication and authorisation based on the use of certificates. Further details to be followed and all information on the procedures for using the service, as well as the formal description of the services via WSDL, are included in the document Istruzioni per il servizio SDICoop - Ricezione (Instructions for the ES Coop. Service - Reception) published on the Revenue Agency website and on the website www.fatturapa.gov.it (section Exchange system Documentation).
Data transmission system using remote terminals based on the SFTP protocol, (SdIFtp service)
The ES provides for the possibility of transmitting pre-encrypted files, through interconnection protocols and transmission channels, which may already be in use (albeit for other purposes) in liaisons with the Financial Administration, in any case within closed circuits which identify the participants unequivocally by verifying that the channel is qualified.
This mode of transmission includes:
- accreditation to the ES of the transmission channel through the Accreditation System;
- the provision of an SFTP server exposed on the Internet;
- the completion of the interoperability tests provided for by the channel;
- the acknowledgement of the Service Agreement made available on the Accreditation System at the end of the interoperability tests successfully concluded;
- the transition to production, an operation through which the channel is officially recognized as an accredited channel.
The use of this method requires a structure to support the computerised activities, the capacity to manage computerised systems and a data processing centre featuring continuity and the availability of personnel to man it. Due to these characteristics, the method is suitable for systems with intermediary companies which act as concentration and distribution nodes.
The Service Agreement defines the rules of communication between the receiving entity and the ES, including those relating to the flow of receipts. Once the form on the accreditation system has been filled in with all the data for the activation of the SFTP channel, the ES starts a first phase of verification of the correct transmission/reception of encrypted FTP media; subsequently, the transmitting party must perform the interoperability tests described in the special kit prepared by the ES. At the end of the aforementioned tests, which have been successfully concluded, the user will be able to view the Service Agreement and subsequently make the transition to production, an operation through which the channel is officially recognized as an accredited channel.
An invoice by SDIFTP service is sent by making available a “FO” support that contains it, in the exchange directory. The datetime in which the sending of the support ends

successfully is indicated in the delivery receipts that the System sends in relation to the files delivered.
Further details to be followed and all information on the procedures for using the service are included in the document Istruzioni per il servizio SDIFTP (Instructions for the ES FTP Service) published on the Revenue Agency website and on the website www.fatturapa.gov.it (section Exchange System Documentation).
Web service provided in the authenticated area of the telematic services
If it has not been possible to deliver the electronic invoice to the addressee, the ES makes it available to the buyer/orderer in its private area of the Revenue Agency website.
In such cases, it informs the transmitting subject of this by means of a failed delivery receipt, as outlined in paragraph 1.5.7, together with the date on which the file was made available.
When the buyer/orderer views the invoice by accessing the private area, the system records that operation and changes the status of the file thus received by the addressee. The date on which the invoice is viewed by the buyer/orderer is reported to the seller/provider in the relevant electronic invoice consultation area.

## Citation

- [source.pdf, pages 18–21](../references/source.pdf#page=18)
