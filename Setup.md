### .NET Core 2.1 and later using Hosted Service

```csharp
public static void Main(string[] args)
{
    Host
        .CreateDefaultBuilder(args)
        .ConfigureServices(
            (hostContext, services) =>
            {
                services
                    .AddKafkaFlowHostedService(
                        kafka => kafka
                            .UseConsoleLog()
                            .AddCluster(
                                cluster => cluster
                                    .WithBrokers(new[] { "localhost:9092" })
                                    .AddConsumer(
                                        consumer => consumer
                                            .Topic("sample-topic")
                                            .WithGroupId("sample-group")
                                            .WithBufferSize(100)
                                            .WithWorkersCount(10)
                                            .AddMiddlewares(
                                                middlewares => middlewares
                                                    .AddSerializer<NewtonsoftJsonMessageSerializer>()
                                                    .AddTypedHandlers(
                                                        handlers => handlers
                                                            .AddHandler<SampleMessageHandler>())
                                            )
                                    )
                                    .AddProducer(
                                        "producer-name",
                                        producer => producer
                                            .DefaultTopic("sample-topic")
                                            .AddMiddlewares(
                                                middlewares => middlewares
                                                    .AddSerializer<NewtonsoftJsonMessageSerializer>()
                                            )
                                    )
                            )
                    );
            })
        .Build()
        .Run();
}
```