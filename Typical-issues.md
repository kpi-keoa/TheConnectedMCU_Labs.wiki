# Below are listed and explained typical C-code pitfalls to avoid:
* The usage of generic C-types (`int`, `char`, etc.):

  When generic types are used for embedded projects, the code becomes substantially less portable because on different platforms the same type could have different bit sizes. The resulting errors could become hardly discovered and bring the developer hours of interesting debug sessions.
<br>To avoid this, the [C99 standard](https://en.wikipedia.org/wiki/C99) has a header with portable fixed-width types. The header is available for inclusion by the `<stdint.h>` name (or `cstdint` in C++).
<br>For more, follow this [wiki link](https://en.wikipedia.org/wiki/C_data_types#Fixed-width_integer_types).

* The infinite `while (1)` cycle outside of `main()`:

  ...


