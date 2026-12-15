**Task 1.1**

Calculated Columns	= Table Tools > New Column

Measures		= Table Tools > New Measure

Calculated Tables	= Table Tools > New Table

Row Filters		= Modeling > Manage Roles



**Task 1.2**

Predict, then run. Which of formulas 2, 3 and 5 will work, and which will show an error? Write “works” or “error” for each, with your reason, before you press Enter. 

// 1  (Order Detail) 

Line Count = COUNTROWS ( 'Order Detail' ) 	works

// 2  try it, then undo it 

Line Count = COUNTROWS ( Order Detail ) 	error, the table needs the quotes for the editor to recognize it

// 3  try it and keep it 

Line Count = countrows ( 'ORDER DETAIL' ) 	works

// 4  (Orders) 

Order Count = COUNTROWS ( Orders ) 		works

// 5  (Date) 

Day Count = COUNTROWS ( 'Date' ) 		works



**Task 1.3**

"A", 3 + 3 / 1 \* 4 - 2, 		Predict: 13

"B", ( 3 + 3 ) / 1 \* ( 4 - 2 ), 	Predict: 12

"C", -2 ^ 2, 				Predict: -4

"D", ( -2 ) ^ 2, 			Predict: 4

"E", "Q" \& 2, 				Predict: Q2

"F", 5 > 3 \&\& 2 > 4, 			Predict: False

"G", "SP" IN { "BB", "KS", "SP" } 	Predict: True



**Task 1.4**

"True plus 2", TRUE () + 2, 			Predict: 3 Number

"Text plus number", "12" + 12, 			Predict: 24 Number

"Number joined", 12 \& 12, 			Predict: 1212 Text

"Next day", DATE ( 2026, 7, 4 ) + 1, 		Predict: Date

"Day number", INT ( DATE ( 2026, 7, 4 ) ), 	Predict: Number

"Blank plus 5", BLANK () + 5, 			Predict: Number

"Is it blank", ISBLANK ( BLANK () ) 		Predict: True/False



**Task 1.5**	

|Function|Syntax|Category|What it returns|
|-|-|-|-|
|DATEDIFF|DATEDIFF(<Date1>, <Date2>, <Interval>)|DateTime|The count of interval boundaries between two dates.|
|SWITCH|SWITCH(<expression>, <value>, <result>\[, <value>, <result>]…\[, <else>])|Logical|If there’s a match with a value, a scalar value from the corresponding result is returned. If there isn’t a match with a value, a value from else is returned. If none of the values match and else isn’t specified, BLANK is returned.|
|COUNTBLANK|COUNTBLANK(<column>)|Aggregation|A whole number (count of blanks in a column). If no rows are found that meet the condition, blanks are returned.|
|RELATEDTABLE|RELATEDTABLE(<tableName>)|Relationship|A table of values. Evaluates a table expression in a context modified by the given filters.|



**Task 1.6**

1. Sum()
2. COUNTROWS()
3. DIVIDE()
4. ROUND()
5. Avg Line Value

&#x09;

**Task 3.3**

Predict, then run. Every cell uses the same formula, SUM('Order Detail'\[Net Sale]). Before you build the matrix, write down: will the Total row show the sum of the cells above it, or something else? Will July appear as a column? 

The total row will show the sum of the sales above it. July has no orders per order date, so there will not be a column.



**Task 3.5**

|Item Dana asked for|Column or Measure?|Reason|
|-|-|-|
|Contact Name for each Customer|Column|Has to access each row|
|Late % by store and month|Measure|Needs context to be calculated|
|Shipped Late, to use in a slicer|Column|Goes by a row by row basis to determine the count|
|% of full list price collected|Measure|Adds value at the summary level|
|Category Name on each product|Column|Goes on a row by row basis|
|Average Days to Ship for whichever store is clicked|Measure|Calculates summary|





**Reflection Questions**

1\. In Task 1.3, C gave -4 and D gave 4. Explain why, and give one rule you will follow so that a formula never surprises you like that (2.A.9–2.A.10). 

\-2 was treated the negative sign as a subtraction symbol. Therefore the operation was performed after the exponent. In order to avoid this, I will use parenthesis to prioritize the operations I need performed first.



2\. In Task 2.2, empty Discount Pct cells did not break Net Sale. Explain what BLANK did in 1 - BLANK(), and name one situation where treating blank as 0 could give a misleading answer (2.A.12). 

A BLANK cell acts like a 0, so the calculations get performed no issue. Treating a blank as 0 could be misleading when computing averages or count.



3\. Using Tasks 2.3 to 2.5, explain row context. Why did the Units column fail at first, and why did RELATED fail from Subcategories (2.B.3–2.B.5)? 

Row context is when a calculated column is evaluated once for each row. The Units column failed at first because each order has several rows, so DAX does not know which row to choose from. RELATED failed from Subcategories because of the cardinality. One subcategory can have many products so there is no single value returned. 



4\. Finance and operations disagree about June sales. Use your Task 2.6 table to explain why both are right, and how USERELATIONSHIP lets one model show both (2.B.6).

Net Sales by Ship Date tells CALCULATE to filter Orders by Ship Date instead. USERELATIONSHIP is used inside CALCULATE to switch on an inactive relationship for that one calculation The four orders placed on 29–30 June shipped in July, so they move from June to July. Some April orders shipped in May, and so on. The total is the same because every sale is counted exactly once either way. 



5\. Sam thinks calculated columns are easier, so he wants to use them for everything. Using Task 3.5, explain when he is right and when he is wrong (2.C.6). 

Use a calculated column when you want to filter on the value or use it in another column. Use a measure for percentages, ratios and anything that must look different in different filter contexts. A column will be right on every single row, but then it will get messy whenever aggregation needs to be applied. 

