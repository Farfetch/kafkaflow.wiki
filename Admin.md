KafkaFlow provides a [Web API](https://www.nuget.org/packages/KafkaFlow.Admin.WebApi//) where you can get details about your consumers/groups and do several administration operations over them. This can be manually (for example, using [swagger](https://swagger.io) interface on https://localhost:5001/swagger) or by any other applications using the available endpoints. 
Furthermore, you can perform administration operations using the class `AdminProducer`, which will publish commands directly to the kafkaFlow admin topics.

It is important to note that these operations will be done over all application instances, that means if you have 10 machines running your application, **one single POST** to pause a specific consumer will pause the consumer in **all **the machines.

## Configuring
```csharp
services.AddKafka(kafka => kafka
    .AddCluster(cluster => cluster
        .WithBrokers(new[] { "localhost:9092" })
        .EnableAdminMessages("kafka-flow.admin", Guid.NewGuid().ToString())
        .AddProducer(
             producerName,
             producer => producer
                  .DefaultTopic("test-topic")
                  .AddMiddlewares(
                      middlewares => middlewares
                      .AddSerializer<ProtobufMessageSerializer>()
                      .AddCompressor<GzipMessageCompressor>()
                   )
                   .WithAcks(Acks.All)
        )
    )
);
```
## WEB API - Endpoints

## Consumers

### Pause

### Resume

### Restart

### Reset Offsets

### Rewind Offsets

### Update Number of Worker 

## Consumer Group

### Pause

### Resume

