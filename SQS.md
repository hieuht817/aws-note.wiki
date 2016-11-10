## GUI
https://aws.amazon.com/console/
web-based
setup and manage

## Queue Requests
- Simple Interface

### Basic Message Ops
- SendMessage
- ReceiveMessage
- DeleteMessage
- ChangeMessageVisibility

### Batch Message Ops
- SendMessageBatch
- DeleteMessageBatch
- ChangeMessageVisibilityBatch

### Basic Queue Management
- CreateQueue
- ListQueue
- DeleteQueue
- PurgeQueue

### Advanced Queue Management
- SetQueueAttributes
- GetQueueAttributes
- AddPermission
- RemovePermission
- ListDeadLetterSourceQueues

## Message Lifecycle
- client SendMessage to a queue
- a worker ReceiveMessage
- the message is reserved for the worker until timeout
- if the worker does successfully, call DeleteMessage
- if fail, wait to timeout
- if fail a specific number of times -> Dead Letter Queue

## Functionality
- unlimited number of queues, messages
- any region
- max payload: 256KB of text. For larger use Extended Client (S3 based)
- 64KB cost 1 request
- max batch: 10 messages or 256KB
- 1 batch cost = single message
- Long pulling: when queue is empty, wait up to 20s.
- msgs live up to 14 days in queue
- ChangeMessageVisibility: reset "lock" timeout
- securely shared queues
- combine to SNS -> fanout
- stuck msgs -> Dead Letter Queues 

### With other AWS services
- Work Queues
- Buffer & Batch Operations
- Request Offloading
- Fanout
- Priority
- Scalability
- Resiliency