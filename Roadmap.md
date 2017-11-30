### v4.0.0:

* Add RankedMap<K,V> class: like RankedDictionary<K,V> but with repeating K allowed.

* Optimize RemoveWhere, RemoveWhereElement methods.

* Enhance RankedDictionary:
  * Add RemoveAll method

* Enhance RankedDictionary.KeyCollection:
   * Add Contains, First, Last methods
   * Add Reverse enumerator

* Enhance RankedDictionary.ValueCollection:
   * Add First, Last methods
   * Add Reverse enumerator

* Enhance RankedBag, RankedSet:
  * Add First method

* Add more examples for documentation.

### Medium term:

* Add .NET Standard 2.0 target for serialization support.

### Long term:

* Investigate adding immutable versions of classes.

* Investigate adding concurrent versions of classes.