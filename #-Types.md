## Built In Types
MScript has built in primitives for general computing, namely:
### `int`
A 32-bit signed integer. Endianness is not part of the spec.

### `bigint`
A 128-bit signed integer. Endianness is not part of the spec.

### `byte`
A 8-bit unsigned integer. Endianness is not part of the spec.

### `float`
A 64-bit floating point number. Conforms with `"binary64" IEEE 754-2008`.

### `str`
A UTF-8–encoded, growable string.

### `list`
A contiguous growable array type.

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
