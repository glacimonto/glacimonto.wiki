# Example Execution Engine

## Execution controls

* Execute one example
* Execute multiple examples in parallel
* Interrupt an example execution
* Pause an example execution
* Resume a paused example execution
* Replay an example execution with same context
* Retry an example from a failed step with same context
* On startup, automatically replay examples interrupted or paused by a non-human cause

### Step Execution Strategies

* Retry a failed step until success or time-out
* Retry a set of failed steps until success or time-out
* Execute multiple times the same example in parallel
* Fail example execution at first step failure
* Fail-at-end
* Mark a step as "non-blocking on failure"
  * Try continuing execution but final status should be KO
* Mark a step as "breakpoint"
  * Example execution is paused on this step
* Execute in parallel multiple steps of one example
* Do not parallelized execution of a sequential step

* Limit parallelized examples which use the same limited resource

## Reporting

* Notify when an example execution starts
* Notify when an example execution stops or is interrupted or paused
* Notify when a step execution starts
* Notify when a step execution stops or is interrupted or paused
* Report each step execution status

## Agent
// TODO