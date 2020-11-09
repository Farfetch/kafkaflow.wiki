KafkaFlow provides a [Web API](https://www.nuget.org/packages/KafkaFlow.Admin.WebApi/) where you can get details about the kafkaflow consumers and perform several administration operations over them. This can be manually (for example, using [swagger](https://swagger.io) interface on https://localhost:5001/swagger) or by any other applications using the available endpoints. 
Furthermore, you can execute the operations publishing commands directly to the kafkaFlow admin topics using the class `AdminProducer`.

It is important to note that these operations will be done over all application instances, that means if you have 10 machines running your application, **one single POST** to pause a specific consumer will pause the consumer in **all** the machines.

## Configuring
Install the following packages:
* [KafkaFlow.Admin](https://www.nuget.org/packages/KafkaFlow.Admin/)
* [KafkaFlow.Admin.WebApi](https://www.nuget.org/packages/KafkaFlow.Admin.WebApi/)


```csharp
services.AddKafka(kafka => kafka
    .AddCluster(cluster => cluster
        .WithBrokers(new[] { "localhost:9092" })
        .EnableAdminMessages(
             "kafka-flow.admin"  // the admin topic
        )
    )
);
```
## Endpoints
![Endpoints](https://github.com/Farfetch/kafka-flow/blob/master/docs/consumer-flow.jpg)
## Consumers

### Pause
Pause all kafka consumers based on its name and groupId.

Endpoint

`POST /kafka-flow/groups/{groupId}/consumers/{consumerName}/pause`

Command
```csharp
var adminProducer = provider.GetService<IAdminProducer>();
adminProducer.ProduceAsync(new PauseConsumerByName { ConsumerName = consumerName });
```

### Resume
Resume all kafka consumers based on its name and groupId.

Endpoint

`POST /kafka-flow/groups/{groupId}/consumers/{consumerName}/resume`

Command
```csharp
var adminProducer = provider.GetService<IAdminProducer>();
adminProducer.ProduceAsync(new ResumeConsumerByName{ ConsumerName = consumerName });
```

### Restart
Restart all kafka consumers based on its name and groupId. This operation causes a partition rebalanced between the consumers.

Endpoint

`POST /kafka-flow/groups/{groupId}/consumers/{consumerName}/restart`

Command
```csharp
var adminProducer = provider.GetService<IAdminProducer>();
adminProducer.ProduceAsync(new RestartConsumerByName{ ConsumerName = "consumerName" });
```

### Reset Offsets
Reset the offset of all topics listening by the kafka consumers with the name and groupId informed. To achieve this, kafka flow needs to stop the consumers, search for the lowest offset value in each topic, commit the new offsets, and then to restart the consumers. By doing this, a rebalanced of partitions between consumers will happen and **all messages contained in the topics will be reprocessed.**

Endpoint

`POST /kafka-flow/groups/{groupId}/consumers/{consumerName}/reset-offsets`

Command
```csharp
var adminProducer = provider.GetService<IAdminProducer>();
adminProducer.ProduceAsync(new ResetConsumerOffset{ ConsumerName = "consumerName" });
```

### Rewind Offsets
Rewind the offset of all topics listening by the kafka consumers with the name and groupId informed. To achieve this, kafkaflow needs to stop the consumers, for each topic search for the offset value closest to the datetime informed, commit the new offsets, and then to restart the consumers. By doing this a rebalance of partitions between consumers will happen.

Endpoint

```
POST /kafka-flow/groups/{groupId}/consumers/{consumerName}/rewind-offsets-to-date

BODY
{
  "date": "2000-11-09T17:52:54.547Z"
}
 
```

Command
```csharp
var adminProducer = provider.GetService<IAdminProducer>();
adminProducer.ProduceAsync(new RewindConsumerOffsetToDateTime
{ 
   ConsumerName = "consumerName",
   DateTime = DateTime.Now
});
```
### Change Number of Worker 
Update the total of workers for the kafkaflow consumer with the name and groupId informed. This operation causes a partition rebalanced between the consumers.

Endpoint

```
POST /kafka-flow/groups/{groupId}/consumers/{consumerName}/change-worker-count

BODY
{
  "workerCount": 0
}
 
```

Command
```csharp
var adminProducer = provider.GetService<IAdminProducer>();
adminProducer.ProduceAsync(new ChangeConsumerWorkerCount
{ 
   ConsumerName = "consumerName",
   WorkerCount = 100
});
```

## Consumer Group

### Pause
Pause all kafka consumers based on its groupId.

Endpoint

`POST /kafka-flow/groups/{groupId}/pause`

Command
```csharp
var adminProducer = provider.GetService<IAdminProducer>();
adminProducer.ProduceAsync(new PauseConsumersByGroup{ GroupId = "groupId"});
```

### Resume
Resume all kafka consumers based on groupId.

Endpoint

`POST /kafka-flow/groups/{groupId}/resume`

Command
```csharp
var adminProducer = provider.GetService<IAdminProducer>();
adminProducer.ProduceAsync(new ResumeConsumersByGroup{ GroupId = "groupId"});

