# List of CONDITION Blocks

CONDITION Blocks are solvable. They solve the inputs to yield a boolean output.

These Blocks can be chained however wanted, they always can have their own type as an input along with any other [VALUE Block](). There are only a few exceptions for blocks.
***

## QUICK NAVIGATION
- [COMPARATIVE](#comparative)
  - [`==`](#-equals)
  - [`!=`](#-not-equals)
  - [`<`](#-less)
  - [`<=`](#-less-or-equals)
  - [`>`](#-greater)
  - [`>=`](#-greater-or-equals)
- [LOGICAL](#logical)
  - [`OR`](#or)
  - [`NOR`](#nor)
  - [`AND`](#and)
  - [`NAND`](#nand)
  - [`XOR`](#xor)
  - [`XNOR`](#xnor)
  - [`NOT`](#not)
***
***

## COMPARATIVE
### These types of CONDITION blocks, depending on the actual block, can have any or a few types as the inputs, but both inputs must have matching types, the operators that can be used in these blocks are all comparative, such as EQUALS, LESS, etc.
***

## `==` (EQUALS)
###### EQUALS Block<br/>
*Returns `true` if both inputs have the same value.*

### ⬦ `a`
>##### ALLOWED TYPES: `Any VALUE`
>###### **_Required_**
>
>The first input.

### ⬦ `b`
>##### ALLOWED TYPES: `Any VALUE`
>###### **_Required_**
>
>The second input.

#### *EXAMPLE*
```json
{
  "type": "==",
  "a": {
    "type": "COLOR",
    "r": 6,
    "g": 6,
    "b": 6
  },
  "b": 6
}
```
***

## `!=` (NOT EQUALS)
###### NOT EQUALS Block<br/>
*Returns `true` if both inputs have different values.*

### ⬦ `a`
>##### ALLOWED TYPES: `Any VALUE`
>###### **_Required_**
>
>The first input.

### ⬦ `b`
>##### ALLOWED TYPES: `Any VALUE`
>###### **_Required_**
>
>The second input.

#### *EXAMPLE*
```json
{
  "type": "!=",
  "a": "Apples",
  "b": "Oranges"
}
```
***

## `<` (LESS)
###### LESS Block<br/>
*Returns `true` if the value in `a` is less than the value in `b`.*

### ⬦ `a`
>##### ALLOWED TYPES: `Number`, [`Color`](/thedonciuxx/BrawlMapGen/wiki/BLOCKS-VALUE#color), [`MATH`](/thedonciuxx/BrawlMapGen/wiki/BLOCKS-VALUE#math)
>###### **_Required_**
>
>The first input.

### ⬦ `b`
>##### ALLOWED TYPES: `Number`, [`Color`](/thedonciuxx/BrawlMapGen/wiki/BLOCKS-VALUE#color), [`MATH`](/thedonciuxx/BrawlMapGen/wiki/BLOCKS-VALUE#math)
>###### **_Required_**
>
>The second input.

#### *EXAMPLE*
```json
{
  "type": "<",
  "a": 1,
  "b": 9
}
```
***

## `<=` (LESS OR EQUALS)
###### LESS OR EQUALS Block<br/>
*Returns `true` if the value in `a` is less than or equals to the value in `b`.*

### ⬦ `a`
>##### ALLOWED TYPES: `Number`, [`Color`](/thedonciuxx/BrawlMapGen/wiki/BLOCKS-VALUE#color), [`MATH`](/thedonciuxx/BrawlMapGen/wiki/BLOCKS-VALUE#math)
>###### **_Required_**
>
>The first input.

### ⬦ `b`
>##### ALLOWED TYPES: `Number`, [`Color`](/thedonciuxx/BrawlMapGen/wiki/BLOCKS-VALUE#color), [`MATH`](/thedonciuxx/BrawlMapGen/wiki/BLOCKS-VALUE#math)
>###### **_Required_**
>
>The second input.

#### *EXAMPLE*
```json
{
  "type": "<=",
  "a": -8,
  "b": -8
}
```
***

## `>` (GREATER)
###### GREATER Block<br/>
*Returns `true` if the value in `a` is greater than the value in `b`.*

### ⬦ `a`
>##### ALLOWED TYPES: `Number`, [`Color`](/thedonciuxx/BrawlMapGen/wiki/BLOCKS-VALUE#color), [`MATH`](/thedonciuxx/BrawlMapGen/wiki/BLOCKS-VALUE#math)
>###### **_Required_**
>
>The first input.

### ⬦ `b`
>##### ALLOWED TYPES: `Number`, [`Color`](/thedonciuxx/BrawlMapGen/wiki/BLOCKS-VALUE#color), [`MATH`](/thedonciuxx/BrawlMapGen/wiki/BLOCKS-VALUE#math)
>###### **_Required_**
>
>The second input.

#### *EXAMPLE*
```json
{
  "type": ">",
  "a": 16,
  "b": -2
}
```
***

## `>=` (GREATER OR EQUALS)
###### GREATER OR EQUALS Block<br/>
*Returns `true` if the value in `a` is greater than or equals to the value in `b`.*

### ⬦ `a`
>##### ALLOWED TYPES: `Number`, [`Color`](/thedonciuxx/BrawlMapGen/wiki/BLOCKS-VALUE#color), [`MATH`](/thedonciuxx/BrawlMapGen/wiki/BLOCKS-VALUE#math)
>###### **_Required_**
>
>The first input.

### ⬦ `b`
>##### ALLOWED TYPES: `Number`, [`Color`](/thedonciuxx/BrawlMapGen/wiki/BLOCKS-VALUE#color), [`MATH`](/thedonciuxx/BrawlMapGen/wiki/BLOCKS-VALUE#math)
>###### **_Required_**
>
>The second input.

#### *EXAMPLE*
```json
{
  "type": ">=",
  "a": 6,
  "b": 6
}
```
***
***

## LOGICAL
### These types of CONDITION blocks have 2 boolean inputs, the operators that can be used in these blocks are all logic-based, such as AND, OR, XNOR, etc.
***

## `OR`
###### OR Block<br/>
*Returns `true` if at least `a` or `b` is `true`.*

### ⬦ `a`
>##### ALLOWED TYPES: `Boolean`, [`LOGICAL`](#logical)
>###### **_Required_**
>
>The first input.

### ⬦ `b`
>##### ALLOWED TYPES: `Boolean`, [`LOGICAL`](#logical)
>###### **_Required_**
>
>The second input.

#### *EXAMPLE*
```json
{
  "type": "OR",
  "a": true,
  "b": false
}
```
***

## `NOR`
###### NOT OR Block<br/>
*Returns `true` if both `a` and `b` are `false`. Inverted [`OR`](#or) Block.*

### ⬦ `a`
>##### ALLOWED TYPES: `Boolean`, [`LOGICAL`](#logical)
>###### **_Required_**
>
>The first input.

### ⬦ `b`
>##### ALLOWED TYPES: `Boolean`, [`LOGICAL`](#logical)
>###### **_Required_**
>
>The second input.

#### *EXAMPLE*
```json
{
  "type": "NOR",
  "a": false,
  "b": false
}
```
***

## `AND`
###### AND Block<br/>
*Returns `true` if both `a` and `b` are `true`.*

### ⬦ `a`
>##### ALLOWED TYPES: `Boolean`, [`LOGICAL`](#logical)
>###### **_Required_**
>
>The first input.

### ⬦ `b`
>##### ALLOWED TYPES: `Boolean`, [`LOGICAL`](#logical)
>###### **_Required_**
>
>The second input.

#### *EXAMPLE*
```json
{
  "type": "AND",
  "a": true,
  "b": true
}
```
***

## `NAND`
###### NOT AND Block<br/>
*Returns `true` if at least one `a` or `b` is `false`. Inverted [`AND`](#and) Block.*

### ⬦ `a`
>##### ALLOWED TYPES: `Boolean`, [`LOGICAL`](#logical)
>###### **_Required_**
>
>The first input.

### ⬦ `b`
>##### ALLOWED TYPES: `Boolean`, [`LOGICAL`](#logical)
>###### **_Required_**
>
>The second input.

#### *EXAMPLE*
```json
{
  "type": "NAND",
  "a": false,
  "b": true
}
```
***

## `XOR`
###### EXCLUSIVE OR Block<br/>
*Returns `true` if only `a` and `b` is `true`. In other words: returns `true` when booleans don't match.*

### ⬦ `a`
>##### ALLOWED TYPES: `Boolean`, [`LOGICAL`](#logical)
>###### **_Required_**
>
>The first input.

### ⬦ `b`
>##### ALLOWED TYPES: `Boolean`, [`LOGICAL`](#logical)
>###### **_Required_**
>
>The second input.

#### *EXAMPLE*
```json
{
  "type": "NAND",
  "a": true,
  "b": false
}
```
***

## `XNOR`
###### NOT EXCLUSIVE OR Block<br/>
*Returns `true` if none or both `a` and `b` are `true`. In other words: returns `true` when booleans match. Inverted [`XOR`](#xor) Block.*

### ⬦ `a`
>##### ALLOWED TYPES: `Boolean`, [`LOGICAL`](#logical)
>###### **_Required_**
>
>The first input.

### ⬦ `b`
>##### ALLOWED TYPES: `Boolean`, [`LOGICAL`](#logical)
>###### **_Required_**
>
>The second input.

#### *EXAMPLE*
```json
{
  "type": "NAND",
  "a": false,
  "b": false
}
```
***

## `NOT`
###### NOT Block<br/>
*Returns `true` if `input` is `false`. Basically inverts the boolean.*

### ⬦ `input`
>##### ALLOWED TYPES: `Boolean`, [`LOGICAL`](#logical)
>###### **_Required_**
>
>The input of the NOT Block.

#### *EXAMPLE*
```json
{
  "type": "NOT",
  "input": false
}
```