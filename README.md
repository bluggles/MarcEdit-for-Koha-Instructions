# MarcEdit for Koha – Merge Records and Acquisitions Import

This guide documents the workflow used to convert order data from Excel into MARC records using MarcEdit and import those records into a Koha acquisitions basket.

## Overview

The process uses MarcEdit to:

1. Convert a properly formatted Excel spreadsheet to a `.mrk` file.
2. Map spreadsheet columns to MARC fields using the M/RCPL import template.
3. Merge records with matching ISBNs (`020$a`).
4. Merge unique `960` item/order fields for multiple locations and copies.
5. Convert the merged `.mrk` file to a binary MARC `.mrc` file.
6. Stage the MARC file in Koha.
7. Add the staged records and item information to an acquisitions basket.

## Requirements

- Microsoft Excel
- MarcEdit
- Koha with access to Acquisitions and MARC staging/import
- `Koha_Excel-to-MARC-Edit_Import.mrd` MarcEdit mapping template
- Properly formatted order spreadsheet

## Documentation

See **MarcEdit for Koha_MergeRecords.docx** for the complete illustrated, step-by-step procedure.

The guide includes screenshots covering the Excel format, MarcEdit Delimited Text Translator, record merging, MarcMaker conversion, Koha staging, and adding the resulting records to an acquisitions basket.

## Notes

The workflow matches records using ISBN (`020$a`) and merges the `960` fields required for individual items.

Koha item type may need to be selected manually during the final import process if it is not populated from the incoming record data.

## Intended Use

This documentation was created to support the M/RCPL Technical Services acquisitions workflow using MarcEdit and Koha.
