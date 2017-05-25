The BtreeCollection implements the complete API of the SortedDictionary class:

https://msdn.microsoft.com/en-us/library/f7fta44c(v=vs.110).aspx

This documentation can be used as documentation for BtreeCollection - with the appropriate substitution of classes of course.  Additionally, BtreeCollection adds the SkipUntilKey and BetweenKeys methods to the API.  These methods provide an optimized way of accessing a range.  For example usage, see the `BtreeExample03.cs` program.


