# Design Decisions

Fix 1 is the result of a few decisions, each taken against an alternative that was tried or weighed. This page records them: what was decided, why, and what it costs. The [README](https://github.com/fixrb/fix#readme) says how Fix behaves; this page says why it behaves so. The guiding rule throughout was *boring technology*: one syntax with one meaning, no state, no surprise, standard Ruby wherever standard Ruby will do.

## A specification is data

**Decision.** `Fix :Name do … end` runs its block once, when the file is loaded, on a throwaway builder, and produces a frozen value: a name and a list of nodes, each node carrying its lets, its chain of methods and its expectations. Nothing is defined by `Class.new`, `const_set` or `define_method` while the document is read; nothing is rediscovered later by reflection. (At test time, the lets of a context become singleton methods of a fresh environment, one per expectation, which dies with it.)

**Why.** Fix 0.21 built a specification out of anonymous classes: one subclass per context, one method per `it`, named after `object_id`s, kept in a registry and walked back by reflection at run time. That machinery was most of the code, and the source of most of its surprises: a mutable constant shared by inheritance, names that changed with every load, an order that changed from one run to the next. A frozen list in document order has none of that, and can be inspected, compared, marshalled and sent across a process boundary as it is.

**Consequence.** Loading is atomic. Every error in the document (a `let` without a block, a `with` without a value, an `it` without a requirement, a matcher without `match?`, a name that is not a Symbol, a name already taken) raises while the file loads, and a block that raises registers nothing. Nothing in the specification waits for a test to be found wrong.

## The words of RFC 2119

**Decision.** An expectation has one of five levels, `MUST`, `MUST_NOT`, `SHOULD`, `SHOULD_NOT` and `MAY`, and one of five outcomes, `success`, `warning`, `info`, `failure` and `error`.

**Why.** Two questions tell the levels apart. *Does the method exist?* MUST and SHOULD require it, MAY does not. *Does it do what is specified?* MUST and MAY require it, SHOULD recommends it. Hence the table, which is the whole of Spectus:

| Level  | Match is true | Match is false | Missing method | Other exception |
|--------|---------------|----------------|----------------|-----------------|
| MUST   | success       | failure        | error          | error           |
| SHOULD | success       | warning        | error          | error           |
| MAY    | success       | failure        | info           | error           |

A negation swaps the first two columns. A success, a warning and an info pass; a failure and an error do not. There is no `MAY_NOT`, because the RFC has none.

**Consequence.** A specification can say that a feature is optional (`MAY`) or recommended (`SHOULD`) without lying about it in the result. A run can be green with warnings in it, and a reader knows exactly what each warning means.

## One form of `it`

**Decision.** `it` takes a requirement as its argument, `it MUST eq 42`, and nothing else: no block, no second form.

**Why.** Fix 0.21 offered `it MUST eq name` and promised that `name` was the let of the context. It was not: the argument was evaluated at the class level, where `name` is `Module#name`, so `it MUST eq name` meant `eq nil` and passed for a `nil` subject. A block form, `it { MUST eq name }`, was tried as well and hit the same wall for the same reason: the block was evaluated on a class, not on an instance. The honest options were to make lets visible from expectations by evaluating every `it` inside a fresh instance per test, or to make the rule explicit: a let is a parameter of the subject, visible from the subject block and from the other lets, and from nowhere else. The second is one syntax with one meaning, and it is what 1.0 does.

**Consequence.** A let named in an expectation raises `NameError` at load, with the remedy in the message. The object observed by `change(object, :method)` must exist when the file loads, since the matcher is built there; a let cannot be observed. The requirement of every `it` is a `Spectus::Requirement` from the moment the document is read.

## Strict names for lets

**Decision.** The name of a `let` (or a key of a `with`) may not be a method, public or private, of the object the subject is built on, nor one of the words of the language. `let(:format)`, `let(:p)`, `let(:class)` raise `ArgumentError` at load, naming the owner; `let(:it)` raises it too, as a word of the language.

**Why.** The false positive of 0.21 would come back under another name otherwise: `it MUST eq p` would be `eq nil`, `it MUST eq rand` a number. A let that shadows `Kernel#format` in the subject block is a bug waiting for a reader who does not know the let is there. The rule is strict because the alternative is silent redefinition.

**Consequence.** Some natural names are taken (`format`, `test`, `open`, `select`, `method`). A `with` declares the lets it names, so a misspelt key is a new parameter, not an error: the rule protects the environment, not the typist.

## No predicate helpers

**Decision.** Fix has no `be_empty`, `have_key`, `be_valid`. The idiom is `on(:empty?) { it MUST be_true }`.

**Why.** A predicate helper is a method call in disguise: `be_empty` sends `empty?` and compares the answer to `true`. Fix already has a word for sending a method, `on`, and its answer already gets a result with the chain written out, `.empty?`. A second way to say the same thing would be a second thing to learn and a second thing to get wrong. Fix 0.21 had them, through the `method_missing` of Matchi 4: any `be_*` or `have_*` became a predicate (`be_admin` sent `admin?`), so a typo in a helper was a `NoMethodError` on the subject, not an error in the document.

**Consequence.** Specifications read as a list of messages and what each one must return, which is what a specification of an interface is.

## One child process per context

**Decision.** Each context with expectations runs in a child forked from the testing process, through Aw. Inside the child, every expectation gets a fresh environment and a freshly built subject. There is no setup, no teardown, and no state carried from one context to the next.

**Why.** Isolation by fork covers what a `before`/`after` pair cannot: a mutated subject, a global, `ENV`, the current directory, an open file, an `exit`, a crash of the code under test. It costs a few milliseconds per context and no code in the specification. The alternative weighed was `Ruby::Box` (Ruby 4): it isolates by file, not by block, shares the heap, needs an environment variable at startup, and was experimental; it does not do what a context needs.

**Consequence.** Windows and Rubies without `fork(2)` are not supported, and raise `NotImplementedError` when a context with expectations runs. `fork: false` runs the contexts in the process itself, for a debugger: then an `exit!` of the subject ends the run, and what one context leaves reaches the next. The grain is the context, not the expectation: `with items: []` gives the same array to the expectations of its context, `let(:items) { [] }` a new one to each. The children end with `exit!`, so `at_exit` handlers (SimpleCov among them) do not run there. The earlier idea of nested forks for nested `on` was dropped for one flat fork per node that replays the subject and the chain: simpler, same isolation.

## Order is the order of writing

**Decision.** Contexts run in document order, a context before those inside it, and the expectations of a context in the order they are written. The library has no seed and no shuffle.

**Why.** With a process per context, the order of the contexts cannot change a result, and within a context every expectation has its own environment and subject. Shuffling would only make two outputs incomparable. Fix 0.21 shuffled without a seed, so the order of a run could not be replayed.

**Consequence.** The output of a file is the same from one run to the next. What *can* depend on order is what a subject does outside the process, a database or a file left changed for the next specification; that is a dependency between files, and `fix --random` from fix-command shuffles the files, prints the seed, and replays it.

## Nothing is rescued around a child

**Decision.** Fix never writes a result that did not come from an expectation. What reaches `Spectus::Requirement#call` becomes a result, including an `exit` in the subject; what does not reach it is an exception that stops the run: an `Interrupt`, a signal, an `Aw::ChildError` for a child that died, was killed, left by `exit!`, or left the block by `break`, `return` or `throw`.

**Why.** A result fabricated by the framework for a dead process is a result nobody asked for, with a level and a text the specification never wrote. Fix 0.21 took the exit status of the child as the truth, so `exit!(0)` in a subject was a success. Drawing the line at `call` means every line of output is the verdict of a requirement on what a subject did.

**Consequence.** A crash in one expectation loses the results of the other expectations of its context, and the run stops there. That is said in the README rather than papered over.

## No `exit` in the library, and a grammar instead of a hook

**Decision.** `test` returns `true` or `false` and writes one line per expectation, `LOCATION: OUTCOME: SUMMARY`, with the frames of a backtrace indented below an error. The file ends with `exit(Fix[:Name].test { … })`. The library has no reporter to replace and no hook to register.

**Why.** Fix 0.21 called `exit` inside the library and printed from the forked child, which made a structured reporter or a parallel runner impossible: there was nothing to bring back. A runner needs two things, the lines and the exit status, and both come free from a process per file; a replaceable `Fix.report` would be one more global for a gain the grammar already gives. The format `file:line:` is what GNU tools write and editors click.

**Consequence.** fix-command is under a hundred lines of code: spawn a `ruby` per file, let the output through, read the status. Any other runner, in any language, could do the same. The parentheses of `exit(…)` are not a style choice: `exit Fix[:Duck].test do … end` gives the block to `exit`, and `test` raises for want of one.

## `MAY` and a missing method

**Decision.** When the `on` of a context names a method the subject does not have, and the level is `MAY`, the outcome is `info`, not `error`.

**Why.** Spectus knows a missing method only on the value the block returned, the method a matcher calls. In Fix the method that may be missing is usually the one `on` sends, one step earlier: `on :speak do it MAY eq "Quack!" end` on a duck that does not speak is the canonical example of an optional feature, and it would be an `Error` without this rule. Fix recognises the case narrowly: the exception is a `NoMethodError` whose receiver *is* the object the challenge was sent to and whose name is the name of the challenge.

**Consequence.** A private method counts as missing, as it does for Spectus; a method that exists and raises `NoMethodError` for another object is an error. `MUST` and `SHOULD` on a missing method remain errors, as the table says.

## `match?` follows the contract of Matchi

**Decision.** `Fix[:Name].match? { value }` calls its block once, where it is called, and tests every expectation against that value. It is the same contract as any matcher of Matchi, which is why a `Fix::Spec` *is* a matcher, why `it MUST fix(:Other)` works inside Fix, and why matchi-fix is a few lines.

**Why.** Fix 0.21 re-evaluated the block of `match?` with `instance_eval` in each context, to make the lets visible. That broke every attempt to use a specification as a matcher: the block a framework passes is opaque and touches its own private methods, and `instance_eval` moved it to another `self`. Two contracts for one method name cannot coexist; Fix 1 keeps the one that the rest of the ecosystem uses, and gives the let-driven construction of the subject its own entry, `test` and `run`.

**Consequence.** Through `match?` the subject is already built, so the `with` of a specification cannot build it anew: a specification meant for `fix` is written without `with`. A failed `fix(:Other)` says the specification is not met, not which expectation failed.

## Standard errors, standard data

**Decision.** Fix defines no error class. It raises `ArgumentError`, `KeyError` (with `receiver:` and `key:`), `NameError`, `TypeError` and `NotImplementedError`. Its values are `Data`: `Fix::Spec`, `Fix::Result`, and the private `Fix::Node` and `Fix::Expectation`.

**Why.** Each of those errors already says what went wrong, and a `KeyError` with a receiver gives `Did you mean? :Basket` for free. A `Fix::Error` hierarchy was a thing to document and to maintain, for messages that were no clearer. `Data` gives equality, freezing, `with`, and `Marshal` without a line of code, and `Marshal` is how a result crosses the pipe from the child.

**Consequence.** The whole library is nine files and about 300 lines of code, every one of them covered.

## Four small gems underneath

**Decision.** Fix depends on Aw (fork), Defi (a method call as a value), Matchi (matchers) and Spectus (levels, judgement, texts). It adds no matcher that compares values (its one matcher, `fix`, is a specification), no outcome of its own, and rescues nothing around a child.

**Why.** The alternative, considered in October 2026, was to depend on Matchi and Aw only and rewrite the judgement inside Fix. Instead, Spectus 6 and Defi 4 were brought to the same standard as the rest (hand-written tests, full coverage, independent review), and the presentation of a result stayed where the five outcomes are defined. Each piece is small enough to read whole, each works without Fix, and `Spectus.must(matcher).call { … }` is useful on its own.

**Consequence.** A release of Fix may need releases of the gems below it, in step. The [Architecture](Architecture) page says what each one owns.

## Tests written by hand, and a README that runs

**Decision.** The tests of Fix are a flat list of `raise unless …` checks, each a sentence, with no framework; coverage is 100 % of lines and branches on Ruby 3.3, 3.4 and 4.0, and the suite runs in CI on Linux and macOS, the two kernels that fork; every Ruby example of the README is run by `test/test_readme.rb` as a file, and its output compared to the text block that follows it.

**Why.** The ecosystem before 1.0 had about a thousand lines of code for twenty thousand lines of generated tests, a ratio nobody could read and therefore nobody could trust. A test that is a sentence can be read as a specification of the library. A README that is executed cannot drift from the code, which is the failure mode of every other document, including the pages of this wiki.

**Consequence.** When this wiki and the README disagree, the README is right. See [Contributing](Contributing) for how the checks run.
