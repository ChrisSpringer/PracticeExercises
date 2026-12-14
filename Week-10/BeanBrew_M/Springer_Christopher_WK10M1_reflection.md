**Task 1.1**

**let**

&#x20;   **Source** = Csv.Document(File.Contents("C:\\Users\\christopherspringer\\Documents	\\PracticeExercises\\Week-10\\BeanBrew\_M\\Pastry\_Waste.csv"),\[Delimiter=",", Columns=6, Encoding=1252, 		QuoteStyle=QuoteStyle.None])**,**

&#x20;   **#"Promoted Headers"** = Table.PromoteHeaders(Source, \[PromoteAllScalars=true])**,**

&#x20;   **#"Changed Type"** = Table.TransformColumnTypes(#"Promoted Headers",{{"date", type date}, {"store\_code", type text}, {"item", type text}, {"baked", Int64.Type}, {"sold", Int64.Type}, 	{"unit\_cost", type number}})**,**

&#x20;   **#"Added Custom"** = Table.AddColumn(#"Changed Type", "wasted", each \[baked] - \[sold])

**in**

&#x20;   #"Added Custom"

The query returns the #"Added Custom" expression which creates a custom column that calculates the baked goods that were wasted.





**Task 1.2**

\#"Added Wasted" has the hashtag, while Typed does not. A step name needs a #"..." when there is a space in the variable name





**Task 1.4**

The query returns 7, then back to 26.25

Predict, then run. With the comma after Baked = 48 missing, what will the Advanced Editor say when you click Done? Write your prediction, then try it. Put the comma back afterwards.

There will be an error, because the editor expects a comma for every new expression.





**Task 1.5**

Predict, then run. Will WasteCalc\_Reversed return 26.25, an error, or something else? And what will Applied Steps look like? Write both predictions, then click Done.

WasteCalc\_Reversed will return 26.25

\-- (The applied steps are Sold, Baked, Wasted, Price, #"Waste Cost")

The applied steps actually only show #"Waste Cost"





**Task 2.1**

Answer		Number

SameAnswer	Number

StoreName	Text

IsOpen		Logical

Nothing		Null

Opened		Date

OpensAt		Time

FirstOrder	DateTime

Shift		Duration

Hex		Number

Science		Number

CodeIsText	Logical

CodeIsNum	Logical



Answer and SameAnswer both have the same value just written differently. SameAnswer gives the expression as a recipe.





**Task** **2.2**

First	= Back Bay

Last 	= Seaport

HowMany = 3

Predict, then run. The list has three stores. What will Stores{3} return? Write your prediction before step 3. 

Stores\[3] will have an error since there is no index in that list

Adding a question mark changed the output to null.





**Task 2.4**

Predict, then run. The table has two column names. How many values does the first inner list give it? What will happen? 

The first inner list gives 3 values when it was only expecting 2.





**Task 2.6**

Predict, then run. Unused raises an error. Will LazyLab return 42 or an error? And what will FromRecord and FromList return? 

Unused will return 42.

FromRecord = 5

FromList = 3



|Function|What it does|Deterministic?|
|-|-|-|
|List.Sum({41, 38, 50})|Adds three numbers|Yes, same output|
|Table. RemoveColumns(...)|Removes a column from a table|Yes, same output|
|DateTime.LocalNow()|Returns the current date and time|No, changes between runs|
|Number.Random|Returns a random number between 0 and 1|No, changes between runs|
|Sql.Database("server", "db")|Reads data from a database|No, can change between runs|
|Text.Upper("seaport")|Changes text into capitals|Yes, same output always|





**Task 2.7**

&#x20;   A = 2 + 3 \* 4, 			/ Predicted: 14		Actual: 14

&#x20;   B = (2 + 3) \* 4, 			/ Predicted: 20		Actual: 20

&#x20;   C = 10 - 4 - 3, 			/ Predicted: 3		Actual: 3

&#x20;   D = 48 - 41 / 48, 			/ Predicted: 48		Actual: 47.14583333

&#x20;   E = (48 - 41) / 48, 		/ Predicted: 7/48	Actual: 01458333

&#x20;   F = "Sea" \& "port", 		/ Predicted: Seaport	Actual: Seaport

&#x20;   G = 5 > 3 and 2 > 4, 		/ Predicted: False	Actual: False

&#x20;   H = not true or true, 		/ Predicted: False	Actual: True

&#x20;   I = 1 + 2 = 3, 			/ Predicted: True	Actual: True

&#x20;   J = "Units: " \& Text.From(41) 	/ Predicted: error	Actual: Units: 48

Predict, then run. Fields D and E use the first tray of the week: 48 baked, 41 sold. Which one is the waste share, and why is the other one so big? 

The waste share is E, because the division is done after finding the actual waste portion.





**Task 3.2**

Predict, then run. Sam’s version of the waste % column is below. What will the first row (BB, Croissant, 41 baked, 38 sold) show? Write it down, then try it. 

The first row will show 4007.32% and the flag is RED.

&#x20;



**Reflection Questions**

1\. The guide says M was designed for Excel power users, not programmers (1.A.2). Using Task 1.5, explain how M’s evaluation is like a spreadsheet, and why you should still write steps in 

order. 

M's evaluation is like a spreadsheet since it works out each expressions's dependencies and computes them in the right order. You should still write steps in order so that the applied steps show everything done. It will not show any of the previous steps before printing the result.



2\. In Task 2.3, what is the difference between Weeks{0} and Week1\[Total]? When would you choose a list with positions over a let expression with names (1.B.14)? 

The difference between Weeks{0} and Week1\[Total] is the name of the index. Weeks{0} returns the entire record while Week1\[Total] returns the Total field only from the record. 



3\. Explain lazy evaluation using LazyLab. Why could lazy evaluation hide a mistake in a step that nothing uses? 

Lazy evaluations only get executed when something asks for it. Even though Unused was declared, it was never called, so the error was never raised. Since it is not part of the final evaluation, it will never run.



4\. Why is DateTime.LocalNow() non-deterministic, and how could that cause a surprise in a query that is refreshed every morning (1.B.11)? 

It is non-deterministic because it will always change when it is called upon. This can cause a surprise in a query because we would want our data to give the same output from the same input. If the data changes somewhere, our output could give different results.



5\. Dana wants to change the waste limit in one place. Explain how the WasteLimit step does this, and why the comments you added will matter to the next person who opens the file. 

WasteLimit works as a step in the query, so every row reads it when running. The comments help the next person by explaining what the boundary is for the waste limit to be flagged, and if it gets changed the conditionals written after will give altered results.



