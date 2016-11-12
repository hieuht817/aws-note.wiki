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

# Registering Domain

# Setting Timeout

# Registering WF Type

# Registering Activity Type

# Lambda Tasks

# Develope Worker

# Develop Decider

# Start WF Executions

# Set Task Priority

# Handle Error