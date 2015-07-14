## Creating dates

### On.Month

To create dates instead of using `DateTime` parse or the constructor you can use a set of extensions for each month of the year. The date is _mandatory_ but the year is _optional_.

```csharp
// Returns a DateTime representing Jan 1st of current year
On.Jan(1) 
On.Aug(20)
On.Sep(14)
```

To specify a particular year, just pass the _year_ as second parameter.

```csharp
On.Jul(30, 2013)
On.Dec(22, 2000)
```

### Some time ago

Date arithmetic can be hard to read making your code _write only_. Instead you can use extensions to make your meaning clearer.

```csharp
// It was a while ago (watch the singular and plural)
1.Day().Ago
2.Days().Ago
5.Months().Ago
4.Minutes().Ago
10.Years().Ago
```

### Some time from now

```csharp
// Looking at the future (same extensions methods as Ago)
1.Day().FromNow
4.Years().FromNow
```
### Date and time span

Creating spans of time using extensions that return _TimeSpan_.

```csharp
// Creating spans of time (same extension methods as Ago)
1.Day().Span
2.Months().Span
3.Minutes().Span
```

It is quite easy to combine them by creating dates and adding or subtracting a _span_.

```csharp
On.Jul(1) + 30.Minutes().Span
2.Months().Ago + 2.Hours().Span
```

And thanks to the `implicit TimeStamp` operator we can write even a shorter version:

```csharp
On.Jul(1) + 30.Minutes()
2.Months().Ago + 2.Hours()
```

## Adjusting time

To specify a particular time instead of adding minutes or hours you can use this handy extension.

### Specifying time for a date

```csharp
On.Jul(1, 2013).At(11, 30)
3.Days().Ago.At(10).PM
```

### Specifying end of day

```csharp
On.Jul(1, 2013).EndOfDay()
3.Days().Ago.EndOfDay()
```

### Specifying beginning of day

```csharp
On.Jul(1, 2013).BeginningOfDay()
3.Days().Ago.BeginningOfDay()
```

## Checking for weekends or weekdays

```csharp
On.Jul(1).IsWeekend
On.Dec(5).IsWeekday
```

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