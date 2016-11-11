# Features
## (Parallel/sequence steps) Background Jobs
- Build
- Run
- Scale

- State tracker
   - recover/retry if fail
- Task Coordinator

# Benefit
- Logical Separation
  - control flow
  - actual units of work
  - for: manage, maintain, scale
- Reliable
- Simple
- Scalable
- Flexible

# Overview
- SWF coordinate work across distributed components
  - manage intertask dependencies
  - scheduling
  - concurrency
  - tracking progress
  - maintain their state
- Task: 
  - a logical unit of work
  - perform by a component
- Worker:
  - dev implement
  - perform tasks
  - run on any
    - ec2
    - premises
  - may long-running
  - may fail
  - time out
  - require restarts
  - vary
    - throughput
    - latency
- SWF 
  - store Tasks
  - assign to ready workers 
  - track progress
  - maintains state
    - implement "get the lastest state"

# AWS SDKs
- deciders
- activities
- workflow starters

- monitoring & reporting tools: use visibility operations

# Flow Framework
- enhanced SDK on SWF

# HTTP Service API
- service operations
- to dev own lib
# Dev Env