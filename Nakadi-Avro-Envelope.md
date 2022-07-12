# Nakadi Avro Envelope

Nakadi Avro Envelope enables to send binary events through Nakadi in a form of Avro schema defined envelopes consisting metadata and events.

# Nakadi Client

Every published events batch has to be wrapped in [PublishingBatch](https://github.com/zalando/nakadi/blob/master/core-common/src/main/resources/avro-schema/batch.publishing/batch.publishing.1.avsc). Every consumption batch comes wrapped in [ConsumptionBatch](https://github.com/zalando/nakadi/blob/master/core-common/src/main/resources/avro-schema/batch.consumption/batch.consumption.1.avsc).

The schemas can be loaded using https://nakadi.io/manual.html#/avro-schemas/name/versions_get. Name can be either `batch.publishing` or `batch.consumption`.

## Publishing

For publishing events, the event type with the schema type `avro_schema` has to be created first.

The client has to support the following mode of operation:
- the client instance is built during start up and should make sure that the event type has a schema which user defined. In order to fulfil the requirement, the client has to check the provided shema in Nakadi using the following [endpoint](https://nakadi.io/manual.html#/event-types/name/schemas_post*fetch) by providing the schema. In response it will receive the version of the schema if exists otherwise it should fail to start, because unknown schema is used.

- the returned version of the schema then has to be used in metadata `version` field.

## Consumption

## Java

In order to easy migrate and use binary format, the client can serialise pojo defined classes to Avro binary format using [Jackson extensions](https://github.com/FasterXML/jackson-dataformats-binary/tree/2.14/avro#writing-avro-data)

Example: 

``` Java
public class Employee
{
    public String name;
    public int age;
    public String[] emails;
    public Employee boss;
}

byte[] avroData = mapper.writer(schema)
   .writeValueAsBytes(empl);

Employee empl = mapper.reader(Employee.class)
   .with(schema)
   .readValue(avroData);

```
