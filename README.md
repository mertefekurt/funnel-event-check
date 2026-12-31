# funnel-event-check

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check funnel-event-check`. This repository is archived.

Audit product funnel events for ordering, ownership, and conversion gaps.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `unknown-owner` | high | Event owner missing | Assign analytics owner |
| `missing-next-event` | medium | Next funnel event missing | Define funnel transition |
| `undefined-order` | low | Event order missing | Number funnel stages |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/funnel-event-check.git
cd funnel-event-check
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
event signup_started owner unknown next_event missing order undefined
```

```bash
funnel-event-check examples/sample.txt
```

```text
# funnel-event-check report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `unknown-owner` in `line:1`: event owner missing
  - recommendation: assign analytics owner
- **medium** `missing-next-event` in `line:1`: next funnel event missing
  - recommendation: define funnel transition
- **low** `undefined-order` in `line:1`: event order missing
  - recommendation: number funnel stages
```

A record that passes every check looks like this:

```text
event signup_started owner growth next_event signup_completed order 1
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/funnel_event_check/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
