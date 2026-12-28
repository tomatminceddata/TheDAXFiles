# The DAX Files

*The truth is in there.*

The DAX Files is a Power BI template that visualizes a semantic model. It reads the files of a Power BI project (.pbip) and draws the model as an interactive ring: tables, columns, hierarchies, measures and roles, and how they are linked by relationships and DAX.

It helps to answer questions like these:

- Which relationships are inactive, and does any measure activate them?
- Where is this column used?
- What depends on this measure?

The template only reads the project files, with Power Query. It changes nothing in your model.

▶ [Try the live demo](https://vega.github.io/editor/#/gist/53ff9ba17f617b879e55d22a49ada16b/the-dax-files.vg.json/view) (an invented semantic model, nothing to install)

## Getting started

1. Save your report as a Power BI project (.pbip), with the semantic model in the TMDL format.
2. Download `The DAX Files.pbit` and open it in Power BI Desktop.
3. Enter the full path of your .pbip file in the parameter `PbipFile`, for example `C:\Models\MyModel.pbip`, and load.

The ring is made with the custom visual [Deneb](https://deneb.guide).

Composite models are supported: if your model links to remote Power BI semantic models, the ring and the export show where each object comes from. The DAX of a remote measure is not part of the composite model's files, so what it depends on can't be shown.

## What it doesn't (fully) do yet

DAX user-defined functions (UDFs) are only partly supported at the moment, meaning: not properly tested yet.

## Where it is going

The DAX Files starts with the semantic model, and it will evolve. At some time in the future, it will also:

- read the project directly from Azure DevOps
- include the report definition (PBIR), to complete the picture of how the model is used: which columns and measures the reports need, and which ones nobody uses

There are no dates and no promises, but this is the direction.
