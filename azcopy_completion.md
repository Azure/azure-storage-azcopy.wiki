# azcopy completion

Generate the autocompletion script for the specified shell

## Synopsis

Generate the autocompletion script for azcopy for the specified shell.
See each sub-command's help for details on how to use the generated script.


## Usage

```bash
azcopy completion
```



## Global Options

These options are inherited from parent commands.

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--cap-mbps` | float64 | `0` | Caps the transfer rate, in megabits per second. Moment-by-moment throughput might vary slightly from the cap. If this option is set to zero, or it is omitted, the throughput isn't capped. |
| `--check-version` | bool | `false` | Check if a newer AzCopy version is available. |
| `--disable-telemetry` | bool | `false` | Opt out of sending usage telemetry, including Azure Storage account names and pseudonymous installation and job identifiers. |
| `--log-level` | string | `INFO` | Define the log verbosity for the log file, available levels: DEBUG(detailed trace), INFO(all requests/responses), WARNING(slow responses), ERROR(only failed requests), and NONE(no output logs). (default 'INFO'). |
| `--output-level` | string | `default` | Define the output verbosity. Available levels: essential, quiet. |
| `--output-type` | string | `text` | Format of the command's output. The choices include: text, json. The default value is 'text'. |
| `--trusted-microsoft-suffixes` | string | `` | Specifies additional domain suffixes where Azure Active Directory login tokens may be sent. The default is '*.core.windows.net;*.core.chinacloudapi.cn;*.core.cloudapi.de;*.core.usgovcloudapi.net;*.storage.azure.net;*.core.sovcloud-api.fr;*.core.sovcloud-api.sg;*.core.sovcloud-api.de'. Any listed here are added to the default. For security, you should only put Microsoft Azure domains here. Separate multiple entries with semi-colons. |


## Subcommands

| Command | Description |
|---------|-------------|
| [azcopy completion bash](azcopy_completion_bash) | Generate the autocompletion script for bash |
| [azcopy completion fish](azcopy_completion_fish) | Generate the autocompletion script for fish |
| [azcopy completion powershell](azcopy_completion_powershell) | Generate the autocompletion script for powershell |
| [azcopy completion zsh](azcopy_completion_zsh) | Generate the autocompletion script for zsh |


---

**Parent command:** [azcopy](azcopy)

