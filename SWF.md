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

# App Style
- asynchronous
- distributed processing
-> scalablity
- autonomous components
-> flexibility to deploy & scale out independently
- reflex distributed nature of the process being modeled

## The complicated parts
- latencies
- unreliability

## Need complicated infrastructure
- message queues
- DB
- complex synchronization logic

## SWF
- programming model
- infrastructure
  - coordinating
  - maintaining

# Concepts: structure & components of a workflow
## Workflow
- set of activities
- coordinating logic
- eg: take an order -> fulfill it
- run in an AWS resource - domain
  - control the scope
- 1 account - many domains
- 1 domain - many workflows

### Design workflow
- define activities
- register each activity as an activities type
  - name
  - version
  - timeout

## activity task
- can run sync/async
- distributed natural

## Activity worker
- receives tasks
- performs
- provides result back

## Decider
- coordination logic
- schedules activity tasks
- provide input data to Workers
- processes events
- closes the workflow

## SWF service
- reliable central hub
- exchanging data
- maintain workflow execution state

## Decision
- action/set of action
- typical -> to schedule activity task
- set timers to delay
- cancellation
- complete/close workflow

## mechanism( for receiving activity/decision tasks)
- polling SWF service
- decision tasks: include execution history
  - events: a significant change
    - completion of a task
    - timed out
    - expiration
  - complete, consistent, authoritative record

# Workflow Execution
1. Write Activity Workers
2. Write a Decider
3. Register Activities & Workflow with SWF (api or console)
4. Start Worker & Decider
- can access SWF endpoint
- polling for tasks

5. Start 1 or more executions of workflow (api or console)
- SWF schedules the initial decision task
-> decider -> decisions -> activity tasks ->...-> decision of cloase

6. View workflow execution (console)
- filter
- view complete details
  - running
  - completed


# Setup
## AWS Account & Access Keys
- account
- access key ID, secret (sign programmatic requests)
- use IAM instead of AWS root account access keys

## Endpoint
- Provided in different regions
  - reduce latency
  - location requirement
- each is completely independent

# Tutorial - Subscription Workflow
- SWF and SNS
- 4 sequent activities
- setting default & execution-time workflow & activity options
- polling
- passing data
- waiting human tasks & reporting heartbeats from an activity task
- SNS: create topic, subscribe a user, publish message

- emulate a "human task" workflow
  - human perform some action, then with SWF -> next activity

## Workflow
1. Get subscription address (email/SMS) from the user
2. create SNS topic, subscribe the endpoint to topic
3. Wait for user to confirm
4. after confirm, publish congratulatory message to the topic

- how to provide activity results upon completion
- how to pass input

## SDK 
- include SDK
- configuring session
  - credentials

## registering SWF domain
  - used by both
    - workflow
    - activities code

## Implementing the Workflow
### Design
- the flow
  - get a subscription address
  - create SNS topic, subscribe the endpoint
  - wait confirmation
  - publish congratz msg to the topic
- each as an Activity
- scheduling
- coordinating data transfer

#### Activity
1. get_contact_activity
2. subscribe_topic_activity
3. wait_for_confirmation_activity
4. send_result_activity
- sequent order
- pipe output


### Setup Workflow Code
### Registering
### Polling for Decisions
### Starting Execution
### 
## Implementing the Activities
## Implementing the Activities Task Poller
## Running the Workflow