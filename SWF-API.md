- Low level http api

# Making HTTP Requests (POST)
## Header Contents (specify operation)
- host: swf endpoint
- x-amz-date or Date
- x-amzn-authorization
- x-amz-target
- content-type : application/json; charset=UTF-8

## Body Content (data)
```js
{
 "domain": "867530901",
 "startTimeFilter":
 {
   "oldestDate": 1325376070,
	 "latestDate": 1356998399
 },
 "tagFilter":
 {
   "tag": "music purchase"
 }
}
```

## Sample Json Request, Response

## Cal HMAC-SHA Signature
- required authen info -> x-amzn-authorization

### Process
- 

# List of Actions by Category
## Activities (Worker use)
- PollForActivityTask
- RespondActivityTaskComplete
- RespondActivityTaskFailed
- RespondActivityTaskCanceled
- RecordActivityTaskHeartbeat

## Deciders
- PollForDecisionTask
- RespondDecisionTaskCompleted

## Workflow Executions
- RequestCancelWorkflowExecution
- StartWorkflowExecution
- SignalWorkflowExecution
- TerminateWorkflowExecution

## Administration
### Activity
- RegisterActivityType
- DeprecateActivityType

### Workflow Management
- RegisterWorkflowType
- DeprecateWorkflowType
### Domain
- RegisterDomain
- DeprecateDomain

### Workflow Execution Management
- RequestCancelWorkflowExecution
- TerminateWorkflowExecution

## Visibility Actions
### Activity Visibility
- ListActivityTypes
- DescribeActivityTypes

### Workflow Visibility
- ListWorkflowTypes
- DescribeWorkflowType

### Workflow Execution Visibility
- DescribeWorkflowExecution
- ListOpenWorkflowExecutions
- ListClosedWorkflowExecutions
- CountOpenWorkflowExecutions
- CountClosedWorkflowExecutions
- GetWorkflowExecutionHistory

### Domain Visibility
- ListDomains
- DescribeDomain

### Task List Visibility
- CountPendingActivityTasks
- CountPendingDecisionTasks

# Create Basic WF
- Modeling Workflow, registering 
  - WF type
  - Activity types
- Dev & launch activity Workers
- Dev & launch Deciders
- Dev & launch WF Starters
  - app that start WF executions

# Registering Domain
- the scope
- by Console or RegisterDomain api
- 

# Setting Timeout
- limit: a year = NONE
- WF Execution & Decision Task Timeouts: 
  - set when registering
- Activity Task Timeouts

# Registering WF Type
- name, version -> unique identifier for WF type
- 

# Registering Activity Type

# Lambda Tasks
- fully managed compute service
- run code in response to Events from
  - S3
  - DynamoDB
  - Kinesis
  - SNS
  - Cognito

- Benefits
  - no need registering & versioning
  - reuse existing Lambda
  - called directly, no need implement worker
  - metrics & logs
- Limit
  - just some regions
  - support only SWF HTTP API

# Develope Worker
- implement 1 or more activity types
- get tasks from SWF
- perform
- task provides data
- managed by dev
- any language, any platform
- should be stateless

## Polling for Activity Tasks
## Performing the Activity Task
## Reporting Activity Task Heartbeats
## Completing or Falling
## Launching Activity Workers

# Develop Decider
- coordination logic
- task
  - include WF execution history
- Interprets the history
-  Applies logic
  - based on history
  - makes decisions (Decision structure)
  - completes decision task & -> list of decisions

## Defining Coordination Logic
## Polling for Decision Tasks
## Applying logic
## Responding with Decisions
## Closing WF Execution
## Launching Deciders

# Start WF Executions
- StartWorkflowExecution
  - workflowId (string)
  - runId: auto gen unique system identifier
  - input: string
  - executionStartToCloseTimeout
  - taskStartToCloseTimeout

```js
https://swf.us-east-1.amazonaws.com
StartWorkflowExecution
{
  "domain" : "867530901",
  "workflowId" : "20110927-T-1",
  "workflowType" : {
    "name" : "customerOrderWorkflow", "version" : "1.1"
  },
  "taskList" : { "name" : "specialTaskList" },
  "input" : "arbitrary-string-that-is-meaningful-to-the-workflow",
  "executionStartToCloseTimeout" : "1800",
  "tagList" : [ "music purchase", "digital", "ricoh-the-dog" ],
  "taskStartToCloseTimeout" : "1800",
  "childPolicy" : "TERMINATE"
} 
```
- if successful: return runId
- can signal by runId

# Set Task Priority
- default: based upon arrival time
- priority
  - for workflows
  - for activities
- from "-2147483648" to "2147483647", default 0

## Set task priority for WF

## Set task priority for Activities

## Actions that Return Task Priority Information

# Handle Error
## Validate Errors
## Errors in Enacting Action or Decisions
## Timeouts
## Errors raised by user code
## Errors related to closing a workflow execution
