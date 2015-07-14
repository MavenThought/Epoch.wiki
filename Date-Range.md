## Ranges of dates

Creating ranges is quite useful to represent a period of time. If you encounter yourself passing `dateFrom` and `dateTo` to all your methods or doing custom loops to generate new dates, this is the extension for you.

### Creating a date range with two dates

```csharp
var range = new DateRange(On.Sep(1), On.Dec(1));
```

### Creating a date range with a date and a time span
```csharp
var range = new DateRange(On.Sep(1), 2.Months());
```
### A _not inclusive_ range

To get the range but not including the last date you can use the `NotInclusive` property.

```csharp
// Range would start on Sep 1st and end on Oct 29th
var range = new DateRange(On.Sep(1), On.Oct(30)).NotInclusive;
```

### Check for inclussion

Having a range is common to query it to check a date belongs to the range

```csharp
var range = new DateRange(On.Sep(1), On.Oct(30));

// Sep 5 is part of the range
Assert.That(range.Includes(On.Sep(5)), Is.True);

// Nov 1 is not part of the range
Assert.That(range.Includes(On.Nov(1)), Is.False);
```

### Iterating a range

`DateRange` implements `IEnumerable<DateTime>` so you can use it as any other enumerable.

```csharp
var range = new DateRange(On.Sep(1), 2.Months());

foreach(var date in range) {
  // .... your code goes here ...
}
```

Of course also `LINQ` would work:

```csharp
var range = new DateRange(On.Sep(1), 2.Months());
range.Select(d => String.Format("The date is {0}", d));
```

### About performance

Ranges could be small or big, however the dates are not generated until you actually need them. 

Here is the code that uses `yield` in order to create the dates:

```csharp
var counter = this.StartDate;

while (counter <= this.EndDate)
{
    yield return counter;
    counter = counter.AddDays(1);
}
```