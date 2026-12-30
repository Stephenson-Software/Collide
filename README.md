# Collide

Allows the user to generate ideas from the collisions of paired keywords.

![A real Collide session: ten keywords, five shuffled pairs and an idea for each](docs/images/collide.gif)

*A real session: ten keywords go in, are shuffled into five pairs, and the ideas typed for them are saved to `ideas/`.*

Ten keywords are collected, shuffled, and matched into five pairs. Each pair is
shown in turn, and the idea entered for it is written to a timestamped file.

## Requirements

- Python 3.8 or later
- No third-party dependencies — only the standard library (the vendored usage-reporting client in `src/trace_client.py` included)

## Usage

Run from the repository root:

```
python3 src/collide.py
```

The program is interactive and reads exactly 15 lines: 10 keywords, then one
idea for each of the 5 resulting pairs. If input ends early, the program reports the expected counts and exits
with a nonzero status without saving a partial session.

Running from the repository root matters — the output directory is resolved
relative to the current working directory, so starting the program from `src/`
creates a second `src/ideas/` directory instead of using the tracked one.

Ideas are written to `ideas/ideas-<timestamp>.txt`, one line per pair, formatted
as `['keyword', 'keyword']: idea`.

## Example

Ten keywords are requested one at a time:

```
Enter 1st keyword: Enter 2nd keyword: Enter 3rd keyword: ... Enter 10th keyword:
```

Once all ten have been entered they are shuffled and paired, and each pair is
presented for an idea:

```
Enter an idea based off of these keywords: ['fishing', 'branching choices']
Enter an idea: Enter an idea based off of these keywords: ['world modification', 'mining']
Enter an idea: Enter an idea based off of these keywords: ['social mobility', 'community']
Enter an idea: Enter an idea based off of these keywords: ['antagonist', 'complex relationships']
Enter an idea: Enter an idea based off of these keywords: ['interaction', 'exploration']
Enter an idea:
```

Because the prompts are written without trailing newlines, they run together on
one line when input is piped in rather than typed.

The resulting `ideas/ideas-<timestamp>.txt` holds one line per pair, as recorded
in [`ideas/example.txt`](ideas/example.txt):

```
['complex relationships', 'fishing']: The innkeeper should purchase food from fishermen and sell it at an upcharge.
['mining', 'world modification']: Make changes in the mine persistent.
```

Keywords are shuffled before pairing, so the pairs differ from run to run even
when the same keywords are entered in the same order.

## Tests

The tests use `unittest` from the standard library. Run them from the
repository root:

```
python3 -m unittest discover -s tests
```

Every prompt is patched, so no test waits on real input.

[`.github/workflows/tests.yml`](.github/workflows/tests.yml) runs the same
commands on every push to `main` and on every pull request, against Python 3.8
and 3.13: `py_compile` over all four modules in `src/`, the test suite, and one
full run of the program with a 15-line fixture on stdin.

## Usage reporting

Usage reporting is on by default: Collide sends its name (`Collide`), its version and the events
`startup` (when the program starts) and `ideas-written` (when a session's ideas have been saved) to
[trace](https://danielstephenson.dev/usage-reporting) at `https://trace.danielstephenson.dev`.
Every event also carries a random installation ID (the tag `install`) so installations can be
counted rather than events. Nothing about you, your machine, your IP address, the keywords or the
ideas is sent. The report is made from a background thread, never blocks the program, and is
dropped silently if the service is unreachable.

The first launch writes a `settings.json` at the repository root and prints a one-line notice.

The installation ID is a random UUID kept in a file named `trace-install-id` in the user data
directory: `~/.local/share/collide/` on Linux (or `$XDG_DATA_HOME/collide/`),
`~/Library/Application Support/collide/` on macOS and `%APPDATA%\collide\` on Windows. It
identifies no person, account or address; delete the file to get a new one. Setting the environment
variable `TRACE_INSTALL_ID` sends that value instead and leaves the file alone. The file is only
created while reporting is on, so every opt-out below also stops it.

To turn reporting off, any one of these is enough:

- `"usage_reporting": {"enabled": false}` in `settings.json`:

  ```json
  {
    "usage_reporting": {
      "enabled": false
    }
  }
  ```

- the environment variable `TRACE_USAGE_REPORTING=off`, which turns off every program that reports
  to trace; any value but blank, `true`, `on`, `yes` or `1` does (`false`, `0`, `no`, a typo, ...)
- the environment variable `DO_NOT_TRACK=1` (see [consoledonottrack.com](https://consoledonottrack.com));
  any value but blank, `0`, `false`, `off` or `no` does

Every switch fails closed: `enabled` keeps reporting on only when it is `true` (or the string
`"true"`, `"on"`, `"yes"` or `"1"`), so `"false"`, `"off"`, `null` or a typo turn it off, and so does
`"usage_reporting": false` in place of the block. Collide never rewrites a `usage_reporting` entry
that is already there, so an opt-out stays put. Other spellings count as off too: a block written as `"usage-reporting"`, `"usageReporting"` or `"UsageReporting"` (or any spelling of "usage reporting") holding `false` or `"enabled": false`, and inside the block `"enable": false`, `"Enabled": false` or `"disabled": true`; the real `usage_reporting` block is then written with `"enabled": false` next to it rather than with reporting on.

The environment variables win over `settings.json`. The `endpoint` and `key` entries in the same
block select where reports go and the key they are sent with. The client is `src/trace_client.py`,
vendored from [trace-client-python](https://github.com/Stephenson-Software/trace-client-python);
the settings handling is in `src/usage_reporting.py`. Only a command-line run reports; the test
suite's direct `main()` calls do not, and the CI run sets `TRACE_USAGE_REPORTING=off`.

Details: https://danielstephenson.dev/usage-reporting

## How the screenshot was captured

`docs/images/collide.gif` was recorded on 2026-10-18 from a real run of `python3 src/collide.py` (Python 3.12) from the repository root, followed by `cat` of the ideas file it wrote, with `TRACE_USAGE_REPORTING=off` set so that no usage reports were sent. The pairs are the program's own shuffle; the script that typed the input wrote an idea from a short template for whichever pair was shown. The program was started in a pseudo-terminal, the input shown was typed into it by a script, and the recorded terminal output was rendered to an image with [pyte](https://github.com/selectel/pyte) and [Pillow](https://python-pillow.org/). Nothing in the output was edited; only the window frame was added.

## License

See [LICENSE](LICENSE).
