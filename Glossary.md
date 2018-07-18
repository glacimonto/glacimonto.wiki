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
    * It can be marked as _teardown_ to be executed at the end of the _execution_, regardless of the status