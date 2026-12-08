

|Sheet|One row per...|Key Columns|Data or Lookup?|
|-|-|-|-|
|FactSales|order line (one product on one order)|Order ID + Line Number|Data|
|FactTargets|store (based off month and target)|Store Code|Data|
|DimStore|store|store\_cd|Lookup|
|DimProduct|product|Product ID|Lookup|
|DimCategory|category|Category ID|Lookup|
|DimEmployee|employee|emp\_id|Lookup|
|DimDate|date|Date|Lookup|



Task 2.3 Prediction

Predict: the Date table has one row per day, such as 2026-01-02. Will a sale with Order Date Time 2026-01-02 07:47 match that row? Write your answer down. 

No it will not match that row, because that DateTime does not match the time specified in the Date table. If the time was not included, then it would be a match.



Task 3.3 Prediction

(a) Predict: Targets has a Store Code column, and so does Sales. If you relate them directly, which cardinality will Power BI offer? Write it down.

It will be a many to many relationship.



Task 3.4 Prediction

Predict: Store already filters Sales directly. If Employee also points to Store, how many routes could a filter on Back Bay take to reach Sales? Write it down. 

There would be many routes since each employee has their own home store code which can cause confusion.



Task 3.5 Prediction

Predict: what will the card show when you click Kendall Square in the slicer? Write it down, then click it. Try Back Bay and Seaport too. 

Nothing will change in the card, since there is no filter between product and store on product count. Only on sales. The filters do not work both ways.



Task 4.2 Prediction

Predict: in what order will the months appear? Write it down, then look. 

The months will appear in alphabetical order.



Task 4.3 Prediction

Predict: a card adds up a number column by default. What will a card show for Customer Rating? Write it down. 

It will show the summation of all of the ratings, adding up to a large number that cannot possibly be a quantifiable rating.



1\. In Task 1.1 you classified FactTargets as a data table, even though it has only 17 rows. What makes a table a data table rather than a lookup table? 

FactTargets is a data table because it holds numbers to add up and records events. 



2\. Explain in your own words, using the word granularity, why relating Targets directly to Sales in Task 3.3 was a problem and how the shared lookups solved it. 

Targets and Sales have different levels of detail that the data is stored in a table. Targets records a stores performance per month by row, while sales records one row per order. This granularity causes an issue when trying to relate them directly and the solution for getting around this ambiguity would be to connect them through a shared lookup. Through Date, each sale is mapped to its respective month and Targets is able to access that aggregation.



3\. In Task 3.5 Product Count stayed at 15 with Single direction. Why? Give one reason not to set every relationship to Both. 

The relationship was set with single direction, so Product filtered Sales, however nothing was able to filter Product back. With Both that capability is possible. We try to avoid this so that the models can still run faster and create ambiguous paths.



4\. In Task 2.3 you replaced null Employee IDs with E00. What would the employee visual in Task 5.2 have shown if you hadn’t, and why is a labelled unknown better than a blank? 

It would have shown up as 'Blank' and to a viewer seeing this chart, it would not make sense. Especially since E00(Mobile Orders) had a big presence on the sales. Labelling something unknown is better than blank because when there is a defined group, all corresponding elements will be assigned there. With blank, it is a broad catch, so anything can be set to that category and the results would be skewed.



5\. Line Total is a calculated column but Revenue vs Target % is a measure. Why couldn’t the percentage be a calculated column? Use the ideas from Student Guide 4.B.4–4.B.5. 

Percentage could not be a calculated column because it works on an aggregated set of data and returns a single value, whereas Line Total works line by line. As a column PowerBI would not know which revenue to use, so the aggregated amount is necessary here.



