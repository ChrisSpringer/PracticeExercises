Task 1.1

|#|Dana's Request|Power Query or another tool|Why (3.A.5 word)|
|-|-|-|-|
|1|Combine January, February and March into one table |Power Query|Merging Data|
|2|Make “jt” and “JT” the same person |Power Query|Cleaning data|
|3|Work out the cost of each line: units × cost per unit|Power Query|Calculating values|
|4|Keep a permanent record of who changed which delivery and when|Another Tool|Auditing or Logging|
|5|Refuse to load the file at all if a cost cell contains text|Another Tool|Strict data type enforcement|
|6|A nightly 40-step, branching job over 50 million rows|Another Tool|Starts to break down after 20 steps|
|7|Give the columns readable names|Power Query|Shaping Data|



Task 1.2

Power Query is included in Excel, Power BI Dataflows (Gen1), and Customer Insights

A dataflow separates the data transformation layer from the modeling and visualization layer in a Power BI solution.



Task 2.1

Data buttons: Get Data, Excel workbook, OneLake catalog, SQL Server, Enter Data, Dataverse, Recent Sources.

Query buttons: Transform Data, Refresh



|Student Guide Category (3.8.2)|A connector you found|
|-|-|
|Databases|Google BigQuery|
|Files|JSON|
|Web|Web|
|Microsoft Fabric and Azure|Warehouses / Azure Cosmos DB v1|
|Online Services (SaaS)|Salesforce Reports|
|Power Platform|Dataverse|



Task 2.2

File Origin: 1252: Western European (Windows)

Delimiter: Comma

Data Type Detection: Based on first 200 rows



Task 2.3

Home: Close \& Apply

Transform: Split Column

Add Column: Custom Column

View: Query Settings

store\_code: Remove Duplicates, Replace Values, Fill, Rename

Source and Promoted Headers have a gear next to it

delivery\_date: Date

item\_code: Whole Number

cost\_per\_unit: Decimal Number



Task 3.2 

(a) The patch. Predict: if you change item\_code from Whole Number to Text now, will the zeros come back? Write it down. Then click the 123 icon on the item\_code header, choose Text, and if asked, choose Add new step. Look at the values. 

No the zeroes will not come back, it just transforms the data that is already there(transformed) into text.



Task 3.3

delivery\_notes is mostly empty and the contents would not be very helpful for analysis. sys\_batch only has one value in the entire spreadsheet



Task 3.4

ItemDescription: 19 distinct, 1 unique -> 11 distinct, 0 unique after trimming

ReceivedBy: 7 distinct, 0 unique -> 4 distinct after uppercase



Task 3.5

Predict: the Changed Type step refers to columns by their old names, such as "delivery\_id". What 

happens if Renamed Columns runs before Changed Type? Write it down. 

There would be an error because there would be no columns by the names written to work on.

ExpressionError: The column 'delivery\_id' of the table wasn't found.



Task 4.2

Predict, then run. Before step 3, predict three things: how many rows Deliveries will have, how many stores the table will show, and whether you will need to redo any step. 

Deliveries will have 143 rows with 3 tables shown since Seaport didn't have any sales in January. We will not have to rewrite any steps because PowerQuery works as a macro. It saves the applied steps and applies them to all future data.



Task 4.3

|Step (imagine a SQL Server source)|Folds or probably not?|
|-|-|
|Remove columns driver\_notes, sys\_batch|Folds (exclusion of columns)|
|Filter rows: StoreCode is not TRN|Folds (filtering)|
|Group by StoreCode, sum LineCost|Folds (grouping)|
|Merge (join) Deliveries with Suppliers|Folds (joining)|
|Add an Index Column (1, 2, 3 …)|probably not|

The steps would remain the same for transforming the data. The only thing that would change would be where they run



M - code

let

&#x20;   Source = Csv.Document(File.Contents("C:\\Users\\christopherspringer\\Documents\\PracticeExercises\\Week-09\\BeanBrew\_PowerQuery\\Deliveries\_Current.csv"),\[Delimiter=",", Columns=14, Encoding=1252, QuoteStyle=QuoteStyle.None]),

&#x20;   #"Promoted Headers" = Table.PromoteHeaders(Source, \[PromoteAllScalars=true]),

