**Project description**

This .NET library contains the generic BtreeDictionary class which is a functional equivalent to Microsoft's SortedDictionary class.  The BtreeDictionary has improved performance characteristics over SortedDictinary in several areas by using a B+ tree rather than SortedDictionary's binary tree implementation.

Using a B+ tree improves performance due to the clustering of data leading to fewer traversal operations and more hits on cache memory. Garbage collection activities should be reduced due to fewer allocations and the reuse of space. Sequential operations are particularly improved. Iteration over the entire collection will see times less than half that of SortedDictionary.

**Implementation details**

The BCL SortedDictionary class is well tuned, compact, and very fast for relatively small amounts of data. However for large amounts of data such as millions of items, its tree height becomes quite large and it makes a very large number of allocations. This has an obvious impact on performance.

BtreeDictionary implements a B+ tree structure with only child and right sibling pointers. All nodes maintain 50% fill except the rightmost node of any level.

BtreeDictionary implements a non-lazy delete algorithm. Typical B tree implementations use lazy deleting where nodes are not required to maintain 50% fill once any deletion has taken place. Lazy deletion is easy to program. While lazy deletes may be desired for disk-based B+ trees to reduce contention, it is not desirable for in-memory implementations as it degrades time and space complexities.

Like SortedDictionary, BtreeDictionary space is guaranteed to stay within O(_n_) for any number of insertions and deletions, where _n_ is the size of the collection. Worst case time is O(log _n_) for a search, insert, or delete operation for any number of insertions and deletions.

