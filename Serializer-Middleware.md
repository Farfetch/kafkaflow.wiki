It's a middleware used to serialize and deserialize messages. Install the [KafkaFlow.Serializer](https://www.nuget.org/packages/KafkaFlow.Serializer/) package and add the `AddSerializer` extension method to your producer/consumer middlewares to use it. The method receives two classes as generic arguments. The first one must implement the `IMessageSerializer` interface. The second one must implement the `IMessageTypeResolver` interface. Both classes can be passed as a normal argument through a factory method too. A class that implements the `IMessageTypeResolver` is needed to instruct the middleware where to find the destination message type in the message metadata when consuming and where to store it when producing.

#### These packages provide some commonly used serialization algorithms

-   [KafkaFlow.Serializer.ProtoBuf](https://www.nuget.org/packages/KafkaFlow.Compressor.Gzip/)
-   [KafkaFlow.Serializer.Json](https://www.nuget.org/packages/KafkaFlow.Serializer.Json/)
-   [KafkaFlow.Serializer.NewtonsoftJson](https://www.nuget.org/packages/KafkaFlow.Serializer.NewtonsoftJson/)

```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddKafka(kafka => kafka
            .AddCluster(cluster => cluster
                .WithBrokers(new[] { "localhost:9092" })
                .AddProducer<ProductEventsProducer>(producer => producer
                    ...
                    .AddMiddlewares(middlewares => middlewares
                        ...
                        .AddSerializer<JsonMessageSerializer, YourTypeResolver>()
                        // or
                        .AddSerializer(
                            resolver => new JsonMessageSerializer(...),
                            resolver => new YourTypeResolver(...))
                        ...
                    )
                )
            )
        );
    }
}
```

### Sample of Type Resolver

```csharp
public class SampleMessageTypeResolver : IMessageTypeResolver
{
    private const string MessageType = "MessageType";

    public Type OnConsume(IMessageContext context)
    {
        var typeName = context.Headers.GetString(MessageType);

        return Type.GetType(typeName);
    }

    public void OnProduce(IMessageContext context)
    {
        context.Headers.SetString(
            MessageType,
            $"{context.Message.GetType().FullName}, {context.Message.GetType().Assembly.GetName().Name}");
    }
}
```
