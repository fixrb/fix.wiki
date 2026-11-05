# Architecture

Fix is one gem among eight, each with one job. This page says what each gem owns, how they depend on one another, and what happens, gem by gem, when a specification file runs. The versions quoted are those released with Fix 1.0, in October 2026.

## The gems

```
   fix-command     fix-its     matchi-fix     ← built on Fix
        │             │             │
        └─────────────┼─────────────┘
                     fix                      ← the specification and its run
        ┌──────────┬──┴───┬──────────┐
       aw        defi   matchi    spectus     ← four small gems, independent of Fix
                   ▲                 │
                   └─────────────────┘        ← spectus depends on defi
```

| Gem | Version | One job | Depends on |
|---|---|---|---|
| [fix](https://github.com/fixrb/fix) | 1.0 | Build a specification once, test it against a subject context by context, give every expectation a result | aw, defi, matchi, spectus |
| [spectus](https://github.com/fixrb/spectus) | 6.0 | An expectation: a level of RFC 2119, a negation and a matcher; called with a block, gives a result and never raises for an expectation not met | defi |
| [matchi](https://github.com/fixrb/matchi) | 6.0 | The matchers: `eq`, `be`, `be_within`, `match`, `raise_exception`, `change`, `satisfy`, `be_an_instance_of`, `be_a_kind_of`… each comparison sent to the expected value, so that the object under test cannot forge a match wherever that is possible (`change … by` and a predicate depend on its honesty) | — |
| [defi](https://github.com/fixrb/defi) | 4.0 | A method call prepared as a value, a name with its arguments, sent to any object; keeps what came back, the value or the exception | — |
| [aw](https://github.com/fixrb/aw) | 1.0 | Run a block in a forked child process and bring back what it returned, or raise again what it raised | — |
| [fix-command](https://github.com/fixrb/fix-command) | 1.0 | The `fix` command: run each `*_fix.rb` file in a process of its own, let its lines through, tell how many files were met | fix |
| [fix-its](https://github.com/fixrb/fix-its) | 1.0 | The word `its`: `its(:size) { MUST eq 3 }` for `on(:size) { it MUST eq 3 }` | fix |
| [matchi-fix](https://github.com/fixrb/matchi-fix) | 4.0 | `Matchi::Fix.new(:Name)`: a specification of Fix as a matcher of Matchi, for Spectus and any framework that takes a matcher | fix |

All eight require Ruby 3.3 or later. Fix, and so the three gems above it, need a Ruby with `fork`: Windows and the implementations without `fork(2)` are not supported, and say so with `NotImplementedError`.

The four gems below Fix know nothing about it. Spectus, Matchi, Defi and Aw are released on their own, used on their own, and each is small enough to be read in one sitting. Fix adds the document (`Fix :Name do … end`), the contexts, the registry, the run and the results; it adds no matcher that compares values (its one matcher, `fix`, is a specification), and rescues nothing around a child.

## What each gem does in one run

Take the file of the [Home](Home) page, `exit(Fix[:Duck].test { Duck.new })`, and follow it.

**Loading the file** — `Fix :Duck do … end` is `Kernel#Fix`, a private method of the top level. It runs the block once on a throwaway builder, an instance of `Fix::Dsl`, which understands four words: `let`, `with`, `on` and `it`. Each `with` and each `on` opens a context, a node that carries the lets and the chain of methods it inherits, plus its own. Each `on` is stored as a `Defi::Challenge`, the method name with its arguments. Each `it` takes a requirement, which **Spectus** builds there and then: `MUST eq 42` is `Spectus.must(Matchi::Eq.new(42))`, a `Spectus::Requirement`, and the matcher comes from **Matchi**. What comes out is a `Fix::Spec`: a name and a frozen list of nodes in document order. Only then is it registered under `:Duck`. Nothing of the subject exists yet, and nothing of the specification will be evaluated later.

**Testing** — `Fix[:Duck]` reads the registry. `test` walks the nodes in order, and for each node with expectations asks **Aw** to fork a child. In the child, for each expectation, Fix makes a fresh environment, an ordinary object whose singleton methods are the lets of the context, and calls the subject block on it: `Duck.new`. **Defi** then sends the chain of the context to that subject, `swim` here, stopping at the first method that raises. **Spectus** calls the requirement with a block that gives what came out, the value or the exception, and answers a `Spectus::Result`: its outcome is one of `success`, `warning`, `info`, `failure` or `error`, and it carries the texts. The child returns the array of results through the pipe of Aw, as plain data; the parent wraps each one in a `Fix::Result` with the location of the `it` and the text of the chain, and `test` writes it on one line, `duck_fix.rb:5: Success: expected "Swoosh..." to eq "Swoosh..."`, with the frames of a backtrace below an error.

**Exiting** — `test` returns whether every result passed. The file passes that to `exit`, which Fix never calls itself. The status of the process is the one fact a subject cannot forge.

**Running many files** — `fix` from **fix-command** spawns one `ruby` per file with the same interpreter and the inherited environment, lets the standard output and error through unchanged, reads only the exit statuses, and writes `3 files, 1 not met: fix/account_fix.rb`. A process per file isolates the registries too: two `Fix :Duck` in two files never meet.

## The boundaries

What Fix does not do is as deliberate as what it does.

- **Discover files, colour, count, exit** — fix-command. The library writes one line per expectation and nothing else; `exit` belongs to the file.
- **Sugar on the document** — fix-its. `Fix::Dsl` is public for that: a gem adds a method to it that composes `on` and `it`, and passes `it` the `location:` of its own caller so that the result points at the line of the specification. fix-its is about twenty lines and touches nothing internal.
- **Being a matcher outside Fix** — matchi-fix. A `Fix::Spec` already answers `match?` and `to_s`, so inside Fix the word `fix(:Name)` is the spec itself; `Matchi::Fix` is the name Matchi gives it for the other frameworks.
- **Judging** — Spectus decides the outcome from the level, the negation and what the block gave; Fix adds one rule only, for a `MAY` whose `on` names a method the subject does not have (see [Design Decisions](Design-Decisions#may-and-a-missing-method)).
- **Comparing** — Matchi. Fix has no comparing matcher of its own and no predicate helpers; `on(:empty?) { it MUST be_true }` asks the question.

## The contract between a file and a runner

The lines `test` writes are a grammar, not a courtesy:

```
LOCATION: OUTCOME: SUMMARY
  continuation lines, indented by two spaces
```

`LOCATION` is `file:line`, as GNU tools write it and editors read it; `OUTCOME` is one of the five words; `SUMMARY` holds on one line, a line break in it written `\n`. A runner reads the location up to the first `:LINE: OUTCOME: `, and the outcome among the five words. Everything a subject writes goes through the same stream, so a runner believes the exit status, not the lines. fix-command is built on that grammar and that status alone, and so could any other runner, with no seam inside the process.

## Why these four, and not fewer

An earlier plan for Fix 1 had Fix depend on Matchi and Aw only, with the levels, the judgement and the texts rewritten inside Fix. The decision went the other way: Spectus 6 and Defi 4 were rebuilt to the same standard as Fix (hand-written tests, full coverage, independent review), and the presentation of a result lives in Spectus, where the five outcomes are defined. Fix is about 300 lines of code for it. The cost is four gems to release in step; the gain is that each piece can be read, tested and replaced on its own, and that `Spectus.must(matcher).call { … }` works wherever Ruby does, Fix or no Fix.
