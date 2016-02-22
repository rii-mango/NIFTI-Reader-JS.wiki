<a name="nifti"></a>
## nifti : <code>\*</code> &#124; <code>Object</code>
nifti

**Kind**: global variable  

* [nifti](#nifti) : <code>\*</code> &#124; <code>Object</code>
    * [.NIFTI1](#nifti.NIFTI1) : <code>function</code>
        * [new nifti.NIFTI1()](#new_nifti.NIFTI1_new)
        * [.readHeader(data)](#nifti.NIFTI1+readHeader)
        * [.toFormattedString()](#nifti.NIFTI1+toFormattedString) ⇒ <code>string</code>
        * [.getDatatypeCodeString(code)](#nifti.NIFTI1+getDatatypeCodeString) ⇒ <code>string</code>
        * [.getTransformCodeString(code)](#nifti.NIFTI1+getTransformCodeString) ⇒ <code>string</code>
        * [.getUnitsCodeString(code)](#nifti.NIFTI1+getUnitsCodeString) ⇒ <code>string</code>
        * [.getQformMat()](#nifti.NIFTI1+getQformMat) ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
        * [.convertNiftiQFormToNiftiSForm(qb, qc, qd, qx, qy, qz, dx, dy, dz, qfac)](#nifti.NIFTI1+convertNiftiQFormToNiftiSForm) ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
        * [.convertNiftiSFormToNEMA(R)](#nifti.NIFTI1+convertNiftiSFormToNEMA) ⇒ <code>string</code>
        * [.nifti_mat33_mul(A, B)](#nifti.NIFTI1+nifti_mat33_mul) ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
        * [.nifti_mat33_determ(R)](#nifti.NIFTI1+nifti_mat33_determ) ⇒ <code>number</code>
        * [.getExtensionLocation()](#nifti.NIFTI1+getExtensionLocation) ⇒ <code>number</code>
        * [.getExtensionSize(data)](#nifti.NIFTI1+getExtensionSize) ⇒ <code>number</code>
        * [.getExtensionCode(data)](#nifti.NIFTI1+getExtensionCode) ⇒ <code>number</code>
    * [.NIFTI2](#nifti.NIFTI2) : <code>function</code>
        * [new nifti.NIFTI2()](#new_nifti.NIFTI2_new)
        * [.getExtensionSize](#nifti.NIFTI2+getExtensionSize) ⇒ <code>number</code>
        * [.getExtensionCode](#nifti.NIFTI2+getExtensionCode) ⇒ <code>number</code>
        * [.getDatatypeCodeString](#nifti.NIFTI2+getDatatypeCodeString) ⇒ <code>string</code>
        * [.getTransformCodeString](#nifti.NIFTI2+getTransformCodeString) ⇒ <code>string</code>
        * [.getUnitsCodeString](#nifti.NIFTI2+getUnitsCodeString) ⇒ <code>string</code>
        * [.getQformMat](#nifti.NIFTI2+getQformMat) ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
        * [.convertNiftiQFormToNiftiSForm](#nifti.NIFTI2+convertNiftiQFormToNiftiSForm) ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
        * [.convertNiftiSFormToNEMA](#nifti.NIFTI2+convertNiftiSFormToNEMA) ⇒ <code>string</code>
        * [.nifti_mat33_mul](#nifti.NIFTI2+nifti_mat33_mul) ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
        * [.nifti_mat33_determ](#nifti.NIFTI2+nifti_mat33_determ) ⇒ <code>number</code>
        * [.readHeader(data)](#nifti.NIFTI2+readHeader)
        * [.toFormattedString()](#nifti.NIFTI2+toFormattedString) ⇒ <code>string</code>
        * [.getExtensionLocation()](#nifti.NIFTI2+getExtensionLocation) ⇒ <code>number</code>
    * [.isNIFTI1(data)](#nifti.isNIFTI1) ⇒ <code>boolean</code>
    * [.isNIFTI2(data)](#nifti.isNIFTI2) ⇒ <code>boolean</code>
    * [.isNIFTI(data)](#nifti.isNIFTI) ⇒ <code>boolean</code>
    * [.isCompressed(data)](#nifti.isCompressed) ⇒ <code>boolean</code>
    * [.decompress(data)](#nifti.decompress) ⇒ <code>ArrayBuffer</code>
    * [.readHeader(data)](#nifti.readHeader) ⇒ <code>[NIFTI1](#nifti.NIFTI1)</code> &#124; <code>[NIFTI2](#nifti.NIFTI2)</code> &#124; <code>null</code>
    * [.hasExtension(header)](#nifti.hasExtension) ⇒ <code>boolean</code>
    * [.readImage(header, data)](#nifti.readImage) ⇒ <code>ArrayBuffer</code>
    * [.readExtension(header, data)](#nifti.readExtension) ⇒ <code>ArrayBuffer</code>
    * [.readExtensionData(header, data)](#nifti.readExtensionData) ⇒ <code>ArrayBuffer</code>

<a name="nifti.NIFTI1"></a>
### nifti.NIFTI1 : <code>function</code>
**Kind**: static class of <code>[nifti](#nifti)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| littleEndian | <code>boolean</code> |  |
| dim_info | <code>number</code> |  |
| dims | <code>Array.&lt;number&gt;</code> | image dimensions |
| intent_p1 | <code>number</code> |  |
| intent_p2 | <code>number</code> |  |
| intent_p3 | <code>number</code> |  |
| intent_code | <code>number</code> |  |
| datatypeCode | <code>number</code> |  |
| numBitsPerVoxel | <code>number</code> |  |
| slice_start | <code>number</code> |  |
| slice_end | <code>number</code> |  |
| slice_code | <code>number</code> |  |
| pixDims | <code>Array.&lt;number&gt;</code> | voxel dimensions |
| vox_offset | <code>number</code> |  |
| scl_slope | <code>number</code> |  |
| scl_inter | <code>number</code> |  |
| xyzt_units | <code>number</code> |  |
| cal_max | <code>number</code> |  |
| cal_min | <code>number</code> |  |
| slice_duration | <code>number</code> |  |
| toffset | <code>number</code> |  |
| description | <code>string</code> |  |
| aux_file | <code>string</code> |  |
| intent_name | <code>string</code> |  |
| qform_code | <code>number</code> |  |
| sform_code | <code>number</code> |  |
| quatern_b | <code>number</code> |  |
| quatern_c | <code>number</code> |  |
| quatern_d | <code>number</code> |  |
| quatern_x | <code>number</code> |  |
| quatern_y | <code>number</code> |  |
| quatern_z | <code>number</code> |  |
| affine | <code>Array.&lt;Array.&lt;number&gt;&gt;</code> |  |
| magic | <code>string</code> |  |
| isHDR | <code>boolean</code> | if hdr/img format |
| extensionFlag | <code>Array.&lt;number&gt;</code> |  |
| extensionSize | <code>number</code> |  |
| extensionCode | <code>number</code> |  |


* [.NIFTI1](#nifti.NIFTI1) : <code>function</code>
    * [new nifti.NIFTI1()](#new_nifti.NIFTI1_new)
    * [.readHeader(data)](#nifti.NIFTI1+readHeader)
    * [.toFormattedString()](#nifti.NIFTI1+toFormattedString) ⇒ <code>string</code>
    * [.getDatatypeCodeString(code)](#nifti.NIFTI1+getDatatypeCodeString) ⇒ <code>string</code>
    * [.getTransformCodeString(code)](#nifti.NIFTI1+getTransformCodeString) ⇒ <code>string</code>
    * [.getUnitsCodeString(code)](#nifti.NIFTI1+getUnitsCodeString) ⇒ <code>string</code>
    * [.getQformMat()](#nifti.NIFTI1+getQformMat) ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
    * [.convertNiftiQFormToNiftiSForm(qb, qc, qd, qx, qy, qz, dx, dy, dz, qfac)](#nifti.NIFTI1+convertNiftiQFormToNiftiSForm) ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
    * [.convertNiftiSFormToNEMA(R)](#nifti.NIFTI1+convertNiftiSFormToNEMA) ⇒ <code>string</code>
    * [.nifti_mat33_mul(A, B)](#nifti.NIFTI1+nifti_mat33_mul) ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
    * [.nifti_mat33_determ(R)](#nifti.NIFTI1+nifti_mat33_determ) ⇒ <code>number</code>
    * [.getExtensionLocation()](#nifti.NIFTI1+getExtensionLocation) ⇒ <code>number</code>
    * [.getExtensionSize(data)](#nifti.NIFTI1+getExtensionSize) ⇒ <code>number</code>
    * [.getExtensionCode(data)](#nifti.NIFTI1+getExtensionCode) ⇒ <code>number</code>

<a name="new_nifti.NIFTI1_new"></a>
#### new nifti.NIFTI1()
The NIFTI1 constructor.

<a name="nifti.NIFTI1+readHeader"></a>
#### niftI1.readHeader(data)
Reads the header data.

**Kind**: instance method of <code>[NIFTI1](#nifti.NIFTI1)</code>  

| Param | Type |
| --- | --- |
| data | <code>ArrayBuffer</code> | 

<a name="nifti.NIFTI1+toFormattedString"></a>
#### niftI1.toFormattedString() ⇒ <code>string</code>
Returns a formatted string of header fields.

**Kind**: instance method of <code>[NIFTI1](#nifti.NIFTI1)</code>  
<a name="nifti.NIFTI1+getDatatypeCodeString"></a>
#### niftI1.getDatatypeCodeString(code) ⇒ <code>string</code>
Returns a human-readable string of datatype.

**Kind**: instance method of <code>[NIFTI1](#nifti.NIFTI1)</code>  

| Param | Type |
| --- | --- |
| code | <code>number</code> | 

<a name="nifti.NIFTI1+getTransformCodeString"></a>
#### niftI1.getTransformCodeString(code) ⇒ <code>string</code>
Returns a human-readable string of transform type.

**Kind**: instance method of <code>[NIFTI1](#nifti.NIFTI1)</code>  

| Param | Type |
| --- | --- |
| code | <code>number</code> | 

<a name="nifti.NIFTI1+getUnitsCodeString"></a>
#### niftI1.getUnitsCodeString(code) ⇒ <code>string</code>
Returns a human-readable string of spatial and temporal units.

**Kind**: instance method of <code>[NIFTI1](#nifti.NIFTI1)</code>  

| Param | Type |
| --- | --- |
| code | <code>number</code> | 

<a name="nifti.NIFTI1+getQformMat"></a>
#### niftI1.getQformMat() ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
Returns the qform matrix.

**Kind**: instance method of <code>[NIFTI1](#nifti.NIFTI1)</code>  
<a name="nifti.NIFTI1+convertNiftiQFormToNiftiSForm"></a>
#### niftI1.convertNiftiQFormToNiftiSForm(qb, qc, qd, qx, qy, qz, dx, dy, dz, qfac) ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
Converts qform to an affine.  (See http://nifti.nimh.nih.gov/pub/dist/src/niftilib/nifti1_io.c)

**Kind**: instance method of <code>[NIFTI1](#nifti.NIFTI1)</code>  

| Param | Type |
| --- | --- |
| qb | <code>number</code> | 
| qc | <code>number</code> | 
| qd | <code>number</code> | 
| qx | <code>number</code> | 
| qy | <code>number</code> | 
| qz | <code>number</code> | 
| dx | <code>number</code> | 
| dy | <code>number</code> | 
| dz | <code>number</code> | 
| qfac | <code>number</code> | 

<a name="nifti.NIFTI1+convertNiftiSFormToNEMA"></a>
#### niftI1.convertNiftiSFormToNEMA(R) ⇒ <code>string</code>
Converts sform to an orientation string (e.g., XYZ+--).  (See http://nifti.nimh.nih.gov/pub/dist/src/niftilib/nifti1_io.c)

**Kind**: instance method of <code>[NIFTI1](#nifti.NIFTI1)</code>  

| Param | Type |
| --- | --- |
| R | <code>Array.&lt;Array.&lt;number&gt;&gt;</code> | 

<a name="nifti.NIFTI1+nifti_mat33_mul"></a>
#### niftI1.nifti_mat33_mul(A, B) ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
Multiplies two 3x3 matrices.  (See http://nifti.nimh.nih.gov/pub/dist/src/niftilib/nifti1_io.c)

**Kind**: instance method of <code>[NIFTI1](#nifti.NIFTI1)</code>  

| Param | Type |
| --- | --- |
| A | <code>Array.&lt;Array.&lt;number&gt;&gt;</code> | 
| B | <code>Array.&lt;Array.&lt;number&gt;&gt;</code> | 

<a name="nifti.NIFTI1+nifti_mat33_determ"></a>
#### niftI1.nifti_mat33_determ(R) ⇒ <code>number</code>
Returns the determinant of a 3x3 matrix.  (See http://nifti.nimh.nih.gov/pub/dist/src/niftilib/nifti1_io.c)

**Kind**: instance method of <code>[NIFTI1](#nifti.NIFTI1)</code>  

| Param | Type |
| --- | --- |
| R | <code>Array.&lt;Array.&lt;number&gt;&gt;</code> | 

<a name="nifti.NIFTI1+getExtensionLocation"></a>
#### niftI1.getExtensionLocation() ⇒ <code>number</code>
Returns the byte index of the extension.

**Kind**: instance method of <code>[NIFTI1](#nifti.NIFTI1)</code>  
<a name="nifti.NIFTI1+getExtensionSize"></a>
#### niftI1.getExtensionSize(data) ⇒ <code>number</code>
Returns the extension size.

**Kind**: instance method of <code>[NIFTI1](#nifti.NIFTI1)</code>  

| Param | Type |
| --- | --- |
| data | <code>DataView</code> | 

<a name="nifti.NIFTI1+getExtensionCode"></a>
#### niftI1.getExtensionCode(data) ⇒ <code>number</code>
Returns the extension code.

**Kind**: instance method of <code>[NIFTI1](#nifti.NIFTI1)</code>  

| Param | Type |
| --- | --- |
| data | <code>DataView</code> | 

<a name="nifti.NIFTI2"></a>
### nifti.NIFTI2 : <code>function</code>
**Kind**: static class of <code>[nifti](#nifti)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| littleEndian | <code>boolean</code> |  |
| dim_info | <code>number</code> |  |
| dims | <code>Array.&lt;number&gt;</code> | image dimensions |
| intent_p1 | <code>number</code> |  |
| intent_p2 | <code>number</code> |  |
| intent_p3 | <code>number</code> |  |
| intent_code | <code>number</code> |  |
| datatypeCode | <code>number</code> |  |
| numBitsPerVoxel | <code>number</code> |  |
| slice_start | <code>number</code> |  |
| slice_end | <code>number</code> |  |
| slice_code | <code>number</code> |  |
| pixDims | <code>Array.&lt;number&gt;</code> | voxel dimensions |
| vox_offset | <code>number</code> |  |
| scl_slope | <code>number</code> |  |
| scl_inter | <code>number</code> |  |
| xyzt_units | <code>number</code> |  |
| cal_max | <code>number</code> |  |
| cal_min | <code>number</code> |  |
| slice_duration | <code>number</code> |  |
| toffset | <code>number</code> |  |
| description | <code>string</code> |  |
| aux_file | <code>string</code> |  |
| intent_name | <code>string</code> |  |
| qform_code | <code>number</code> |  |
| sform_code | <code>number</code> |  |
| quatern_b | <code>number</code> |  |
| quatern_c | <code>number</code> |  |
| quatern_d | <code>number</code> |  |
| quatern_x | <code>number</code> |  |
| quatern_y | <code>number</code> |  |
| quatern_z | <code>number</code> |  |
| affine | <code>Array.&lt;Array.&lt;number&gt;&gt;</code> |  |
| magic | <code>string</code> |  |
| extensionFlag | <code>Array.&lt;number&gt;</code> |  |


* [.NIFTI2](#nifti.NIFTI2) : <code>function</code>
    * [new nifti.NIFTI2()](#new_nifti.NIFTI2_new)
    * [.getExtensionSize](#nifti.NIFTI2+getExtensionSize) ⇒ <code>number</code>
    * [.getExtensionCode](#nifti.NIFTI2+getExtensionCode) ⇒ <code>number</code>
    * [.getDatatypeCodeString](#nifti.NIFTI2+getDatatypeCodeString) ⇒ <code>string</code>
    * [.getTransformCodeString](#nifti.NIFTI2+getTransformCodeString) ⇒ <code>string</code>
    * [.getUnitsCodeString](#nifti.NIFTI2+getUnitsCodeString) ⇒ <code>string</code>
    * [.getQformMat](#nifti.NIFTI2+getQformMat) ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
    * [.convertNiftiQFormToNiftiSForm](#nifti.NIFTI2+convertNiftiQFormToNiftiSForm) ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
    * [.convertNiftiSFormToNEMA](#nifti.NIFTI2+convertNiftiSFormToNEMA) ⇒ <code>string</code>
    * [.nifti_mat33_mul](#nifti.NIFTI2+nifti_mat33_mul) ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
    * [.nifti_mat33_determ](#nifti.NIFTI2+nifti_mat33_determ) ⇒ <code>number</code>
    * [.readHeader(data)](#nifti.NIFTI2+readHeader)
    * [.toFormattedString()](#nifti.NIFTI2+toFormattedString) ⇒ <code>string</code>
    * [.getExtensionLocation()](#nifti.NIFTI2+getExtensionLocation) ⇒ <code>number</code>

<a name="new_nifti.NIFTI2_new"></a>
#### new nifti.NIFTI2()
The NIFTI2 constructor.

<a name="nifti.NIFTI2+getExtensionSize"></a>
#### niftI2.getExtensionSize ⇒ <code>number</code>
Returns the extension size.

**Kind**: instance property of <code>[NIFTI2](#nifti.NIFTI2)</code>  

| Param | Type |
| --- | --- |
| data | <code>DataView</code> | 

<a name="nifti.NIFTI2+getExtensionCode"></a>
#### niftI2.getExtensionCode ⇒ <code>number</code>
Returns the extension code.

**Kind**: instance property of <code>[NIFTI2](#nifti.NIFTI2)</code>  

| Param | Type |
| --- | --- |
| data | <code>DataView</code> | 

<a name="nifti.NIFTI2+getDatatypeCodeString"></a>
#### niftI2.getDatatypeCodeString ⇒ <code>string</code>
Returns a human-readable string of datatype.

**Kind**: instance property of <code>[NIFTI2](#nifti.NIFTI2)</code>  

| Param | Type |
| --- | --- |
| code | <code>number</code> | 

<a name="nifti.NIFTI2+getTransformCodeString"></a>
#### niftI2.getTransformCodeString ⇒ <code>string</code>
Returns a human-readable string of transform type.

**Kind**: instance property of <code>[NIFTI2](#nifti.NIFTI2)</code>  

| Param | Type |
| --- | --- |
| code | <code>number</code> | 

<a name="nifti.NIFTI2+getUnitsCodeString"></a>
#### niftI2.getUnitsCodeString ⇒ <code>string</code>
Returns a human-readable string of spatial and temporal units.

**Kind**: instance property of <code>[NIFTI2](#nifti.NIFTI2)</code>  

| Param | Type |
| --- | --- |
| code | <code>number</code> | 

<a name="nifti.NIFTI2+getQformMat"></a>
#### niftI2.getQformMat ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
Returns the qform matrix.

**Kind**: instance property of <code>[NIFTI2](#nifti.NIFTI2)</code>  
<a name="nifti.NIFTI2+convertNiftiQFormToNiftiSForm"></a>
#### niftI2.convertNiftiQFormToNiftiSForm ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
Converts qform to an affine.  (See http://nifti.nimh.nih.gov/pub/dist/src/niftilib/nifti1_io.c)

**Kind**: instance property of <code>[NIFTI2](#nifti.NIFTI2)</code>  

| Param | Type |
| --- | --- |
| qb | <code>number</code> | 
| qc | <code>number</code> | 
| qd | <code>number</code> | 
| qx | <code>number</code> | 
| qy | <code>number</code> | 
| qz | <code>number</code> | 
| dx | <code>number</code> | 
| dy | <code>number</code> | 
| dz | <code>number</code> | 
| qfac | <code>number</code> | 

<a name="nifti.NIFTI2+convertNiftiSFormToNEMA"></a>
#### niftI2.convertNiftiSFormToNEMA ⇒ <code>string</code>
Converts sform to an orientation string (e.g., XYZ+--).  (See http://nifti.nimh.nih.gov/pub/dist/src/niftilib/nifti1_io.c)

**Kind**: instance property of <code>[NIFTI2](#nifti.NIFTI2)</code>  

| Param | Type |
| --- | --- |
| R | <code>Array.&lt;Array.&lt;number&gt;&gt;</code> | 

<a name="nifti.NIFTI2+nifti_mat33_mul"></a>
#### niftI2.nifti_mat33_mul ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
Multiplies two 3x3 matrices.  (See http://nifti.nimh.nih.gov/pub/dist/src/niftilib/nifti1_io.c)

**Kind**: instance property of <code>[NIFTI2](#nifti.NIFTI2)</code>  

| Param | Type |
| --- | --- |
| A | <code>Array.&lt;Array.&lt;number&gt;&gt;</code> | 
| B | <code>Array.&lt;Array.&lt;number&gt;&gt;</code> | 

<a name="nifti.NIFTI2+nifti_mat33_determ"></a>
#### niftI2.nifti_mat33_determ ⇒ <code>number</code>
Returns the determinant of a 3x3 matrix.  (See http://nifti.nimh.nih.gov/pub/dist/src/niftilib/nifti1_io.c)

**Kind**: instance property of <code>[NIFTI2](#nifti.NIFTI2)</code>  

| Param | Type |
| --- | --- |
| R | <code>Array.&lt;Array.&lt;number&gt;&gt;</code> | 

<a name="nifti.NIFTI2+readHeader"></a>
#### niftI2.readHeader(data)
Reads the header data.

**Kind**: instance method of <code>[NIFTI2](#nifti.NIFTI2)</code>  

| Param | Type |
| --- | --- |
| data | <code>ArrayBuffer</code> | 

<a name="nifti.NIFTI2+toFormattedString"></a>
#### niftI2.toFormattedString() ⇒ <code>string</code>
Returns a formatted string of header fields.

**Kind**: instance method of <code>[NIFTI2](#nifti.NIFTI2)</code>  
<a name="nifti.NIFTI2+getExtensionLocation"></a>
#### niftI2.getExtensionLocation() ⇒ <code>number</code>
Returns the byte index of the extension.

**Kind**: instance method of <code>[NIFTI2](#nifti.NIFTI2)</code>  
<a name="nifti.isNIFTI1"></a>
### nifti.isNIFTI1(data) ⇒ <code>boolean</code>
Returns true if this data represents a NIFTI-1 header.

**Kind**: static method of <code>[nifti](#nifti)</code>  

| Param | Type |
| --- | --- |
| data | <code>ArrayBuffer</code> | 

<a name="nifti.isNIFTI2"></a>
### nifti.isNIFTI2(data) ⇒ <code>boolean</code>
Returns true if this data represents a NIFTI-2 header.

**Kind**: static method of <code>[nifti](#nifti)</code>  

| Param | Type |
| --- | --- |
| data | <code>ArrayBuffer</code> | 

<a name="nifti.isNIFTI"></a>
### nifti.isNIFTI(data) ⇒ <code>boolean</code>
Returns true if this data represents a NIFTI header.

**Kind**: static method of <code>[nifti](#nifti)</code>  

| Param | Type |
| --- | --- |
| data | <code>ArrayBuffer</code> | 

<a name="nifti.isCompressed"></a>
### nifti.isCompressed(data) ⇒ <code>boolean</code>
Returns true if this data is GZIP compressed.

**Kind**: static method of <code>[nifti](#nifti)</code>  

| Param | Type |
| --- | --- |
| data | <code>ArrayBuffer</code> | 

<a name="nifti.decompress"></a>
### nifti.decompress(data) ⇒ <code>ArrayBuffer</code>
Returns decompressed data.

**Kind**: static method of <code>[nifti](#nifti)</code>  

| Param | Type |
| --- | --- |
| data | <code>ArrayBuffer</code> | 

<a name="nifti.readHeader"></a>
### nifti.readHeader(data) ⇒ <code>[NIFTI1](#nifti.NIFTI1)</code> &#124; <code>[NIFTI2](#nifti.NIFTI2)</code> &#124; <code>null</code>
Reads and returns the header object.

**Kind**: static method of <code>[nifti](#nifti)</code>  

| Param | Type |
| --- | --- |
| data | <code>ArrayBuffer</code> | 

<a name="nifti.hasExtension"></a>
### nifti.hasExtension(header) ⇒ <code>boolean</code>
Returns true if this header contains an extension.

**Kind**: static method of <code>[nifti](#nifti)</code>  

| Param | Type |
| --- | --- |
| header | <code>[NIFTI1](#nifti.NIFTI1)</code> &#124; <code>[NIFTI2](#nifti.NIFTI2)</code> | 

<a name="nifti.readImage"></a>
### nifti.readImage(header, data) ⇒ <code>ArrayBuffer</code>
Returns the image data.

**Kind**: static method of <code>[nifti](#nifti)</code>  

| Param | Type |
| --- | --- |
| header | <code>[NIFTI1](#nifti.NIFTI1)</code> &#124; <code>[NIFTI2](#nifti.NIFTI2)</code> | 
| data | <code>ArrayBuffer</code> | 

<a name="nifti.readExtension"></a>
### nifti.readExtension(header, data) ⇒ <code>ArrayBuffer</code>
Returns the extension data (including extension header).

**Kind**: static method of <code>[nifti](#nifti)</code>  

| Param | Type |
| --- | --- |
| header | <code>[NIFTI1](#nifti.NIFTI1)</code> &#124; <code>[NIFTI2](#nifti.NIFTI2)</code> | 
| data | <code>ArrayBuffer</code> | 

<a name="nifti.readExtensionData"></a>
### nifti.readExtensionData(header, data) ⇒ <code>ArrayBuffer</code>
Returns the extension data.

**Kind**: static method of <code>[nifti](#nifti)</code>  

| Param | Type |
| --- | --- |
| header | <code>[NIFTI1](#nifti.NIFTI1)</code> &#124; <code>[NIFTI2](#nifti.NIFTI2)</code> | 
| data | <code>ArrayBuffer</code> | 

