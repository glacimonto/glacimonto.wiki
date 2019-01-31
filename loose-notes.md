* As much as possible, Glacimonto should be :
  * modular
  * reactive
  * immutable
  * deterministic

* Engine accepts test cases (test cas is a scenario + data set)
  * Parser is modular
  * Parser accepts glacio syntax
  * Parser is immutable, stateless, idempotent and pure (what a nice guy)

* Engine composes execution plans (plans are examples, meaning concrete scenarios)
  * Composer is modular
  * Composer is immutable, stateless, idempotent and pure (another nice guy)
  * Plan are deterministic
  * Plan fixes conditions about continuation or interruption for the play
  * Plan might be a labeled transition system

* Engine conducts (orchestrates/schedules) execution plans
  * Conductor is modular
  * Conductor is statefull (retains states of on going executions)
  * Conductor controls players
  * Conductor provides means to control on going plays

* Engine plays an execution
  * Player is modular
  * Player follows the plan and fixed conditions
  * Player might be a state machine
  * Player retains states of its on going play
  * Player provides means to control its play

* Engine core is like an instrument
  * Engine core is modular
  * Engine core is reactive
  * Engine core process steps and emits events

* Engine reports on going play
  * Listener is modular
  * Listener reacts to the plays and expresses his emotions out loud
    * Listener can log, send sms or whatever he is up to
