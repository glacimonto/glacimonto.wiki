# Scenario Playing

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


# Test Case Writing

* A scenario follows GWT format
* A scenario could have zero or many Given step
* A scenario should have only one When step
* A scenario should have at least one Then step
* A step could be functional or technical
* A functional step is not playable

* I want to write comments about a step

* A step is saved when containing scenario is saved
* A step is reusable in other scenarios

# Scenario management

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

# Global Administration

* Create users
* Create a project universe
* Manage how users are authenticated (LDAP, SSO, etc.)

# Project Administration

* Manage users access
* Create a test environment
* Deactivate NRT auto-play
* Select available environment

# Defining Personas
// TODO

# Managing Environment
* Test that a Target is reachable
* Create a Target
* Create Target group

# Diagnostic
* Define data to be collected with abnormal value patterns
  * from Time-Series systems (like Graphite or Prometheus)
  * from log collection systems (like ElasticSearch or GrayLog)
* Display error events (with links to the source)
  * during Scenario execution
  * on past Scenario execution
  * on a project Dashboard