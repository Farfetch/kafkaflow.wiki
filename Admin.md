KafkaFlow provides a [Web API](https://www.nuget.org/packages/KafkaFlow.Admin.WebApi//) where you can get details about your consumers/groups. Furthermore, you will be able to do several administration operations over them. This can be done manually (for example, using [swagger](https://swagger.io) interface) or by code using the C# clientSDK. It is important to note that these web API operations will be done over all application instances, that means if you have 10 machines running your application, a single POST to pause a specific consumer will pause the consumer in all the machines.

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

