---
type: Technical Specification Section
title: '2.2.12 Electronic invoice body: Payment data'
description: Section 2.2.12 from source pages 90–93.
resource: references/source.pdf#page=90
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 90-93
---

# 2.2.12 Electronic invoice body: Payment data

Parent: [2.2 PART TWO](2-2-part-two.md)

## Source content

Figure 30: Element DatiPagamento
CondizioniPagamento: alphanumeric format; length of 4 characters; the values allowed are:

### Source page 90 image

![Rendered source page 90](/assets/page-090.png)

TP01 payment by instalments
TP02 full payment
TP03 advance payment
DettaglioPagamento  that consists of:
Beneficiario: alphanumeric format; max length 200 characters.
ModalitaPagamento: alphanumeric format; length of 4 characters; the values allowed are:
MP01 cash
MP02 cheque
MP03 banker’s draft
MP04 cash at Treasury
MP05 bank transfer
MP06 money order
MP07 pre-compiled bank payment slip
MP08 paymant card
MP09 direct debit
MP10 utilities direct debit
MP11 fast direct debit
MP12 collection order
MP13 payment by notice
MP14 tax office quittance
MP15 transfer on special accounting account
MP16 order for direct payment from bank account
MP17 order for direct payment from post office account
MP18 bulletin postal account
MP19 SEPA Direct Debit
MP20 SEPA Direct Debit CORE

MP21 SEPA Direct Debit B2B
MP22 Deduction on sums already collected
MP23 PagoPA
DataRiferimentoTerminiPagamento: the date must be represented according to ISO 8601:2004 format, with precision YYYY-MM-DD.
GiorniTerminiPagamento: numeric format; max length 3 characters. Its value is  0 (zero) for immediate payment.
DataScadenzaPagamento:   the date must be represented according to ISO 8601:2004 format, with precision YYYY-MM-DD.
ImportoPagamento: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 15 characters.
CodUfficioPostale: alphanumeric format; max length 20 characters.
CognomeQuietanzante: alphanumeric format; max length 60 characters.
NomeQuietanzante: alphanumeric format; max length 60 characters.
CFQuietanzante: alphanumeric format; length of 16 characters.
TitoloQuietanzante: alphanumeric format; min length 2 and max length 10 characters.
IstitutoFinanziario: alphanumeric format; max length 80 characters.
IBAN: alphanumeric format; min length 15 and max length 34 characters.
ABI: numeric format of 5 characters.
CAB: numeric format of 5 characters.
BIC: alphanumeric format; min length 8 and max length 11 characters.
ScontoPagamentoAnticipato: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 15 characters.
DataLimitePagamentoAnticipato: the date must be represented according to ISO 8601:2004 format, with precision YYYY-MM-DD.
PenalitaPagamentiRitardati: numeric format; decimals must be separated from the integer with the '.' character (point). Min length 4 and max length 15 characters.
DataDecorrenzaPenale: the date must be represented according to ISO 8601:2004 format, with precision YYYY-MM-DD.

CodicePagamento: alphanumeric format; max length 60 characters.

## Citation

- [source.pdf, pages 90–93](../references/source.pdf#page=90)
