## Built In Types
MScript has built in primitives for general computing, namely:
### `int`
A 32-bit signed integer. Endianness is not part of the spec.
<details>
<summary>Properties</summary>
<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>pow</td>
    <td>fn(self, power: int) -> bigint</td>
    <td>Raise this integer to a given power.</td>
  </tr>
  <tr>
    <td>powf</td>
    <td>fn(self, power: float) -> float</td>
    <td>Raise this integer to a given fractional power.</td>
  </tr>
  <tr>
    <td>sqrt</td>
    <td>fn(self) -> float</td>
    <td>Return the square root of a number.</td>
  </tr>
  <tr>
    <td>to_int</td>
    <td>fn(self) -> int</td>
    <td>Cast this number to an int type.</td>
  </tr>
  <tr>
    <td>to_bigint</td>
    <td>fn(self) -> bigint</td>
    <td>Cast this number to an bigint type.</td>
  </tr>
  <tr>
    <td>to_byte</td>
    <td>fn(self) -> byte</td>
    <td>Cast this number to a byte type.</td>
  </tr>
  <tr>
    <td>to_float</td>
    <td>fn(self) -> float</td>
    <td>Cast this number to an float type.</td>
  </tr>
  <tr>
    <td>abs</td>
    <td>fn(self) -> int</td>
    <td>Returns this number's absolute value.</td>
  </tr>
</table>
</details>

---

### `bigint`
A 128-bit signed integer. Endianness is not part of the spec.
<details>
<summary>Properties</summary>
<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>pow</td>
    <td>fn(self, power: int) -> bigint</td>
    <td>Raise this integer to a given power.</td>
  </tr>
  <tr>
    <td>powf</td>
    <td>fn(self, power: float) -> float</td>
    <td>Raise this integer to a given fractional power.</td>
  </tr>
  <tr>
    <td>sqrt</td>
    <td>fn(self) -> float</td>
    <td>Return the square root of a number.</td>
  </tr>
  <tr>
    <td>to_int</td>
    <td>fn(self) -> int</td>
    <td>Cast this number to an int type.</td>
  </tr>
  <tr>
    <td>to_bigint</td>
    <td>fn(self) -> bigint</td>
    <td>Cast this number to an bigint type.</td>
  </tr>
  <tr>
    <td>to_byte</td>
    <td>fn(self) -> byte</td>
    <td>Cast this number to a byte type.</td>
  </tr>
  <tr>
    <td>to_float</td>
    <td>fn(self) -> float</td>
    <td>Cast this number to an float type.</td>
  </tr>
  <tr>
    <td>abs</td>
    <td>fn(self) -> bigint</td>
    <td>Returns this number's absolute value.</td>
  </tr>
</table>
</details>

---

### `byte`
A 8-bit unsigned integer. Endianness is not part of the spec.
<details>
<summary>Properties</summary>
<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>pow</td>
    <td>fn(self, power: int) -> bigint</td>
    <td>Raise this integer to a given power.</td>
  </tr>
  <tr>
    <td>powf</td>
    <td>fn(self, power: float) -> float</td>
    <td>Raise this integer to a given fractional power.</td>
  </tr>
  <tr>
    <td>sqrt</td>
    <td>fn(self) -> float</td>
    <td>Return the square root of a number.</td>
  </tr>
  <tr>
    <td>to_int</td>
    <td>fn(self) -> int</td>
    <td>Cast this number to an int type.</td>
  </tr>
  <tr>
    <td>to_bigint</td>
    <td>fn(self) -> bigint</td>
    <td>Cast this number to an bigint type.</td>
  </tr>
  <tr>
    <td>to_byte</td>
    <td>fn(self) -> byte</td>
    <td>Cast this number to a byte type.</td>
  </tr>
  <tr>
    <td>to_float</td>
    <td>fn(self) -> float</td>
    <td>Cast this number to an float type.</td>
  </tr>
  <tr>
    <td>abs</td>
    <td>fn(self) -> byte</td>
    <td>Returns this number's absolute value. Note: byte is unsigned, so this method will always return self.</td>
  </tr>
  <tr>
    <td>to_ascii</td>
    <td>fn(self) -> str</td>
    <td>Returns a string of length 1 containing this byte's ASCII representation.</td>
  </tr>
</table>
</details>

---

