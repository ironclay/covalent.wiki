# Core

# Serialization
Serialization is used to efficiently store or transmit data.

## Input
An interface for reading Java primitive types from a stream of bytes.

* `readBoolean() : boolean`
* `readChar() : char`
* `readDouble() : double`
* `readFloat() : float`
* `readInt8() : byte`
* `readInt16() : short`
* `readInt32() : int`
* `readInt64() : long`
* `readUInt8() : int`
* `readUInt16() : int`
* `readUInt32() : long`
* `readUTF() : CharSequence`
* `read(byte[]) : void`
* `read(byte[], int, int) : void`
* `skip(long) : void`

## Output
An interface for writing Java primitive types to a stream of bytes.

## Serializer
An interface for converting an object to and from a stream of bytes.

* `read(Input) : T`
* `write(Output, T) : long`

### Serializers
* DOUBLE : `double`
* FLOAT : `float`
* BOOLEAN : `boolean`
* BYTE (uint8) : `byte`
* CHAR (uint16) : `char`
* SHORT (int16) : `short`
* INTEGER (int32) : `int`
* UNSIGNED_INTEGER (uint32) : `long`
* LONG (int64) : `long`
* STRING_ASCII : `CharSequence`
* STRING_UTF8 : `CharSequence`
* STRING : `CharSequence`
* DATE : `java.util.Date`

### Joda-Time
* DATE_TIME : `org.joda.time.DateTime`
* DATE_MIDNIGHT : `org.joda.time.DateMidnight`
* LOCAL_DATE : `org.joda.time.LocalDate`
* LOCAL_DATE_TIME : `org.joda.time.LocalDateTime`
* LOCAL_TIME : `org.joda.time.LocalTime`

# Text

## Parsers

## Formatters