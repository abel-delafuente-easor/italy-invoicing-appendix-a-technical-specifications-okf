---
type: Technical Specification Section
title: 2.1.10 ELECTRONIC INVOICE BODY – Payment data
description: Section 2.1.10 from source pages 52–54.
resource: references/source.pdf#page=52
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 52-54
---

# 2.1.10 ELECTRONIC INVOICE BODY – Payment data

Parent: [2.1 PART ONE](2-1-part-one.md)

## Source content

<DatiPagamento>

CondizioniPagamento: code identifying the payment conditions.
DettaglioPagamento
Beneficiario: personal details of the beneficiary of the payment (usable if a beneficiary different from the seller/provider is to be indicated).
ModalitaPagamento: code identifying the payment methods.
DataRiferimentoTerminiPagamento:: date from which the payment terms start.
GiorniTerminiPagamento: payment term expressed in days starting from the reference date pursuant to the DataRiferimentoTerminiPagamento element.
DataScadenzaPagamento: expiry date of the payment term.
ImportoPagamento: amount relative to the payment.
CodUfficioPostale: code of the post office (in the case of payment methods that presuppose the indication).
CognomeQuietanzante: surname of the receipt issuer, in cases of “cash at treasury” payment methods.
NomeQuietanzante: name of the receipt issuer, in cases of “cash at treasury” payment methods.
CFQuietanzante: taxpayer identification code (codice fiscale) of the receipt issuer, in cases of “cash at treasury” payment methods.
TitoloQuietanzante: title of the receipt issuer, in cases of “cash at treasury” payment methods.
IstitutoFinanziario: name of the Financial Institution to which to make the payment.
IBAN: international bank routing code which allows for identification, in a standard manner, of the beneficiary's current account (International Bank Account Number.)
ABI: ABI (Associazione Bancaria Italiana) code.
CAB: CAB (Codice di Avviamento Bancario) code.
BIC: BIC (Bank Identifier Code) code).
ScontoPagamentoAnticipato: amount of discount for advance payment.
DataLimitePagamentoAnticipato: limit date set for advance payment.

PenalitaPagamentiRitardati: amount of penalty due for late payments.
DataDecorrenzaPenale:: starting date of the penalty.
CodicePagamento: code to be used for reconciliation of collections on the part of the seller/provider.

## Citation

- [source.pdf, pages 52–54](../references/source.pdf#page=52)
