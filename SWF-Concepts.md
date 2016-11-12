# Workflows
## Def

## Example

## Wf Registration

## Wf Execution

# Workflow History

# Actor
## Def

## Starters

## Deciders

## Workers

## Data Exchange

# Task
## Activity

## Lambda

## Decision task

# Domain

# Object Identifier
## Wf Type
- domain
- name
- version

## Activity Type
- domain
- name
- version

## Decision Tasks & Activity Tasks
- unique task token, gen by SWF
- other info
  - PollForDecisionTask
  - PollForActivityTask
- for tracking

## Workflow Execution
- domain
- workflow ID
- run ID

# Task List
- organize various tasks in workflow
- as dynamic queue
- flexible mechanism to route tasks
- auto created if not existed
## Decision Task List

## Activity Task List

## Task Routing

# Workflow Execution Closure
## State
- Open: start
- Closed: completed, canceled, failed, timed out
  - By
    - Decider: 
      - finished (RespondDecisionTaskCompleted, CompleteWorkflowExecution)
      - Canceled, failed (RespondDecisionTaskCompleted action, CancelWorkflowExecution decision)
      - logical continue: (RespondDecisionTaskCompleted action, ContinueAsNewWorkflowExecution decision)
    - Admin (TerminateWorkflowExecution API, console)
      - cancel > termination
    - SWF: timed out -> closed 

# Life Cycle of Workflow Execution

# Polling for Tasks
- long polling
  - periodically
  - keep alive 60s
  - suitable for high-volume task processing

# Versioning
- different implementations/variations of the same workflow/activity
- running simultaneously
- eg
  - test & prod
  - basic & premium
- specify version at registration time
- free-form string, scheme

## Task Lists
- each version can use different set of tasklists

# Signals
- inject info inot a running workflow execution
- sth has changed/ external event
- definition
  - name
  - data
- decider could recognize the signal event (WorkflowExecutionSignaled)
- signaling
  - SignalWorkflowExecution action
  - SignalExternalWorkflowExecution decision
- applications
  - pausing, resuming
  - provide info -> logic
  - change order quantities after placed, but before ship

# Child Workflows
- brake complicated workflows
- manageable
- reusable
- initialed by (parent) WF
  - StartChildWorkflowExecution decision
  - policy: TERMINATE, REQUEST_CANCEL, ABANDON

# Markers
- custom record history
- decider uses the RecordMarker decision
  - name
  - desired data
  - notifies SWF: RespondDecisionTaskCompleted action
- eg
  - counter
  - progress: results
  - summarized

# Tags
- associate to execution
- for later query

