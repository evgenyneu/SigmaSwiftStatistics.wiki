This describes the algorithm of `percentile1` method of finding [percentile value](https://en.wikipedia.org/wiki/Percentile) in the dataset. The method is used by PERCENTILE or PERCENTILE.INC functions in Microsoft Excel and PERCENTILE Google Docs Sheets.

The function receives two parameters:

1. *values*: array of values in the dataset.
1. *percentile*: percentile value between 0 and 1 inclusive for which the percentile value will be calculated.


For example, this is how we calculate the 40th percentile for the following measurements: 15, 20, 35, 40, 50. Note that we pass the percentile 40 as a decimal value 0.4.

```Swift
Sigma.percentile1(values: [15, 20, 35, 40, 50], percentile: 0.4)
// Result: 29
```

Here is the algorithm used for the calculation:

#### 1) Find the rank

First, we find the *rank* of 40th percentile:

> **Equation 1**
>
> rank = percentile * (N - 1) + 1         

Where:

  * *percentile* is the *percentile* argument of the function.
  * *N* is the size of the dataset which is equal to the size of the array passed as *values* argument.

We substitute the arguments into Equation 1:

> rank = 0.4 * (5 - 1) + 1 = 2.6

#### 2) Get the integer and fractional part of the rank

The integer part of *2.6* is *2*. Note that we are not rounding the value 2.6 but instead taking the whole number. The fractional part of *2.6* is *0.6*.

> integer = 2
>
> fraction = 0.6


