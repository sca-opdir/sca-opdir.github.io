---
title: Linked data
keywords: BD
last_updated: December 7, 2026
tags: [BD]
summary: "diverses infos sur les linked data"
sidebar: mydoc_sidebar
permalink: BD_linked_data.html
folder: mydoc
---

### Concaténation de chaines

Par ex: pour agréger en concaténant City par State

[source](https://community.sap.com/t5/technology-blogs-by-members/string-aggregation-on-webi-report-level/ba-p/13168326)

To achieve the result follow the steps:

1) First drag State & City objects on report and sort result by State and City in ascending order.

2) Create dimension like

Cities =[City]+";"+Previous(Self;([State]))

3)Create measure like

length_cities=Length([Cities])
