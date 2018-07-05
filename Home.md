Welcome to the Glacimonto wiki!

# Specifications

## Definitions

* **Specification** : is a group of _features_

* **Feature** : is a high level business behavior
  * Could be backed by one or many User Stories.
  * Is covered by one or many _test cases_

* **Test Case** : is a specific case that could possibly occur.
  * It has a purpose (i.e. _The Case_), a description, a source store, tags, a creation date, a _scenario_, a _data set_ etc.

* **Scenario** : is defined by a tree of _steps_, with unevaluated variables

* **Example** : is defined by a tree of _steps_, with evaluated variables, i.e. replaced by concrete values from the _test case_ data set

* **Execution** : is an _example_ processed by the Example Execution Engine

* **Step** : a step is either _functional_ or _technical_
  * **Functional Step** : is a phrase declaring business specific behavior and a collection of sub-steps
  * **Technical Step** : is a text declaring a single _action_ to be processed by the Example Execution Engine
    * This is where lies technological coupling between the _test case_ and IO of your System Under Test
    * It doesn't contain sub-steps

## Example Execution Engine (technical features)

### Executions

* Execute one example
* Execute multiple examples in parallel
* Interrupt or Pause an example
* Resume an interrupted/paused example
* Replay an example with same data set
* Retry an example from a failed step
* Automatically retry a failed step until success or time-out 
* Automatically retry a set of failed steps until success or time-out
  * Execute multiple times the same example in parallel
  * Limit parallelized examples which use the same limited resource
* Execute in parallel multiple steps of one example
* Do not parallelized execution of a sequential step
* On startup, automatically replay interrupted/paused example

### Notifications

* Notify when an example execution starts
* Notify when an example execution stops or is interrupted or paused
* Notify when a step execution starts
* Notify when a step execution stops or is interrupted or paused
* Report each step execution status

### Agent

## Back office (User-oriented features)

### Scenario Playing

* Play one example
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


### Test Case Writing

* A scenario follows GWT format
* A scenario could have zero or many Given step
* A scenario should have only one When step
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
* Automatically mark a scenario as NRT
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

### Defining Personas
// TODO

### Environment
// TODO

### Diagnostic
// TODO

### Web UI
Front web app specific features (in-browser, not implemented in back office)