Report templates are created in Microsoft Word (Currently Google docs does not have a sufficient API to generate the reports in this format).
The report can have anything in the document and uses placeholders <<placeholder>> to inject the data and results from the data entry sheets. This makes the report design function very flexible.

## Data Fields
These are fields extracted from the details page of the data entry sheet and are typically used for report values as opposed to sample values.
These placeholders are in the form <<Field:NameOfField>> where name of field is the name of the field in the first column of the details page on the data entry sheet.

## Results Tables
Results from the data entry sheets are extracted and calculated for every sample and then compiled into several predefined tables. These tables will be injected into the report when the following placeholder commands are found

### Samples Table

In the form:

<<SamplesTable;CommaSeperatedListOfFields>>

Where CommaSeperatedListOfFields is list of fields from the samples details that will be given in each column. 

For example:

<<SamplesTable;Sample Name,Sample Batch,ELRef>> 

Will show a table with the Sample Name, Sample Batch and ELRef in 3 separate columns.

### Summary Table

Lists the average result of every sample for the list of given tests.

In the form:

<<SummaryTable;SampleDescriptor;CommaSeparatedTestNames;Precision;Orientation;ColumnWidths>>

Where SampleDescriptor is the name of the sample taken from the sample details. Can also add fields together such as SampleName+BatchNumber and this will add both fields together
CommaSeparatedTestNames is the list of test names wanted in the table
Precision is how many decimal points to report the average result to.
Orientation can be wither Vertical or Horizontal, horizontal shows samples in rows, vertical shows samples in columns.
ColumnWidths is the % width of each column or a * means equal column widths of remaining width and ** means fill all remaining columns at the same size. 

For example: 

<<SummaryTable;Sample Name; Stain Removal, Wetness, Whiteness;1;Horizontal;38,**>>

Will give a column with sample names as rows and shows the average result for the 3 tests Stain Removal, Wetness and Whiteness for all the samples in the report.