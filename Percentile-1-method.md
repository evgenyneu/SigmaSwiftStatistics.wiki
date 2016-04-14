This describes the algorithm of `percentile1` method of finding [percentile value](https://en.wikipedia.org/wiki/Percentile) in the dataset. The method is used by PERCENTILE or PERCENTILE.INC functions in Microsoft Excel and PERCENTILE Google Docs Sheets.

The function receives two parameters:

1. *values*: array of values in the dataset.
1. *percentile*: percentile value between 0 and 1 inclusive for which the percentile value will be calculated.


For example, we want to calculate the 40th percentile for the following measurements: 15, 20, 35, 40, 50:

```Swift
Sigma.percentile1(values: [15, 20, 35, 40, 50], percentile: 0.4)
// Result: 29
```
