Report templates are created in Microsoft Word (Currently Google docs does not have a sufficient API to generate the reports in this format).
The report can have anything in the document and uses placeholders <<placeholder>> to inject the data and results from the data entry sheets. This makes the report design function very flexible.

## Data Fields
These are fields extracted from the details page of the data entry sheet and are typically used for report values as opposed to sample values.
These placeholders are in the form <<Field:NameOfField>> where name of field is the name of the field in the first column of the details page on the data entry sheet.

There is a special field <<Field:Date>> that will insert the current date.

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

Where SampleDescriptor is the name of the sample taken from the sample details. Can also add fields together such as SampleName+BatchNumber and this will add both fields together.
CommaSeparatedTestNames is the list of test names wanted in the table.
Precision is how many decimal points to report the average result to.
Orientation can be either Vertical or Horizontal, horizontal shows samples in rows, vertical shows samples in columns.
ColumnWidths is the % width of each column or a \* means equal column widths of remaining width and \*\* means fill all remaining columns at the same size. 

For example: 

<<SummaryTable;Sample Name; Stain Removal, Wetness, Whiteness;1;Horizontal;38,\*\*>>

Will give a column with sample names as rows and shows the average result for the 3 tests Stain Removal, Wetness and Whiteness for all the samples in the report.

### Individual Sample Results Tables

Inserts a table for every sample in the report detailing the result of every replicate, the average result and the standard deviation.

In the form:

<<SampleResultsTable;SampleDescriptor;CommaSeparatedTestNames;Precision;Orientation;ColumnWidths>>

Where SampleDescriptor is the name of the sample taken from the sample details. Can also add fields together such as SampleName+BatchNumber and this will add both fields together.
CommaSeparatedTestNames is the list of test names wanted in the table.
Precision is how many decimal points to report the average result to.
Orientation can be either Vertical or Horizontal, horizontal shows test names in columns, vertical shows test names in rows.
ColumnWidths is the % width of each column or a \* means equal column widths of remaining width and \*\* means fill all remaining columns at the same size. 

For example: 

<<SampleResultsTable;Sample Name+Sample Batch; Stain Removal, Wetness, Whiteness;1;Vertical;38,\*,\*,\*,\*,2,\*,\*>>

Will give a new table for each sample with test names as rows and shows the result of each replicate (4 in this case), the average result and standard deviation for the 3 tests Stain Removal, Wetness and Whiteness. Be careful with the column widths because the value given of 38,\*,\*,\*,\*,2,\*,\* is allowing 38% of the table for the test name and then there is exactly 4 columns for the 4 replicates, 2% for a column separator and two more columns for the average result and standard deviation. If there was anything other than 4 replicates for this products the column widths will be all out.

### Statistical Comparison Tables

A statistical comparison table needs to be setup in the report template for each test. This table will run a ANOVA statistical inference test of each sample compared to each other sample in the test. The resulting table is 3 columns; the first column is the samples that the current sample is statistically better then, second column is no statistical difference and the third column the current sample is statistically worse than the list samples.

In the form:

<<StatCompareTable;SampleDescriptor;AbreviatedSampleName;TestName>>

Where SampleDescriptor is the name of the sample taken from the sample details. Can also add fields together such as SampleName+BatchNumber and this will add both fields together.
AbbreviatedSampleName is the name of the sample is the list (long sample names can clutter the table)
TestName is the name of the test for this table

For example: 

<<StatCompareTable;Sample Name+Sample Batch;Sample Abrev.; Whiteness>>

Will show  statistical comparison table for the Whiteness test using the Sample Name and Sample Batch as the descriptor and the Sample Abrev. field for the sample names in the lists.