&#x20;   #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"delivery\_id", type text}, {"line\_no", Int64.Type}, {"delivery\_date", type date}, {"store\_code", type text}, {"supplier\_id", type text}, {"item\_code", type text}, {"item\_desc", type text}, {"units", Int64.Type}, {"unit\_size\_kg", type number}, {"cost\_per\_unit", type number}, {"received\_by", type text}, {"driver\_notes", type text}, {"sys\_batch", type text}, {"invoice\_ref", type text}}),

&#x20;   #"Removed Columns" = Table.RemoveColumns(#"Changed Type",{"driver\_notes", "sys\_batch"}),

&#x20;   #"Renamed Columns" = Table.RenameColumns(#"Removed Columns",{{"delivery\_id", "DeliveryID"}, {"line\_no", "LineNo"}, {"delivery\_date", "DeliveryDate"}, {"store\_code", "StoreCode"}, {"supplier\_id", "SupplierId"}, {"item\_code", "ItemCode"}, {"item\_desc", "ItemDescription"}, {"units", "Units"}, {"unit\_size\_kg", "UnitSizeKg"}, {"cost\_per\_unit", "CostPerUnit"}, {"received\_by", "ReceivedBy"}, {"invoice\_ref", "InvoiceRef"}}),

&#x20;   #"Trimmed Text" = Table.TransformColumns(#"Renamed Columns",{{"ItemDescription", Text.Trim, type text}}),

&#x20;   #"Uppercased Text" = Table.TransformColumns(#"Trimmed Text",{{"ReceivedBy", Text.Upper, type text}}),

&#x20;   #"Added Custom" = Table.AddColumn(#"Uppercased Text", "LineCost", each \[Units] \* \[CostPerUnit]),

&#x20;   #"Changed Type1" = Table.TransformColumnTypes(#"Added Custom",{{"LineCost", type number}}),

&#x20;   #"Added Custom1" = Table.AddColumn(#"Changed Type1", "TotalKg", each \[Units] \* \[UnitSizeKg]),

&#x20;   #"Changed Type2" = Table.TransformColumnTypes(#"Added Custom1",{{"TotalKg", type number}}),

&#x20;   #"Added Conditional Column" = Table.AddColumn(#"Changed Type2", "SizeBand", each if \[TotalKg] >= 20 then "Large" else if \[TotalKg] >= 10 then "Medium" else "Small"),

&#x20;   #"Changed Type3" = Table.TransformColumnTypes(#"Added Conditional Column",{{"SizeBand", type text}})

in

&#x20;   #"Changed Type3"



1\. Dana used to clean the export by hand every month. Using Student Guide 3.A.3, explain why Power Query saves her that time, and what would happen if she still edited the CSV in Excel first. 

Power Query saves her that time since it automates the cleaning and filtering processes prior to importing it. Whenever new data appears, it re-applies each step so that the user does not have to repeat each process.



2\. In Task 3.2, why did adding a new Text step not bring the zeros back? What does that tell you about where to fix a problem in a pipeline? 

The zeroes were already taken out when put as a whole number. Then the Text step worked on the INTEGER instead of the original data, so it converted the new format. If you wanted the text step to be applied, it needed to be done first and not after another step already transformed it.



3\. In Task 3.5 one moved step broke every step after it. Explain why, using the words step and pipeline. 

When we moved the step, we renamed the column. The step that followed after it, did not refer to that changed column name, so the query did not run since it could not find the column to apply the step to. The pipeline works in order and if things do not flow correctly, the steps that follow after a change will not operate correctly, if at all.



4\. You used both Remove and Remove Other Columns. Which would you choose for a source whose columns might change, and why? 

You would use Remove Other Columns, so that even when new columns are added, you are still only working with the data you selected and need. The other columns would be excluded no matter what happens with them.



5\. IT moves the deliveries into SQL Server. Name two of your steps that would fold and say what the benefit is (3.A.4). Then name one job from Task 1.1 that still should not be done in Power Query. 

The removed columns step and the renaming columns step. These are beneficial so that only the required data is taken from the import, and when it is imported, it is already cleaned and ready for analysis. We should still not try to do keep a permanent record of who changed what delivery, since that falls under logging, which is not a capability of Power Query.