### `float`
A 64-bit floating point number. Conforms with `"binary64" IEEE 754-2008`.
<details>
<summary>Properties</summary>
<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>pow</td>
    <td>fn(self, power: int) -> float</td>
    <td>Raise this integer to a given power.</td>
  </tr>
  <tr>
    <td>powf</td>
    <td>fn(self, power: float) -> float</td>
    <td>Raise this integer to a given fractional power.</td>
  </tr>
  <tr>
    <td>sqrt</td>
    <td>fn(self) -> float</td>
    <td>Return the square root of a number.</td>
  </tr>
  <tr>
    <td>to_int</td>
    <td>fn(self) -> int</td>
    <td>Cast this number to an int type.</td>
  </tr>
  <tr>
    <td>to_bigint</td>
    <td>fn(self) -> bigint</td>
    <td>Cast this number to an bigint type.</td>
  </tr>
  <tr>
    <td>to_byte</td>
    <td>fn(self) -> byte</td>
    <td>Cast this number to a byte type.</td>
  </tr>
  <tr>
    <td>to_float</td>
    <td>fn(self) -> float</td>
    <td>Cast this number to an float type.</td>
  </tr>
  <tr>
    <td>abs</td>
    <td>fn(self) -> float</td>
    <td>Returns this number's absolute value.</td>
  </tr>
  <tr>
    <td>fpart</td>
    <td>fn(self) -> float</td>
    <td>Returns this number's decimal part (ie. 3.1415 -> 0.1415)</td>
  </tr>
  <tr>
    <td>ipart</td>
    <td>fn(self) -> float</td>
    <td>Returns this number's integer part (ie. 3.1415 -> 3.0)</td>
  </tr>
  <tr>
    <td>round</td>
    <td>fn(self) -> float</td>
    <td>Return this number rounded up at the half, as one would have learned in primary school.</td>
  </tr>
  <tr>
    <td>floor</td>
    <td>fn(self) -> float</td>
    <td>Returns this number floored to the nearest whole.</td>
  </tr>
  <tr>
    <td>ceil</td>
    <td>fn(self) -> float</td>
    <td>Returns this number rounded up to the nearest whole.</td>
  </tr>
</table>
</details>

---

### `str`
A UTF-8–encoded, growable string.
<details>
<summary>Properties</summary>
<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>len</td>
    <td>fn(self) -> int</td>
    <td>Returns the length of the string.</td>
  </tr>
  <tr>
    <td>substring</td>
    <td>fn(self, start: int, end: int) -> str</td>
    <td>Returns a copy of a string from start to end - 1.</td>
  </tr>
  <tr>
    <td>delete</td>
    <td>fn(self, start: int, end: int) -> str</td>
    <td>Returns a copy of a string, with characters from start to end - 1 removed.</td>
  </tr>
  <tr>
    <td>contains</td>
    <td>fn(self, substring: str) -> bool</td>
    <td>Returns whether a string contains a substring.</td>
  </tr>
  <tr>
    <td>index_of</td>
    <td>fn(self, substring: str) -> int?</td>
    <td>Returns the starting index of a substring, or nil if it is not present.</td>
  </tr>
  <tr>
    <td>inner_capacity</td>
    <td>fn(self) -> int</td>
    <td>Returns the size in bytes of the memory allocated to this string</td>
  </tr>
  <tr>
    <td>reverse</td>
    <td>fn(self) -> str</td>
    <td>Returns a copy of this string, reversed.</td>
  </tr>
  <tr>
    <td>insert</td>
    <td>fn(self, new_content: str, index: int) -> str</td>
    <td>Returns a new string, with the contents of new_content inserted at a given index.</td>
  </tr>
  <tr>
    <td>replace</td>
    <td>fn(self, pattern: str, replacement: str) -> str</td>
    <td>Returns a copy of this string with every occurrence of a given pattern replaced with another string.</td>
  </tr>
  <tr>
    <td>parse_int</td>
    <td>fn(self) -> int?</td>
    <td>Attempts to parse a base-10 integer from this string and store it in a 32 bit signed integer. Returns the result if successful, else nil.</td>
  </tr>
  <tr>
    <td>parse_int_radix</td>
    <td>fn(self, radix: int) -> int?</td>
    <td>Attempts to parse an integer from this string given a radix and store it in a 32 bit signed integer. Returns the result if successful, else nil.</td>
  </tr>
  <tr>
    <td>parse_bigint</td>
    <td>fn(self) -> bigint?</td>
    <td>Attempts to parse a base-10 integer from this string and store it in a 128 bit signed integer. Returns the result if successful, else nil.</td>
  </tr>
  <tr>
    <td>parse_bigint_radix</td>
    <td>fn(self, radix: int) -> bigint?</td>
    <td>Attempts to parse an integer from this string given a radix and store it in a 128 bit signed integer. Returns the result if successful, else nil.</td>
  </tr>
  <tr>
    <td>parse_bool</td>
    <td>fn(self) -> bool?</td>
    <td>Attempts to parse a bool from this string. Returns the result if successful, else nil.</td>
  </tr>
  <tr>
    <td>parse_float</td>
    <td>fn(self) -> float?</td>
    <td>Attempts to parse a float from this string. Returns the result if successful, else nil.</td>
  </tr>
  <tr>
    <td>parse_byte</td>
    <td>fn(self) -> byte?</td>
    <td>Attempts to parse a byte from this string. Returns the result if successful, else nil.</td>
  </tr>
  <tr>
    <td>split</td>
    <td>fn(self, index: int) -> [str, str]</td>
    <td>Split a string into two copies at a given index. If the index overflows, the second string will be empty.</td>
  </tr>
