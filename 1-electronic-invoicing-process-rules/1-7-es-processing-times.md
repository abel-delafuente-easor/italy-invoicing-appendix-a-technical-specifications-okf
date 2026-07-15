---
type: Technical Specification Section
title: 1.7 ES PROCESSING TIMES
description: Section 1.7 from source pages 28–29.
resource: references/source.pdf#page=28
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 28-29
---

# 1.7 ES PROCESSING TIMES

Parent: [1 ELECTRONIC INVOICING – PROCESS RULES](overview.md)

## Source content

The table below shows the time events (date and time) that characterise the process and are shown in the ES receipts:
- T0: the time at which the invoice is received by the ES (DataOraRicezione [date/time of reception] field in the delivery receipt or failed delivery receipt);
- T1: the time at which the invoice is received by the addressee (DataOraConsegna [date/time of delivery] field in the delivery receipt).
You always must consider that T1  time can be influenced by elements independent by ES infrastructure, as:
- delay of recipient’s PEC provider to transmit the delivery receipt;
- bit rate that each user can ensure on own reception channel (FTP or WS);
- temporary unaivalability of reception channel.
To identify these times, below we provide the references used based on the transmission channel selected by the transmitter and the addressee.
TRANSMISSION
CHANNEL T0 T1
Date and time stated in the
Date and time stated in the
delivery receipt sent to the
delivery receipt sent to the ES by the receiving entity’s
Certified Email
transmitting entity by its certified email manager
certified email manager
Service (PEC)
Date and time stated in the service “response” given by
Date and time stated in the service “response” given by
the ES
the receiving entity
SDICoop service
Date and time (datetime) of
Date and time (datetime) of the end of withdrawal (if it’s
successfully completed) of
SDIFTP Service
delivery of FO support containing the received invoice. This datetime is
file, makes available into exchange path, returned by
indicated in the report
the transmission service, expressed according to the
referred on point 1, paragraph 5.5 of Instructions

UTC standard (CET with
daylight savings time)
for the SDIFTP service document (version 4.1.1)
Date and time returned by the
Online telematic
Channel not envisaged
transmission functionality
transmission
response message
Date and time at which the
Made available in the
receiving subject or its intermediary view the invoice
Channel not envisaged
in the authenticated area
authenticated telematic services
area

## Citation

- [source.pdf, pages 28–29](../references/source.pdf#page=28)
