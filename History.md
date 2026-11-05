# History

Fix was first pushed to RubyGems on 26 August 2014, as `0.0.1.pre`. Forty-nine versions later, on 30 October 2026, `1.0.0` was released. This page gives the timeline, and then what 1.0 changed from the last 0.x, for readers who knew Fix before.

## Timeline

| When | What |
|---|---|
| August 2014 | `0.0.1.pre`, the first pre-release. `0.1.0` follows in September, and `0.6.1` in October. |
| September to November 2015 | `0.7.0` to `0.17.0`: the busiest season, twenty releases in three months. |
| 2017 to 2019 | `0.17.1`, `0.17.2`, then `0.18.0` to `0.18.2`. The 0.18 line is the one fix-command 0.5 ran on. |
| January 2020 to December 2024 | Twelve pre-releases of `1.0.0`, `beta1` to `beta12`, in four bursts: January 2020, July 2021, January 2024 and December 2024. |
| January 2025 | The line is released as `0.19`, `0.20` and `0.21` on the first three days of the year; `1.0.0` is kept for later. |
| October 2026 | The gems below Fix are rebuilt and released first, Matchi 6, Aw 1, Defi 4, Spectus 6. Then `fix 1.0.0` on 30 October, followed by matchi-fix 4.0, fix-its 1.0 and fix-command 1.0. |

The syntax, `Fix :Name do … end`, `let`, `with`, `on`, `it`, the levels of RFC 2119 and the matchers of Matchi, was settled well before 1.0 and survives it. What 1.0 changed is underneath.

## What 1.0 changed from 0.21

Fix 0.21 (January 2025) required Ruby 3.1, depended on Defi 3, Matchi 4.1 and Spectus 5, and built a specification out of anonymous classes: a class per block, a subclass per `with` or `on` (named after an `object_id` for an `on`), a method named after an `object_id` per `it`, kept in `Fix::Doc` and rediscovered by reflection at run time. It forked a child per `it`, printed from the child, and called `exit` itself. Fix 1.0 keeps the words and changes the rest.

| | 0.21 | 1.0 |
|---|---|---|
| **Ruby** | ≥ 3.1 | ≥ 3.3, with `fork` |
| **Dependencies** | defi 3, matchi 4.1, spectus 5 (with expresenter) | aw 1, defi 4, matchi 6, spectus 6 |
| **A specification** | anonymous classes and methods named after `object_id`s, a registry walked by reflection | a frozen `Fix::Spec`, a list of nodes in document order, built once at load |
| **Loading** | some errors at load, others at run time; a let named in an expectation was silently `Module#name` | atomic: every error of the document raises at load, a block that raises registers nothing |
| **`it`** | `it MUST eq name`, where `name` was `Module#name`, not the let: `eq nil` | one form, `it MUST eq 42`; a let named in an expectation raises `NameError` at load |
| **Let names** | any name | not a method of the environment nor a word of Fix: `ArgumentError` at load |
| **Isolation** | a child per `it`, output printed by the child | a child per context, results returned as data and printed by the parent, in document order |
| **Order** | shuffled without a seed | document order; `fix --random` shuffles files, with a seed |
| **Failures** | the run stopped at the first failure of a specification | every expectation gets a result |
| **`exit`** | called inside the library; `exit!(0)` in a subject counted as a success | never called by the library; the file ends with `exit(Fix[:Name].test { … })`; an `exit` in a subject is an error of its expectation |
| **Output** | coloured lines, written by the child | one plain line per expectation, `LOCATION: OUTCOME: SUMMARY`, the backtrace indented below an error |
| **Results as data** | none | `run` returns an `Array` of `Fix::Result` |
| **`match?`** | re-evaluated the block in each context (`instance_eval`), which broke every attempt to use a spec as a matcher | calls the block once, the contract of Matchi: a `Fix::Spec` is a matcher, `it MUST fix(:Other)` works |
| **Matchers** | `eq`/`eql`, `be`/`equal`, and any `be_*` or `have_*` turned into a predicate by the `method_missing` of Matchi 4 (`be_admin` sent `admin?`) | `eq`, `be`, `fix(:Name)`; no predicate helpers, by design: `on(:admin?) { it MUST be_true }` |
| **Missing method under MAY** | any `NoMethodError` passed, as Spectus 5 had it | only the method named by `on`, raised by that object for that name |
| **Errors** | `Fix::Error::*` | `ArgumentError`, `KeyError`, `NameError`, `TypeError`, `NotImplementedError` |
| **Extension** | fix-its patched an internal class | `Fix::Dsl` is public; `it` takes a `location:` |
| **Surface** | `Fix::Doc`, `Fix::Run`, `Fix.keys`, `Fix::Set`… | `Fix.spec`, `Fix[]`, `Fix::Spec` (`run`, `test`, `match?`), `Fix::Result`, `Fix::Dsl`, `Fix::Matcher`, `Fix::Level` |
| **Size** | ~240 lines of code, twelve files | ~300 lines of code, nine files, 100 % covered, every README example run by the tests |

The reasons behind each row are on the [Design Decisions](Design-Decisions) page.

## Migrating a 0.21 file

Most files need three changes:

1. End the file with `exit(Fix[:Name].test { … })`, with the parentheses. A 0.21 file relied on the library to exit; a 1.0 file that forgets `exit` exits 0 whatever happened.
2. Move any let out of the expectations into the subject block or a `with`: `it MUST eq name` becomes `with name: "Bob" do it MUST eq "Bob" end`, with the subject block reading `name`.
3. Replace `eql` by `eq`, `equal` by `be`, and a predicate helper by `on(:predicate?) { it MUST be_true }`: `it MUST be_empty` becomes `on(:empty?) { it MUST be_true }`.

Then run the file: anything else that 1.0 refuses, it refuses at load, with the remedy in the message.
