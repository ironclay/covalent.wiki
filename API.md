# Core

# Serialization
Serialization is used to efficiently store or transmit data.

## Input
An interface for reading Java primitive types from a stream of bytes.

## Output
An interface for writing Java primitive types to a stream of bytes.

## Serializer
An interface for converting an object to and from a stream of bytes.

* `read(Input) : T`
* `write(Output, T) : long`

### Serializers
* DOUBLE
* FLOAT
* BOOLEAN
* BYTE (uint8)
* CHAR (uint16)
* SHORT (int16)
* INTEGER (int32)
* LONG (int64)
* STRING_ASCII
* STRING_UTF8
* STRING
* DATE
* LOCAL_DATE
* LOCAL_DATE_TIME
* LOCAL_TIME

# Text

## Parsers

## Formatters