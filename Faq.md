# FAQ

## How can I control where a consumer starts?

When using a balanced consumer with `Subscribe` you can override the committed offsets in the OnPartitionsAssigned event, by modifying the default partition assignment before passing it to `Assign`.

By modifying the Offset you can start from a specific offset, the beginning/end of the partition or the last committed offset.

For example, to start from the beginning:
```csharp
consumer.OnPartitionsAssigned += (obj, partitions) => {
    Console.WriteLine($"Assigned partitions: [{string.Join(", ", partitions)}], member id: {consumer.MemberId}");
    var fromBeginning = partitions.Select(p => new TopicPartitionOffset(p.Topic, p.Partition, Offset.Beginning)).ToList();
    Console.WriteLine($"Updated assignment: [{string.Join(", ", fromBeginning)}]");
    consumer.Assign(fromBeginning);
};
```