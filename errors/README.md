# Error Catalog — urirun-connector-signal-gui

Consumer error catalog required by `wellmanifest/logs` for `urirun-connectors/urirun-connector-signal-gui` (`signal-gui://`).

## Operational Error Surface

`urirun-connector-signal-gui` automates Signal Desktop replies through screen capture, vision-LLM, and `kvm://`. Runtime failures surface via standard Python exceptions and command exit statuses rather than custom structured error codes.

## Emitted Structured Error Codes

| Code | Runbook | Summary |
| --- | --- | --- |

## Runbook Registration Rule

Whenever `urirun-connector-signal-gui` introduces a custom structured error code `{CODE}`, register it in the table above with a matching `errors/{CODE}.md` runbook.
