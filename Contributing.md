# Contributing

Fix is small on purpose: nine files, about 300 lines of code, held to a few rules that this page spells out. A contribution is welcome when it keeps them. The gems around Fix (Aw, Defi, Matchi, Spectus, fix-command, fix-its, matchi-fix) follow the same rules, and much the same build.

## What to open

- **A bug** — open an issue with a specification file that shows it: the file, the Ruby version (`ruby -v`), the system, and the output you got against the output you expected. A file of a few lines ending with `exit(Fix[:Name].test { … })` is the best report, because it becomes the test.
- **A mistake in the README or the YARD comments** — a pull request straight away. Mind that the README is executed by the tests (see below): a changed example must still run and print what follows it.
- **A feature** — open an issue first and say what it is for. Read [Design Decisions](Design-Decisions) before: several things Fix does not do (predicate helpers, a seed, a hook for reporters, `it` with a block, `MAY_NOT`) were decided against, with the reasons written down. A feature that fits Fix usually fits *beside* it: `Fix::Dsl` is public for a new word (as fix-its does), and the output grammar is public for a new runner (as fix-command does).

## The rules the code is held to

1. **Deterministic.** No random name, no shuffle, no constant created at run time, no state other than the registry, which is replaced, never mutated. Two runs of a file write the same lines.
2. **No side effect in the library** other than the registry and the standard output of `test`. No `exit`, no colour, no file written, no global changed.
3. **No surprise.** Every error raised by Fix is a standard Ruby error (`ArgumentError`, `KeyError`, `NameError`, `TypeError`, `NotImplementedError`) with a message that says the remedy; everything the document gets wrong is raised at load, not at run time.
4. **No new dependency.** Fix depends on Aw, Defi, Matchi and Spectus. A change that needs something more probably belongs in one of them, or in a gem beside Fix.
5. **Nothing undocumented.** Every class, module and method carries a YARD comment and YARD runs with `--fail-on-warning`; RuboCop enforces `Style/Documentation` and `Style/DocumentationMethod` on `lib/`. A public thing that is not for users is marked `@api private`.
6. **Nothing untested.** Coverage is 100 % of lines and branches, and the suite fails below that. A change comes with the test that would fail without it.
7. **Security over convenience.** The object under test is not trusted to be honest: comparisons are sent to the expected value, not the actual one; texts from the subject are read under guard; nothing from a child is `eval`ed. A convenience that gives the subject a way to forge a result is not a convenience.

## Setting up

Ruby 3.3 or later, on a system with `fork` (Linux or macOS). The `.ruby-version` file names the Ruby the maintainers use.

```sh
git clone https://github.com/fixrb/fix.git
cd fix
bundle install
bundle exec rake
```

`rake` runs three tasks, and CI runs the same: `rubocop` (with rubocop-md, which lints the Ruby of the README as well), `test`, and `yard`. CI runs the tests on Ubuntu and macOS, on Ruby 3.3, 3.4, 4.0 and head, head being allowed to fail.

## The tests

The tests are under `test/`, one file per concern, and need no framework: each is a flat list of checks, `raise unless …`, each one a sentence about the library. Run one directly:

```sh
bundle exec ruby test/test_spec.rb
```

The only line written is the coverage report of SimpleCov. The first check that fails raises at its line, which is the whole report.

`test/support/coverage.rb` starts SimpleCov with `minimum_coverage line: 100, branch: 100` and `merge_subprocesses`, and stores the share of a child just before the `exit!` that ends it, since `exit!` runs no `at_exit`. A test that forks, as any test of a context does, is covered as any other.

`test/test_readme.rb` reads the README, takes every ` ```ruby ` block as a file (named by its first line when that is a comment, `# duck_fix.rb`), runs it with this Ruby in an empty directory, and checks three things: the standard output is the ` ```text ` block that follows, the standard error is empty, and the status is 0 unless a `Failure` or an `Error` was written. A `# => value` comment is checked as the `inspect` of the expression before it. Ruby 3.3 output is read as 3.4 writes it (quotes, class names in frames). So the README is a test file: when you change an example, run `bundle exec ruby test/test_readme.rb`.

## Style

RuboCop, with the configuration in `.rubocop.yml`, is the style guide; a departure from the defaults carries a comment saying why (double quotes excepted, which is a house habit). Two habits matter more than any cop:

- A comment says *why*, not *what*. The code says what.
- A sentence in the README is a promise, and the test suite keeps it. Write the sentence first, then the test, then the code.

## Commits and releases

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`, with `!` for a breaking change (`feat!: build a specification once, test it context by context`). One concern per commit, in the imperative, lower case, no period.

Fix follows [Semantic Versioning 2.0](https://semver.org/). The version lives in `VERSION.semver`, read by the gemspec; a release is a tag `vX.Y.Z` on `main`, pushed by a maintainer with `bundle exec rake release`. Dependabot proposes updates of the gems and of the GitHub actions weekly, after a week of cooldown.

## Where to ask

Open an [issue](https://github.com/fixrb/fix/issues) on GitHub. The project is sponsored by [Sashité](https://sashite.com/) and released under the MIT License; a contribution is made under the same terms.
