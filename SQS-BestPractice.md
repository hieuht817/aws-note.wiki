- efficiently
- reduce costs

# Processing Messages
- sufficient time to process a msg
  - timeout = maximum processing time
  - extend visibility timeout if needed
- handle temporarily cannot be processed msg
  - retry & backoff
  - pause
- dead letter queue
- CloudWatch
# Reducing Costs
- batch
- Long polling
