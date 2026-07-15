---
type: Technical Specification Section
title: 1.3.1 Transmission of the file to the ES
description: Section 1.3.1 from source pages 14–18.
resource: references/source.pdf#page=14
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 14-18
---

# 1.3.1 Transmission of the file to the ES

Parent: [1.3 PROCESS FOR TRANSMITTING INVOICES AND RECEIPTS](1-3-process-for-transmitting-invoices-and-receipts.md)

## Source content

Transmission of files to the ES can be done with the following methods:
- a certified email system, hereinafter referred to as the “PEC Service”;
- application cooperation system, on the Internet, with a service using a “web service” model via HTTPS protocol, hereafter “SDICoop [ES cooperation] service”;
- a data transmission system using remote terminals using the SFTP protocol, hereafter “SDIFtp service”.
- a transmission system that can be used via the web service’s special “Invoices and payments” [Fatture e corrispettivi] functionality.
The single file must not exceed the size of 5MB.
Certified Email (PEC service)
Transmitting entities intending to use certified email must use a manager with which it has a relationship specifically for the provision of the certified email service. Said manager must be included in the specific public list managed by the Agency for Digital Italy, as governed by Articles 14 and 15 of Presidential Decree no. 68 of 11 February 2005 (“Regulation containing provisions for the use of certified email, pursuant to Article 27 of Law no. 3 of 16 January 2003” - Official Gazette no. 97 of 28 April 2005).
The file to be transmitted is the attachment to the email. A single message can contain several attached files.
The message with the relative attachments must not be more than 30 megabytes, which is the maximum limit within which the manager is obliged to guarantee transmission, as provided for by Article 12 of the Ministerial Decree of 2 November 2005” (“Technical rules for the creation, transmission and validation, including temporal validation, of certified email” - Official Gazette no. 266 of 15 November 2005).
The use of certified email guarantees, per se, the identity of the transmitting entity; this means that it is not necessary to use identification procedures for that entity as a preparatory activity prior to transmission and, accordingly, the ES enters into contact with the transmitting entity for the first time when the first email message is received.
To guarantee the efficient management of the transmission process, the ES uses several certified email addresses at which it receives files, according to a load-sharing logic. The first time that a transmitting subject sends an invoice via certified email, it must use ES’s

certified email address sdi01@pec.fatturapa.it. With the first response, the ES informs the transmitting subject of the certified email address to use for subsequent transmissions.
The use of a different CEM address from the one assigned by the ES does not guarantee that the email message will be successfully received by the ES.
If the sending and receiving process is successful, the normal flow of transmission via the ES involves the sender receiving two receipts: one for acceptance by the email manager, and one for delivery by the addressee’s email manager; the latter confirms that the file has been transmitted to the ES, but not that it is correct, and therefore does not confirm the issuing of the electronic invoice.
If any file is rejected by the ES, or the attached invoice is delivered to the receiving subject, or it is impossible to deliver, notice is communicated via the relevant receipts, as detailed in section 1.5.7 below.
In addition, when a CEM message is sent by the transmitting party without an attachment, the ES sends him a courtesy message informing him of the incorrect dispatch.
Application cooperation on the Internet (SDICoop service - Transmission)
The ES offers a web service via the internet, which can be used by an IT system or an application, which allows files to be transmitted as attachments to a SOAP message.
The ES provides a web service on the Internet, which can be called up by a computer system or an application, which allows files to be transmitted as attachments to a SOAP message.
This mode of transmission includes:
- accreditation to the ES of the transmission channel through the Accreditation System;
- the request for certificates (also valid for production) on the Accreditation System in order to make it possible to interview with the ES;
- the completion of the interoperability tests provided for by the channel;
- the acknowledgement of the Service Agreement made available on the Accreditation System at the end of the interoperability tests successfully concluded;
- the transition to production, an operation through which the channel is officially recognized as an accredited channel;
- the ability to manage digital certificates.
The service agreement defines the rules of communication between the transmitting entity and the ES.
The file, sent as a SOAP attachment, must be identified according to the nomenclature rules provided in paragraph 1.2.2 above.
The maximum size of the file attached to the message must be 5 megabytes.

