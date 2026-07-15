---
type: Technical Specification Section
title: 2 ELECTRONIC INVOICING – INVOICE FORMAT
description: Section 2 from source pages 30–31.
resource: references/source.pdf#page=30
tags:
- electronic-invoicing
- technical-specification
timestamp: '2026-07-15T11:40:41Z'
source_pages: 30-31
---

# 2 ELECTRONIC INVOICING – INVOICE FORMAT

## Source content

This section of the document describes the technical rules in relation to IT solutions to be used to issue invoices pursuant to Article 1, paragraph 3, of Legislative Decree 127/2015. These rules were changed by the Specifiche tecniche operative del formato della fattura del Sistema di Interscambio [Operating Technical Specifications of the Exchange System Invoice Format] document referred to in Appendix A to Ministerial Decree 55/2013]; see said document for the issuing of electronic invoices addressed to public administrations pursuant to Law 244/2007.
As regards the information content of the invoice, Italian Presidential Decree 633 of 26 October 1972 and subsequent amendments and supplements establishes the obligatory information required for tax purposes. In particular the information concerns:
- issue date;
- sequential number unequivocally identifying the invoice;
- the firm, trading name or company name, name and surname, residence or domicile of the subjects involved in the operation (seller/provider and buyer/orderer) and any tax representative, location of the stable organisation for non-resident subjects;
- seller/provider's VAT number.
- VAT number of the buyer/orderer (or VAT identification number assigned by the Member State of establishment for entities established in another EU Member State) or tax code number if not acting in the practice of a business, art or profession;
- the nature, quality and quantity of the goods and services involved in the operation;
- the prices and other data necessary in determining the taxable base, including those relating to goods sold at a discount, or with a bonus or rebate pursuant to Article 15, paragraph one, no. 2;
- the consideration relating to other goods sold at a discount, or with a bonus or rebate;
- the tax rate, amount of the tax and taxable amount rounded to the nearest euro cent;
- the date of first registration or entry in public registers and number of kilometres travelled, hours sailed or hours flown, if it is an intra-community sale of new means of transport, pursuant to Art. 38, paragraph 4, of Italian Decree Law No 331 of 30 August 1993, converted, with amendments, by Italian Law No. 427 of 29 October 1993;
- annotation that the same has been issued on behalf of the seller/provider, by the buyer/orderer or a third party.
Besides this information, in defining the information content of the electronic invoice, the following must be taken into account:

- the information needed to transmit the invoice correctly to the Exchange System and from this to the addressee entity;
- the information needed to enable complete computerisation of the purchasing cycle through integrating the document with the payment processes and management systems;
- any further information that may be useful on the basis of the types of goods/services sold/provided and of the information needs between an individual supplier and each customer.
This section is made up of two parts:
- in part one, the data are presented and divided in such a way that mimics the structure of the file and; for each one, the name of the related data element in the trace is provided, along with a description of the meaning and how it is used
- in part two, the data are described in technical detail with particular attention to their syntactic structure and to the implementation features of the file
Appendix 3 contains the “XML Scheme” (xsd) of the ordinary electronic invoice, while Appendix 4 contains the “XML Scheme” (xsd) and tabular representation of the simplified electronic invoice (Article 21 bis of Presidential Decree 633/1972).

## Subsections

- [2.1 PART ONE](2-1-part-one.md)
- [2.2 PART TWO](2-2-part-two.md)

## Citation

- [source.pdf, pages 30–31](../references/source.pdf#page=30)
