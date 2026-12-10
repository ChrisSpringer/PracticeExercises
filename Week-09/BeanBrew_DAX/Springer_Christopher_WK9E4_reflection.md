**Task 1.1**

$28,352.00

|#|Excel formula (sheet)|What it means|Your DAX|
|-|-|-|-|
|1|=SUM(F2:F320) (Order Detail)|Total of the Amount column|Total Sales = SUM('Order Detail'\[Amount])|
|2|=Average(G2:G110) (Orders)|Average Customer Rating|Average Customer Rating = Average(Orders\[Rating])|
|3|=MAX(B2:B110) (Orders)|Latest OrderDate|Most Recent Order = MAX(Orders\[OrderDate])|
|4|=COUNTA(A2:A110) (Orders)|Number of orders(count the OrderIDs)|Number of Orders = COUNTA(Orders\[OrderID])|
|5|=F2 \* 0.07, filled down (Order Detail)|Tax on each line|Sales Tax (7%) = 'Order Detail'\[Amount] \* 0.07|

The SUM function and the tax would be wrong since it does not account for line 321. The DAX version account for any new additions or removals, so the formula works in all cases.



**Task 1.2**

|#|Dana's Number|Column or Measure|Kind (4.A.2)|
|-|-|-|-|
|1|The 7% meals tax on each  order line|Column|-|
|2|Total sales for whatever store or month the visual shows|Measure|Summary|
|3|Average order value for each customer group|Measure|Summary|
|4|What percentage of its order each line represents|Measure|Percentage|
|5|Each line's amount after the order's discount|Column|-|
|6|How far sales are above or below the owner's goal|Measure|Key Performance Indicators|
|7|Sales this month compared with last month|Measure|Trend|



**Task 1.3**

|#|Job|Power Query, DAX, or Either|Why|
|-|-|-|-|
|1|Stop the unused PONumber column from being loaded at all    |Power Query|Use Power Query for removing columns|
|2|Rename the table Order Detail to Order Lines|Either|Both can change table names|
|3|An average order value that changes when Dana clicks a store in a slicer|DAX|Power Query cannot calculate measures|
|4|Reuse the same import and clean-up steps in next year’s report|Power Query|Queries can be saved and reused (applied steps)|
|5|Add a column with each line’s Amount × 7%|Either|Both can add/calculate a column|
|6|A calculation that needs columns from Orders and Order Detail together|DAX|Calculations across tables|
|7|Let SQL Server do the filtering, once the data moves there|Power Query|Folds the data before it gets imported|





**Task 2.3**

||Type This|What is wrong (your prediction)|
|-|-|-|
|(a)|Syntax Test = SUM(Order Detail\[Amount])|There are no single quotes around the table name; quotes are necessary since there is a space|
|(b)|Syntax Test = SUM('Order Detail'\[Amont])|The column name is spelled incorrectly|
|(c)|Syntax Test = SUM(F2:F320)|This is written in Excel syntax, not DAX syntax|
|(d)|Syntax Test = SUM('Order Detail'\[Amount]|Missing bracket at the end of expression|
|(e)|Syntax Test = SUM('Order Detail'\[Amount]) |correct|



**Task 3.1**

1. Predict: the Student Guide counts orders with COUNTROWS('order detail'). In our model, will COUNTROWS('Order Detail') and COUNTROWS(Orders) give the same number? Write it down. 

No it will not give the same number, both tables have a different number of rows

5\. Predict, then check: is the Total row’s Avg Order Value the average of the three store values above it?

Total = $260.11

Three stores average = $262.18



**Task 3.2**

Predict, then run. Before step 4, predict the value of Sales vs Monthly Goal on the Total row of the table.

Sales vs. Monthly Goals should be the difference from the total sales from the monthly goal(10,000) so the total - 10,000



**Task 3.3**

Predict, then run. About a third of orders have no Rating and some have no PONumber. Before step 3, predict which of the measures below will ignore the blanks and which will count them. 

Ignore Blanks: # Rated Orders, # Orders with PO, Avg Rating, First Order, Last Order, Smallest Line, Largest Line

Counts Blanks: Avg Rating (blanks as 0)



**Task 4.1**

Predict, then run. Before step 3, predict: if you type the same multiplication as a measure instead of a column, will it work? 

No because measures work on aggregates, or when you only have one value to return. It would not know which value in Amount you want to do the calculation on.



**Task 4.2**

Sum of DiscountPct adds up each discount for the customer segments





**Reflection Questions**

1\. Dana asks why her Excel formula =SUM(F2:F320) is “worse” than Sales Total. Using Student Guide 4.A.5, give her two reasons. 

DAX does not use coordinates like excel does. If the data changes, the excel formula will have to be adjusted, while DAX works on columns and will update automatically.



2\. In Task 3.1, why was the Total row’s Avg Order Value not the average of the three stores? Which is right, and why could this number never be stored in a column (4.A.4)? 

The Avg Order Value is the correct value because we are not trying to find the average of averages. This number could never be stored in a column because it is an aggregate summary, or basically a value where if data in another row changes, the result changes.



3\. In Task 4.1 the same multiplication worked as a column but failed as a measure. Explain why, using the words row and single value. 

As a measure, when it calls the column, it retrieves all values from each row, instead of a single value as returned by an aggregate. Measures must return one single value for the entire selection, and calling the column does not specify one row. 



4\. In Task 3.3, which number would you report to the owners as the average rating, 3.85 or 2.50? Why? 

3.85. This rating does not count the blanks as 0, which incorrectly report customer satisfaction. A blank value does not mean 0 and recording it as such drastically lowers the rating. 2.50 is falsely recorded.



5\. Give one job you would do in Power Query and one you would do in DAX for this catering data, and justify each with Student Guide 4.A.9. 

I would use Power Query to remove columns/data that are not necessary for my calculations or visualizations to keep the model smaller and faster. I would use DAX for calculating measures or just doing calculations that span different tables



