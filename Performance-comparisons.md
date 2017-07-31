These charts represent comparisons of identical operations performed on RankedDictionary and SortedDictionary.
The first chart shows RankedDictionary's improved performance on add operations.
For smaller dictionaries (e.g. 50,000 elements or fewer), SortedDictionary will have the advantage.

![web page image](https://kaosborn.github.io/images/BenchSeqAdd.png)

The second chart shows RankedDictionary's improved performance on retrieval operations.

![web page image](https://kaosborn.github.io/images/BenchSeqSeek.png)

The third chart shows Ranked dictionary's improved performance on iteration.
RankedDictionary will show the greatest performance improvement on enumerator usage - passing a factor of three for large dictionaries.

![web page image](https://kaosborn.github.io/images/BenchIterate.png)
