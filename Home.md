Welcome to the Glacimonto wiki!

# Specifications

## Scenario Execution Engine (technical features)

### Executions

* Execute one scenario
* Execute multiple scenarios in parallel
* Interrupt or Pause an execution
* Resume an interrupted/paused execution
* Replay an execution with same data set
* Retry an execution from a failed step
* Automatically retry a failed step until success or time-out 
* Automatically retry a set of failed steps until success or time-out
  * Execute multiple times the same scenario in parallel
  * Limit parallelized executions which use the same limited resource
* Execute in parallel multiple steps of one scenario
* Do not parallelized execution of a sequential step
* On startup, automatically replay interrupted/paused executions

### Notifications

* Notify when a scenario execution starts
* Notify when a scenario execution stops or is interrupted or paused
* Notify when a step execution starts
* Notify when a step execution stops or is interrupted or paused
* Notify each step execution status

### Agent

## Back office (User-oriented features)

### Scenario Playing

* Play one scenario
* Play multiple scenarios
* Interrupt a playing scenario
* Pause a playing scenario
* Resume a paused scenario
* Replay a scenario with same data set
* Retry a scenario from a failed step
* Define a resource with limited access
* Define a step as sequential
* Play a step independently of its containing scenario


### Scenario Writing

* A scenario follows GWT format
* A scenario could have zero Given step
* A scenario should have at least one When step
* A scenario should have at least one Then step
* A step could be functional or technical
* A functional step is not playable

* I want to write comments about a step

* A step is saved when containing scenario is saved
* A step is reusable in other scenarios

### Scenario management

* Mark a scenario as Draft
* Validate a scenario
* Mark a scenario as NRT 
  * should be executed as often as possible, at least once a day
* Automaticaly mark a scenario as NRT
  * Given a valid scenario (not a draft), when it passes successfully, then it is marked as NRT
* Create a campaign
  * Define campaign playing strategy
    * Once a week, once a day, etc.
    * Set start and end date of the campaign
    * Set preferred time slots for palying the campaign
* Associate a scenario to a campaign

### Global Administration

* Create users
* Create a project universe
* Create a test environment

### Project Administration

* Manage users access
* Deactivate NRT auto-play
* Select available environment

### Environment


### Web UI
Front web app specific features (in-browser, not implemented in back office)