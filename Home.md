The protobackend is an attempt to generalize the communication that the multiplexer-client is having with the backends.

The package is currently used only by `shellbackend`, but it should be rather straightforward to also have `sqlbackend` and `pythonbackend` to depend on it. To make `RBackend` depend on it, would be a far more challenging task.

## General API

Nevertheless, it makes sense to think about a 'general API' for talking to the backend.

Before we get started, some vocabulary:

- _container_: Docker container that is spinned up for each user. Inside this container, the backend package is loaded in as a first step.
- _backend_: The package that implements the functions that the multilpexer-client uses to 'talk to the container'.
- _engine_: Which programming language the backend is coded in. It specifies which syntax to use to talk to the container. For `RBackend`, this is R. For `pythonbackend`, this is Python, but for `sqlbackend`, this is also Python.
- _language_: Main language of the process that the backend package spins up. For `pythonbackend`, both the engine and language are Python. For `sqlbackend`, the engine is Python, the language is `sql`.
- _dialect_: `sqlbackend` has a python engine, the `sql` language, and the `postgresql` and `ms-sql` dialects. `shellbackend` has a python engine, the `shell` language and the `bash` dialect.

### Problems and solutions

In the paragraphs that follow, we will highlight the current problems with the backends, and what the ideal status would be.

#### Consistent way of 'talking'

RBackend uses `execute("{'DC_COMMAND': 'init', 'DC_CODE': 'x = 3', ...}")` whereas python-based backends use `init("{'DC_CODE': 'x = 3', ... }")`.

All backends should use the `init("{'DC_CODE': 'x = 3', ... }")` way of communicating.

#### Consistent way of specifying the backends

We should make the concepts of backend, engine, language and dialect explicit, so `multiplexer-client` is very clear about these things.

#### Backends are geared towards campus

The backends are dedicated to campus-app exercises. The backends implement `NormalExercise`, `VideoExercise`, etc. However, the challenges app and the projects app will also use the backends. These apps do not use the concept of an exercise. Ideally, the backends are more generic to deal with all of these use-cases.

The multiplexer-client should be able to talk to the backends without having to specify an exercise type. Instead, it should specify a generic `Session`, which the backends should support.

This will also solve an additional problem. Currently, the backends are being abused in the `VideoExercise` and `PureMultipleChoiceExercise` on the campus-app. These exercises covertly use the `PlainMultipleChoiceExercise` for the sake of spinning up a valid session on the backend. That way, a container is already spinned up by the time students go to the next exercise. Instead of `VideoExercise` and `PureMultipleChoiceExercise` pretending they are a `PlainMultipleChoiceExercise`, just have them use the `Session` class.


#### Inconsistent and incomplete commands

There is no consistency between commands and backends. In `sqlbackend`, we have the `run` command, which does not exist in `pythonbackend` nor `RBackend`. Also, not all different exercise types consistently and properly 'implement' these commands. The challenges app sometimes has to execute Python code inside a SQL challenge; there is no standardized way to do this yet.

There should be a decided-upon set of verbs, and all exercise types (and the `Session`) should implement them:
+ `reset`: Resets all processes to their virgin state, as if the container was just spinned up from scratch.
+ `soft_init`: (re)initializes an exercise/session. Depending on the type, the `init` can spin up multiple processes and run solution code.
+ `init`: `reset` + `soft_init`.
+ `console`: simulates the running of code in a console, inside the process.
+ `run`: simulates the running of a script.
+ `exec`: Runs code in the _engine_ language and returns the results. For `sqlbackend`, `exec` will enable you to run plain python code. This is necessary for the `pre_challenge_code` feature in the challenges app.
+ `check`: check the correctness of the answer.
+ `submit`: `run` + `check`.
+ `auto_complete`: Get auto completion suggestions to send back, depending on the state of the processes/environments.

If it really does not make sense for an exercise type to implement a certain verb, there should be 'graceful' failure, basically returning an empty payload.

The `NormalExercise` contains the default behavior, as listed above. Other exercises should follow this behavior, with some exceptions. The list below 'overrides' the default behavior:

- `MultipleChoiceExercise` and `PlainMultipleChoiceExercise`:
  + `init` should not start 3 different processes. 1 process is enough.
  + `submit` should not include the input script (`selected_option = X` for Python, `DM.result = Y` for R)
- `ConsoleExercise`:
  + `console` should do the default `console` + `check`
  + `submit` is not implemented
- `SingleProcessExercise`: there is only one process
  + `init` only starts 1 process. Solution code is not executed in the process.
  + `submit` executes submission in same process. No resetting of process between submissions.
- `Session`:
  + `init` only starts 1 process. Solution code is not executed.
  + `submit` should just do the same as `run`.

#### r-backend repo name

The repo of the R Backend is `r-backend`, and the package name is `RBackend`. It should just be `rbackend`. #OCD.

#### Logic is spread out

The multiplexer contains logic about how to talk to the backend, e.g. it runs `library(RBackend)` as soon as the container spins up.

All interactions with the backends should be either coded up into the docker image itself, or should be decided by the `multiplexer-client`.

#### Inconsistent payloads

There is inconsistency in the payload types that are generated. See [this campus-app issue](https://github.com/datacamp/campus-app/issues/886).

We should make this consistent.

#### Protobackend as a basis (long term)

Have all backends depend on `protobackend`, so that this package can define the general API.

#### Development is tedious

The campus app just passes every exercise type to the backend, just as it gets it. This means that if the campus-app makes up a new exercise type (like `ExamExercise`), the backends have to explicitly build support for this, even though the backend logic might be the exact same. This also means you have to update all backends, the shared containers that they are contained in, before you can deploy a feature to the campus-app.

We can solve this in 2 ways:
1. We change things such that an unrecognized or missing exercise type defaults to a `NormalExercise`. This requires some work from the backend (different processes, running solution code, etc), so if the behavior of the `NormalExercise` is too much, we should still
2. We clearly document the supported exercise types and their behavior in the backends, and make the campus app responsible for 'mapping' campus-side exercise types to backend-side exercise types.

I prefer option 2, as it increases the decoupling between components.

### Closing remarks

#### What about backwards compatbilitity?

Numerous applications use the `multiplexer-client`, and the code to 'talk to the container' is not only restricted to this client. The multiplexer itself also interacts with the backends (loading in the packages, to the communication can start). A detailed plan for transitioning from the current to the wanted status will be vital, and still has to be created.

#### Is this only technical debt?

Yes and no. Some of the above things are required to make new things work:
- To enable the ConsoleExercise in R and Python, we need the `soft_init` and `reset` commands in the respective backends.
- To have a consistent way of running `pre_challenge_code` in the challenge frontend, we need the `exec` commands everywhere.

Other things suggested above are a result of growing inconsistencies in the code base, that were made for the sake of speed. If we don't clean them up soon, they will become a problem.

#### Ehm, Jupyter, anyone?!

As DataCamp's ecosystem of backends is becoming more involved and complex, and we're trying to abstract out 'the way to talk to the container' with the actual things that happen, it feels like we're moving more and more into the direction of Jupyter's approach. They also have a concept of a general communication framework, and then kernels that implement the correct behavior. IMO, it makes a lot of sense to investigate how their system works, and how feasible it is to patch it so we can reuse big parts of their ecosystem, without having to reinvent the wheel every time.

_COMMENTS DIETER ABOUT THIS DOC:_

> I remember looking into Jupyter some time ago and I found how they structured the passing of messaged. You can read it here: http://jupyter-client.readthedocs.io/en/latest/messaging.html. I think their level of abstraction in the communication is even higher. Would try to investigate how it works on their end, and what potential benefits could be?

