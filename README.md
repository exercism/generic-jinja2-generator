# Generic JinJa2 Test Generator

See [Exercism Test Generators][docs-test-generators] for context.
Exercism has many tracks.
The tracks pull most of their practice problems from the [problem specs][probspecs].
When the specs change, the practice exercises should generally pull in those changes.
Updating the exercises by hand is time consuming.
If the exercise tests are generated, updating them is much easier.

Ideally, test generators would be written in the same language as the track so track maintainers are familiar with the code.
However, some maintainers prefer to reuse an existing generator and not write a new one.
This generator fills that niche.
See the [`tracks.txt` file][tracks] for tracks using this generator.

## Using The Generator

1. Install prerequisites
1. Onboard the generator to your track
1. Configure the generator
1. Write template files
1. Generate test files

### Install Prerequisites

The generator requires Python 3 and the JinJa2 module.

Use your OS standard tooling to install Python.
The JinJa2 module is typically installed using `pip install jinja2`.

### Onboard The Generator To Your Track

The generator itself is split into two files.

`bin/generate_tests` is the executable generator tool.
This contains any track specific logic.
`bin/generator_lib.py` contains all the track-agnostic common logic.
This file should remain in sync with this repo and should avoid track specific changes.

Those two files should be copied to your track repo under `bin/`.

A third, optional file, `.github/workflows/generated-tests-up-to-date.yml` can be copied over, too.
That workflow runs the generator twice a month.
If there are any updates to the generated test files, it opens a PR to update the files.

### Configure The Generator

`bin/generate_tests` contains track specific logic that needs to be populated.
The other files, `bin/generator_lib.py` and `.github/workflows/generated-tests-up-to-date.yml`, should not be modified.

But first, how does the generator work?

1. `bin/generate_tests` is the entrypoint/executable.
   When you run it, by default it looks for practice exercises containing a template file in the `exercises/practice/$slug/.meta` directory.
1. For each exercise, it calls the `generate()` function.
1. The `generate()` function calls `generator_lib.get_cases()` to load the test cases.
1. `generator_lib.get_cases()` uses `tests.toml` to load the included tests.
1. `generator_lib.get_cases()` uses the `update_test_case()` function to add metadata to each test case.
1. The `generate()` function also uses `generator_lib.jinja_env()` to load a JinJa2 env, which includes some extra template filters.
1. Finally, `generate()` uses the Jinja2 env to load the template file and render it with the test case data, saving the results.

Common customizations include the following.

* Adding custom data to each test case.
  The `update_test_case()` can be used to add custom data such as `test_name` or `test_function` to each test case.
* Custom filters.
  `jinja_env()` can be used to add custom filters.
  Almost every track adds a `quote` filter that formats a Python object as a language-specific literal value.
  For example `None` may be changed to `"NULL"`, `"nil"` or something else.
  Booleans, lists and dicts also often need converting.
* `generate()` is where bulk of the logic goes.
  Much of the code can likely be used without change.
  This is where additional data can be added that isn't per-case.
  Any custom output logic (e.g. running the code through a formatter) goes here.

### Write Template Files

By default, the generator looks for a `template.j2` file in the exercise's `.meta` directory.
The template file should loop over `cases` and output per-case code.

Each `case` contains a `description`, `input`, `expected` and `expect_error` field.

When `expect_error` is true, there is an `expect_error_msg` field.

When `input` has one key, e.g. `case.input.value`, a convenience `case.given` is assigned to that value.
This means for many problems, `case.given` can be used directly as the input value.

Using a shared macros file (which can be stored in `bin/`) is highly recommended; many exercises can use a similar structure which can be generated with one shared macro.

### Generate Test Files

Running `./bin/generate_tests` will regenerate test files that have a template file.

The generator uses the problem specs to load test cases.
The generator looks in the same location that the `configlet` uses for the problem specs.
The easiest way to get the problem specs is to use `bin/configlet sync`.

```bash
pip install jinja
bin/fetch-configlet             # fetch the configlet tool
bin/configlet sync --tests      # clones problem-specifications

bin/generate_tests              # regenerate every exercise that has a template
bin/generate_tests darts        # just one
bin/generate_tests --check      # what CI runs
bin/generate_tests --pull       # refresh the problem-specifications then regenerate
```

Note that the canonical data describes behaviour, not an API.

[probspecs]: https://github.com/exercism/problem-specifications
[docs-test-generators]: https://exercism.org/docs/building/tooling/test-generators
[tracks]: https://github.com/exercism/generic-jinja2-generator/blob/main/tracks.txt
