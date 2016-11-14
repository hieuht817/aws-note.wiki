# Distributed Properties
- Message Order
  - best effort
  - if strict requirement: place seq
- At-Least-Once Delivery
  - app need to design to be idempotent
- Message sample
  - short polling/long polling

# Queue & Message Identifiers
- Queue URL
  - name
  - AWS account number
- Message ID
  - SendMessage return
- Receipt handle
  - use `receipt hanle` for delete

# Rersources Required
- GetQueueAttributes
  - ApproximateNumberOfMessages
  - ApproximateNumberOfMessagesNotVisible

# Visibility timeout
- Recommendations
  - average processing time
  - could set per msg receiving
  - create multiple queues + a calculator

- Change
  - ChangeMessageVisibility
- Terminating
  - ChangeMessageVisibility to 0 seconds.
- API action
- not warranty
- limit: 120k invisible msg/queue
# SQS Dead Letter Queue

# Msg Lifecycle
- sent to queue
- received
- processed & deleted

# Msg Attributes
- structured metadata items
- optional
- decide how to handle msg without having process msg body first
- up to 10/msg

## Item & validation
- name
- types
- value
## Data types & validation
- String
- number
- Binary
- Custom Type

## with Management Console


## with SDK
## with SQS Query API
## MD5 Message-Digest

# Long Polling
- Enabling: ReceiveMessageWaitTimeSeconds

# Delay Queues
- postpone the delivery: DelaySeconds

# Message timers
- initial invisibility period

# Large Msg using S3
- up to 2 GB
- 
# JMS with SQS
