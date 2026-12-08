# Contributing to django-wee

## Setup

Install [Hatch](https://hatch.pypa.io/) 1.18 or newer. It manages every environment,
so there is no virtual environment to create or activate.

Changes must work on every Python and Django version declared in `pyproject.toml`.

## Checks

CI runs all of these:

```console
hatch test                            # current Python
hatch test tests/test_shortcuts.py    # a single file
hatch test --all                      # the full Python/Django matrix
hatch check code                      # Ruff lint
hatch check fmt                       # Ruff formatting
hatch check types                     # mypy and Pyrefly, strict mode
hatch run deptry .                    # dependency declarations
```

## Tests

Every behavior change needs tests:

- Group the tests for a class or module in one `Test<Name>` class, with methods named
  `test_<method>_<scenario>` (e.g. `test_alive_excludes_expired_records`), in the same
  order as the source file.
- Cover both the synchronous and the asynchronous variant of an API.
- For expiration behavior, cover unexpired records, expired records, and records
  without an expiration date.

## Conventions

- Keep synchronous and asynchronous public APIs behaviorally equivalent.
- Use the Django ORM and cache framework instead of duplicating their logic.
- Read `WEE_*` settings only through the accessors in `src/django_wee/_settings.py`.
- Use timezone-aware datetimes from `django.utils.timezone`.
- Generate migrations with the command below; never hand-write or edit them.

  ```console
  hatch run ./manage.py makemigrations django_wee -n "friendly_name"
  ```

## Documentation

- Update `README.md` when a change affects documented behavior.
- Add user-visible changes to the `[Unreleased]` section of `CHANGELOG.md`.

## Pull requests

Keep them small and focused. Describe what changed and why, how it was tested, and any
breaking changes, migrations, or actions required from users.

## Issues

Include the django-wee, Python, and Django versions, steps to reproduce, the expected
and observed behavior, and any traceback. Leave out tokens, credentials, and private
data.