In contrast to certified email which, within the file size limit of 30 megabytes, allows several attached files to be sent with just one message, this mode only allows one single file (single invoice rather than a batch of invoices or folder of invoices) at a time.
The service described above has the following features:
- HTTPS protocol as transport on coded channel TLS 1.2;
- SOAP (with attachments) as standard for messages;
- MTOM (Message Transmission Optimization Mechanism);
- WSDL (Web Services Description Language) to describe the web service’s public interface;
- authentication and authorisation based on the use of certificates.
The confirmation of receipt is the SOAP response provided for by the service; it confirms receipt of the file but not that it is correct, and not, therefore, that the invoice has been issued.
If the file is rejected by the ES, or the invoice is delivered to the receiving subject correctly, or it is impossible to deliver, this is certified by the ES itself by preparing and sending ad hoc receipts to the sender, according to the communication system detailed in section 1.5.7 below. Further details to be followed and all information on the procedures for using the service, as well as the formal description of the services via WSDL, are included in the document Istruzioni per il servizio SDICoop - Trasmissione (Instructions for the ES Coop Service - Transmission) published on the Revenue Agency website and on the www.fatturapa.gov.it (section on Exchange system documentation).
Data transmission system using remote terminals based on the SFTP protocol, (SdIFtp service)
The ES provides for the possibility of transmitting pre-encrypted files, through interconnection protocols and transmission channels, which may already be in use (albeit for other purposes) in liaisons with the Financial Administration, within closed circuits which identify the participants unequivocally by verifying that the channel is qualified.
This mode of transmission includes:
- accreditation to the ES of the transmission channel through the Accreditation System;
- the provision of an SFTP server exposed on the Internet;
- the completion of the interoperability tests provided for by the channel;
- the acknowledgement of the Service Agreement made available on the Accreditation System at the end of the interoperability tests successfully concluded;
- the transition to production, an operation through which the channel is officially recognized as an accredited channel.

Due to these characteristics, the method is suitable for systems with intermediary companies which act as concentration and distribution nodes. The Service Agreement defines the rules of communication between the transmitting entity and the ES, including those relating to the flow of receipts. Once the form on the Accreditation System has been filled in with all the data for the activation of the SFTP channel, the ES starts a first phase of verification of the correct transmission/reception of encrypted FTP media; subsequently, the transmitting party must perform the interoperability tests described in the special kit prepared by the ES. At the end of the aforementioned tests, which have been successfully concluded, the user will be able to view the Service Agreement made available on the Accreditation system and, subsequently, make the transition to production, an operation through which the channel is officially recognized as an accredited channel.
The size of each support must be such as to maximize the file transfer speed and to reduce the processing time of the supports. Each operator must therefore measure the size of own supports with the transfer rate (bit rate) that can guarantee; anyway, the maximum size of the support  containing the file must be 150 megabytes. In the event of files with size greater than 150 megabyte, these files will be renamed, they will not be picked up and it will be send a notification via e-mail to technical referent of underwriter, indicated in the registration request. There is also a constraint on the excessive parceling of invoice files within the support: it’s allowed, for each access to the server (wich usually occurs every 10 minutes), the presence on the exchange node of a unique  support with a size less than 15 megabytes, while any additional supports must be between 15 megabytes and 150 megabytes. Failure to comply with this restriction will result in the withdrawal of an only one support and the sending of an alert. Remember that the single invoice file (invoice or lot of invoices) must not exceed the size of 5MB.
The confirmation of reception is an outcome file (“EO” support, if the sending passes the security verification, or “ER” support, if the sending doesn’t pass the security verification ) that the transmitting user receives on the same node that it deposited the file to be sent; it confirms receipt of the file but not that it is correct, and not, therefore, that the invoice has been issued. The EO support is the only one that is not signed and encrypted, as it’s indicated in the service instructions.
If the file is rejected by the ES, or the invoice is delivered to the receiving subject correctly, or it is impossible to deliver, this is certified by the ES itself by preparing and sending ad hoc receipts to the sender, according to the communication system detailed in section 1.5.7 below.
Further details to be followed and all information on the procedures for using the service are included in the document Istruzioni per il servizio SDIFTP (Instructions for the ES FTP Service) published on the Revenue Agency website and on website www.fatturapa.gov.it (section  Exchange System Documentation).
Sending via the web
This mode requires the use of a telematic transmission functionality via the internet with HTTPS protocol as transport on coded channel TLS 1.2.
The functionality is available in an area of the “Fatture e corrispettivi” (Invoices and payments) web service.

The invoice file, or the compressed file containing several invoices (the size of the file to be sent must not exceed the 5 megabyte limit under any circumstances), can be sent via uploading.
The confirmation of receipt is a notice which is shown to the user on the same page that the transmission was performed; this notice confirms receipt of the file but not that it is correct, and not, therefore, that the invoice has been issued.
Subsequently, it will be possible to consult the outcome of the tests and any delivery of invoice files through the monitoring functionalities available on the same “Fatture e corrispettivi” (Invoices and payments) web interface.

## Citation

- [source.pdf, pages 14–18](../references/source.pdf#page=14)
