# MTBase64 DOCS

MTBase64 consists of a set of functions to handle encoded and decoded data in various stored forms.
<br>
This is accomplished by defining an alphabet/table object that is used by MTBase64 methods to encode and decode data.
<br>
<br>
All MTBase64 constants and methods are stored inside ```MTBase64``` namespace.
<br>
<br>
## List of MTBase64 Methods & Constants

### MTBase64 Constants
* [MTBase64::kDefaultBase64](#mtbase64kdefaultbase64)&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;&nbsp;&nbsp;
Standard Base64 alphabet
* [MTBase64::kUrlSafeBase64](#mtbase64kurlsafebase64)&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp;
URL safe Base64 alphabet

### MTBase64::IndexTable
 * [MTBase64::IndexTable](#mtbase64indextable-1)&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
Defines a Base64 alphabet/table object
 * [MTBase64::IndexTable.Lookup](#mtbase64indextablelookup)&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp;
Look ups the encoded byte
 * [MTBase64::IndexTable.ReverseLookup](#mtbase64indextablereverselookup)&emsp;&emsp;&ensp;&nbsp;
Look ups the decoded byte
 * [MTBase64::IndexTable.GetPadding](#mtbase64indextablegetpadding)&emsp;&emsp;&emsp;&emsp;&ensp;
Returns the defined padding value in the table object

### MTBase64 Container Methods
* [MTBase64::GetPaddingNum](#mtbase64getpaddingnum)&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp;&nbsp;
Returns number of prefix padding symbols in data
* [MTBase64::EncodeCTR](#mtbase64encodectr)&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp;
Encodes data inside a container
* [MTBase64::DecodeCTR](#mtbase64decodectr)&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp;
Decodes data inside a container

### MTBase64 Memory Methods
* [MTBase64::EncodeMem](#mtbase64encodemem)&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;
Encodes data inside memory pointer
* [MTBase64::DecodeMem](#mtbase64decodemem)&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;
Decodes data inside memory pointer

### MTBase64 Low-level Methods
* [MTBase64::ValidPaddedEncodedLength](#mtbase64validpaddedencodedlength)&emsp;&emsp;&nbsp;
Checks if the encoded data length with padding is valid
* [MTBase64::ValidUnpaddedEncodedLength](#mtbase64validunpaddedencodedlength)&emsp;
Checks if the encoded data length without padding is valid
* [MTBase64::GetEncodedLength](#mtbase64getencodedlength)&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;
Returns encoded length from data size
* [MTBase64::GetDecodedLength](#mtbase64getdecodedlength)&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;
Returns decoded length from data size

<br>

---

<br>

## Description of MTBase64 Methods & Constants

### MTBase64::kDefaultBase64
**Type**
> Constant
<br>

A table object containing the standard Base64 alphabet/table. As for all table objects, the table object is used in MTBase64 methods to encode and decode data stored in containers and raw C memory.
<br>
The alphabet table can be seen below.

| ID  | CHAR | ID | CHAR | ID | CHAR | ID | CHAR |
|-----|------|----|------|----|------|----|------|
| 0   | A    | 16 | Q    | 32 | g    | 48 | w    |
| 1   | B    | 17 | R    | 33 | h    | 49 | x    |
| 2   | C    | 18 | S    | 34 | i    | 50 | y    |
| 3   | D    | 19 | T    | 35 | j    | 51 | z    |
| 4   | E    | 20 | U    | 36 | k    | 52 | 0    |
| 5   | F    | 21 | V    | 37 | l    | 53 | 1    |
| 6   | G    | 22 | W    | 38 | m    | 54 | 2    |
| 7   | H    | 23 | X    | 39 | n    | 55 | 3    |
| 8   | I    | 24 | Y    | 40 | o    | 56 | 4    |
| 9   | J    | 25 | Z    | 41 | p    | 57 | 5    |
| 10  | K    | 26 | a    | 42 | q    | 58 | 6    |
| 11  | L    | 27 | b    | 43 | r    | 59 | 7    |
| 12  | M    | 28 | c    | 44 | s    | 60 | 8    |
| 13  | N    | 29 | d    | 45 | t    | 61 | 9    |
| 14  | O    | 30 | e    | 46 | u    | 62 | +    |
| 15  | P    | 31 | f    | 47 | v    | 63 | /    |
| PAD | =    |    |      |    |      |    |      |

### MTBase64::kUrlSafeBase64
**Type**
> Constant
<br>

A table object containing the Base64 format that is used in the URL.<br>
The alphabet can be seen below.
| ID  | CHAR | ID | CHAR | ID | CHAR | ID | CHAR |
|-----|------|----|------|----|------|----|------|
| 0   | A    | 16 | Q    | 32 | g    | 48 | w    |
| 1   | B    | 17 | R    | 33 | h    | 49 | x    |
| 2   | C    | 18 | S    | 34 | i    | 50 | y    |
| 3   | D    | 19 | T    | 35 | j    | 51 | z    |
| 4   | E    | 20 | U    | 36 | k    | 52 | 0    |
| 5   | F    | 21 | V    | 37 | l    | 53 | 1    |
| 6   | G    | 22 | W    | 38 | m    | 54 | 2    |
| 7   | H    | 23 | X    | 39 | n    | 55 | 3    |
| 8   | I    | 24 | Y    | 40 | o    | 56 | 4    |
| 9   | J    | 25 | Z    | 41 | p    | 57 | 5    |
| 10  | K    | 26 | a    | 42 | q    | 58 | 6    |
| 11  | L    | 27 | b    | 43 | r    | 59 | 7    |
| 12  | M    | 28 | c    | 44 | s    | 60 | 8    |
| 13  | N    | 29 | d    | 45 | t    | 61 | 9    |
| 14  | O    | 30 | e    | 46 | u    | 62 | -    |
| 15  | P    | 31 | f    | 47 | v    | 63 | _    |
| PAD | = (?)|    |      |    |      |    |      |

<br>

---

### MTBase64::IndexTable
**Type**
> Function (Constructor)<br>

**Args**
> const std::array<uint8_t, 64>& linear_table<br>
> uint8_t padding = 0x3D<br>

**Returns**
> &nbsp;<br>

**Raises**
> &nbsp;<br>


Constructs an ```MTBase64::IndexTable``` object from a ```std::array``` containing the Base64 table/alphabet; the Base64 alphabet should be encoded as shown [here](#mtbase64kdefaultbase64).<br>
The given alphabet needs to be a valid ```std::array<uint8_t, 64>```, where the nth element represents the nth index value, and where no duplicates occur.<br>
By giving the Base64 alphabet, the constructor generates a reverse look-up alphabet that is used for decoding.
<br><br>

### MTBase64::IndexTable.Lookup
**Type**
> Function<br>

**Args**
> uint8_t index<br>

**Returns**
> uint8_t<br>

**Raises**
> std::out_of_range<br>

Returns the value at the given index from the Base64 alphabet. If the value at the given index can't be found, a ```std::out_of_range``` exception is raised.
<br><br>

### MTBase64::IndexTable.ReverseLookup
**Type**
> Function<br>

**Args**
> uint8_t index<br>

**Returns**
> uint8_t<br>

**Raises**
> std::out_of_range<br>

Returns the value at the given index from the auto-generated reversed Base64 alphabet. If the value at the given index can't be found, an ```std::out_of_range``` exception is raised.
<br><br>

### MTBase64::IndexTable.GetPadding
**Type**
> Function<br>

**Args**
> &nbsp;<br>

**Returns**
> uint8_t<br>

**Raises**
> &nbsp;<br>

Returns the set padding byte in the ```MTBase64::IndexTable``` object.
<br><br>

---

### MTBase64::GetPaddingNum
**Type**
> Function<br>

**Args**
> const C& data<br>
> const IndexTable& table<br>

**Returns**
> uint8_t<br>

**Raises**
> std::out_of_range<br>

Returns the number of prefix padding bytes in the given data; the returned number is between 0 and 2. If the size of the given data is less than 2 elements, a ```std::out_of_range``` exception is raised.
<br><br>

### MTBase64::EncodeCTR
**Type**
> Function<br>

**Args**
> const Container&lt;T&gt;& input<br>
> const IndexTable& table<br>
> bool using_padding = true<br>

**Returns**
> Container&lt;T&gt;<br>

**Raises**
> &nbsp;<br>

Encodes the data stored inside the given container using the given Base64 alphabet inside an ```MTBase64::IndexTable``` object; note that the container type &lt;T&gt; needs to be an integer or char. Padded or unpadded Base64 encoding is set using the ```using_padding``` argument.
<br><br>

### MTBase64::DecodeCTR
**Type**
> Function<br>

**Args**
> const Container&lt;T&gt;& input<br>
> const IndexTable& table<br>
> bool using_padding = true<br>

**Returns**
> Container&lt;T&gt;<br>

**Raises**
> MTBase64::MTBase64Exception::kNotValidBase64<br>
> MTBase64::MTBase64Exception::kIllegalFunctionCall<br>

Decodes the data stored inside the given container using the given Base64 alphabet inside an ```MTBase64::IndexTable``` object. As with the ```MTBase64::EncodeCTR``` method, the container type needs to either be char or integer.<br>
When padding is set and no valid padding is found at the end of the given data sequence, an ```MTBase64::MTBase64Exception::kNotValidBase64``` exception is raised.<br>
If corrupted Base64 encoded data is given, ```MTBase64::MTBase64Exception::kIllegalFunctionCall``` is raised.
<br><br>

---

### MTBase64::EncodeMem
**Type**
> Function<br>

**Args**
> uint8_t* dest<br>
> const uint8_t* src<br>
> std::size_t src_len<br>
> const IndexTable& table<br>
> bool using_padding = true<br>

**Returns**
> &nbsp;<br>

**Raises**
> MTBase64::MTBase64Exception::kIllegalFunctionCall<br>

Encodes the input raw memory data stored inside the ```src``` parameter containing the size of ```src_len``` bytes. The encoded data is then stored inside the ```dest``` parameter. Note that ```dest``` needs to be pre-allocated with the correct size that can be calculated using the ```MTBase64::GetEncodedLength``` method.<br>
```MTBase64::MTBase64Exception::kIllegalFunctionCall``` exception is raised when the input data has a length of 0 bytes.
<br><br>

### MTBase64::DecodeMem
**Type**
> Function<br>

**Args**
> uint8_t* dest<br>
> const uint8_t* src<br>
> std::size_t src_len<br>
> const IndexTable& table<br>
> bool using_padding = true<br>

**Returns**
> &nbsp;<br>

**Raises**
> MTBase64::MTBase64Exception::kNotValidBase64<br>

Decodes the input encoded raw memory stored inside ```src```, containing the size of ```src_len``` bytes. The decoded data is then stored inside the ```dest``` parameter. Note that ```dest``` needs to be pre-allocated with the correct size that can be calculated using the ```MTBase64::GetDecodedLength``` method.<br>
```MTBase64::MTBase64Exception::kNotValidBase64``` exception is raised when a not valid size of input encoded data is given.
<br><br>

---

### MTBase64::ValidPaddedEncodedLength
**Type**
> Inline Function<br>

**Args**
> std::size_t encoded_length<br>

**Returns**
> bool<br>

**Raises**
> &nbsp;<br>

Checks if the given size of encoded Base64 data is valid when padding is being used.
<br><br>

### MTBase64::ValidUnpaddedEncodedLength
**Type**
> Inline Function<br>

**Args**
> std::size_t encoded_length<br>

**Returns**
> bool<br>

**Raises**
> &nbsp;<br>

Checks if the given size of encoded Base64 data is valid when padding is NOT being used.
<br><br>

### MTBase64::GetEncodedLength
**Type**
> Function<br>

**Args**
> std::size_t decoded_length<br>
> bool using_padding<br>

**Returns**
> std::size_t<br>

**Raises**
> &nbsp;<br>

Calculates and returns the size of the input raw data when encoded with or without used padding.
<br><br>

### MTBase64::GetDecodedLength
**Type**
> Function<br>

**Args**
> std::size_t encoded_length<br>
> bool using_padding<br>
> uint8_t padding_num = 0<br>

**Returns**
> std::size_t<br>

**Raises**
> MTBase64::MTBase64Exception::kNotValidBase64<br>
> MTBase64::MTBase64Exception::kIllegalFunctionCall<br>

Calculates and returns the size of the given encoded raw data when decoded with or without used padding.<br>
```MTBase64::MTBase64Exception::kIllegalFunctionCall``` is raised when ```padding_num``` is larger than 2 (non valid padding number) or when ```padding_num``` is set meanwhile padding isn't being used.<br>
```MTBase64::MTBase64Exception::kNotValidBase64``` is raised when the given size of the encoded data is not valid, with or without padding.