The only new collection is a simple, `List<T>`-backed PriorityQueue.

### PriorityQueue
Useful for algorithms like A*, a priority queue takes an instance and an associated priority, and the new instance is automatically sorted into the queue by priority.

**_Usage:_**

```C#
PriorityQueue<QueuedType> priorityQueue = new PriorityQueue<QueuedType>(capacity);

QueuedType instanceA = new QueuedType();
QueuedType instanceB = new QueuedType();
QueuedType instanceC = new QueuedType();

priorityQueue.Enqueue(instanceA, 3);
priorityQueue.Enqueue(instanceB, 1);
priorityQueue.Enqueue(instanceC, 2);

QueuedType peekedInstanceB = priorityQueue.Peek();

QueuedType dequeuedInstanceB = priorityQueue.Dequeue();
QueuedType dequeuedInstanceC = priorityQueue.Dequeue();
QueuedType dequeuedInstanceA = priorityQueue.Dequeue();
```

[Back to table of contents](https://github.com/Slaktus/Tetra/wiki)