</table>
</details>

---

### `[T, K, A, *]`
A list tuple: the base of list, with added restrictions. Elements do not have to be of the same type. Once initialized, this list may never change size. 
<details>
<summary>Properties</summary>
<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>len</td>
    <td>fn(self) -> int</td>
    <td>Return the amount of elements in the list</td>
  </tr>
  <tr>
    <td>inner_capacity</td>
    <td>fn(self) -> int</td>
    <td>Return the number of elements already allocated for this list that can be used before the list has to resize.</td>
  </tr>
  <tr>
    <td>ensure_inner_capacity</td>
    <td>fn(self, min_capacity: int)</td>
    <td>Internally allocate enough memory to store at least length + min_capacity elements. There is no guarantee that the allocator only creates min_capacity, as it may optimize for your runtime usage pattern and allocate more than requested to speed up performance.</td>
  </tr>
</table>
</details>

---

### `[T...] & [T, T, T, *]`
A contiguous, growable array type. Extends `[T]` and inherits all of its methods.
<details>
<summary>Properties</summary>
<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>remove</td>
    <td>fn(self, index: int) -> T</td>
    <td>Removes the element at a given index from the list, and returns it.</td>
  </tr>
  <tr>
    <td>reverse</td>
    <td>fn(self)</td>
    <td>Reverses the list in-place.</td>
  </tr>
  <tr>
    <td>push</td>
    <td>fn(self, new_element: T)</td>
    <td>Pushes new_element to the end of the list.</td>
  </tr>
  <tr>
    <td>map</td>
    <td>fn(self, mapper: fn(T) -> K) -> [K...]</td>
    <td>Creates a new array with a copied length, maps each element (in order) of self to a new type K via many calls to mapper, and returns the result.</td>
  </tr>
  <tr>
    <td>filter</td>
    <td>fn(self, predicate: fn(T) -> bool) -> [T...]</td>
    <td>Creates a new array and conditionally copies elements from self based on the truthyness of the predicate.</td>
  </tr>
  <tr>
    <td>join</td>
    <td>fn(self, join: [T...]) -> [T...]</td>
    <td>Appends a list to the end of this list. Returns a reference to self.</td>
  </tr>
  <tr>
    <td>index_of</td>
    <td>fn(self, search: T) -> int?</td>
    <td>Searches for an element in this list. If found, returns the index; else, nil.</td>
  </tr>
</table>
</details>

---

### `bool`
Either `true` or `false`.

<details>
<summary>Properties</summary>
<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>to_str</td>
    <td>fn(self) -> str</td>
    <td>Returns a string representation including the function's bytecode name and location of state in memory (if present).</td>
  </tr>
</table>
</details>

---

### `function`
An abstraction to how the MScript interpreter calls procedures and subroutines. Every function has a type and properties.
<details>
<summary>Properties</summary>
<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>is_closure</td>
    <td>fn(self) -> bool</td>
    <td>Returns whether this function's body captures any outside variables and contributes to any external reference counting.</td>
  </tr>
  <tr>
    <td>to_str</td>
    <td>fn(self) -> str</td>
    <td>Returns a string representation including the function's bytecode name and location of state in memory (if present).</td>
  </tr>
</table>
</details>

---

## Optionals
_Will be added to the wiki soon!_
## Aliasing
_Will be added to the wiki soon!_
## Class Types
_Will be added to the wiki soon!_
