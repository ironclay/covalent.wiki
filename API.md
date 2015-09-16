# Core

# Serialization
Serialization is used to efficiently store or transmit data.

## Input
An interface for reading Java primitive types from a stream of bytes.

### Methods
* `readBoolean() : boolean`
* `readChar() : char`
* `readDouble() : double`
* `readFloat() : float`
* `readByte() : byte`
* `readShort() : short`
* `readInt() : int`
* `readLong() : long`
* `readUnsignedByte() : int`
* `readUnsignedShort() : int`
* `readUnsignedLong() : long`
* `readUTF() : CharSequence`
* `read(byte[]) : void`
* `read(byte[], int, int) : void`
* `skip(long) : void`

### Implementations
* `DataInputAdapter` - read from a `java.io.DataInput`
* `ByteArrayInput` - read from a `byte[]`
* `ByteBufferInput` - read from a `java.nio.ByteBuffer`
* `UnsafeInput`

## Output
An interface for writing Java primitive types to a stream of bytes.

### Methods
* `writeBoolean(boolean) : void`
* `writeChar(char) : void`
* `writeDouble(double) : void`
* `writeFloat(float) : void`
* `writeByte(int) : void`
* `writeShort(int) : void`
* `writeInt(long) : void`
* `writeLong(long) : void`
* `write(byte[]) : void`
* `write(byte[], int, int) : void`
* `writeUTF(CharSequence) : void`

### Implementations
* `DataOutputAdapter` - write to a `java.io.DataOutput`
* `ByteArrayOutput` - write to a `byte[]`
* `ByteBufferOutput` - write to a `java.nio.ByteBuffer`
* `UnsafeOutput`

## Serializer
An interface for converting an object to and from a stream of bytes.

* `read(Input) : T`
* `write(Output, T) : void`

### Out-of-the-box Implementations
* DOUBLE : `double`
* FLOAT : `float`
* BOOLEAN : `boolean`
* BYTE (uint8) : `byte`
* CHAR (uint16) : `char`
* SHORT (int16) : `short`
* UNSIGNED_SHORT (uint16) : `int`
* INTEGER (int32) : `int`
* UNSIGNED_INTEGER (uint32) : `long`
* LONG (int64) : `long`
* STRING_ASCII : `CharSequence`
* STRING_UTF8 : `CharSequence`
* STRING : `CharSequence`
* DATE : `java.util.Date`

#### Joda-Time
* DATE_TIME : `org.joda.time.DateTime`
* DATE_MIDNIGHT : `org.joda.time.DateMidnight`
* LOCAL_DATE : `org.joda.time.LocalDate`
* LOCAL_DATE_TIME : `org.joda.time.LocalDateTime`
* LOCAL_TIME : `org.joda.time.LocalTime`

#### Jackson
* JSON : `org.codehaus.jackson.JsonNode`

#### Jackson 2
* JSON : `com.fasterxml.jackson.databind.JsonNode`

#### Avro
Support for using Avro's binary encoding. It's compact and supports rich data structures.
* BINARY : `T`

# Messaging
Channels are used to transmit data between objects.

## InputChannel
A channel that can read objects.

### Methods
* `read() : T`
* `commit() : void`
* `rollback() : void`
* `getCount() : long`
* `getWaitTime() : long`

## OutputChannel
A channel that can write objects.

### Methods
* `write(T) : void`
* `flush() : void`
* `discard() : void`
* `getCount() : long`
* `getWaitTime() : long`

## Queue
An input and output channel used to transmit data betweens objects in the same container. It's typically backed by an in-memory blocking queue but could be optionally configured to overflow to disk.

### Methods
* `getSize() : int`
* `getCapacity() : int`
* `getInput() : InputChannel`
* `getOutput() : OutputChannel`

# Endpoints
Endpoints are used to connect to external systems (i.e. web services, messaging queues, databases, file systems).

## Endpoint
An object that encapsulates a connection.

### Methods
* `connect(URI) : void`
* `close() : void`

### Implementations
* File System
* Web Service
* Database
* Message Queue

#### File Systems
* HDFS
* FTP/SFTP
* S3

#### Databases
* JDBC

# Services
Services define the lifecycle for objects in a container.

## Service
### Methods
* `start() : void`
* `stop() : void`
* `pause() : void`
* `interrupt() : void`

## Consumer
An object that reads data from an endpoint.

## Producer
An object that writes data to an endpoint.

## Processor
An object that manipulates data. It receives data from a service, manipulates it and sends it to another service.

# Transactions
Transactions allow for data to be read from and written to endpoints as a single, atomic operation. Either all of the operations will complete or none of them. The consumers and producers that are participating in the transaction must be within the same container.