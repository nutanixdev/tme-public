# TME Python Module

A small Python module that provides functions shared across the Nutanix v4 Python SDK code samples

Avoids the need to distribute a dedicated module with the code sample collection.

## What It Provides

- `tme.utils.Utils`
  - `get_environment()`: reads the `--pc_ip`, `--username` and optional `-p`/`--poll` command line arguments, then prompts for the Prism Central password so it is never stored in plain text. Returns a `Config` object.
  - `confirm(message)`: asks the user a yes/NO question and returns `True` only for "yes".
  - `get_task(ext_id)`: gets the details of a Prism Central task.
  - `monitor_task(...)`: polls a Prism Central task and shows its progress until it finishes, then returns the elapsed time.
- `tme.utils.Config`: dataclass holding the Prism Central IP address or FQDN, username and password.

## Requirements

- Python 3.9 or later
- [`uv`](https://docs.astral.sh/uv/)
- Access to a Nutanix Prism Central instance, running Nutanix Prism Central 7.6 or later

## Installation

The module is installed directly from this repository with `uv`, pinned to a release tag.

From your project directory, run:

```
uv add "tme @ git+https://github.com/nutanixdev/tme-public#subdirectory=tme" --tag v1.0.1
```

This adds `tme` to your project's dependencies, records the source in `pyproject.toml` and installs the module:

```toml
[project]
dependencies = [
    "tme",
]

[tool.uv.sources]
tme = { git = "https://github.com/nutanixdev/tme-public", subdirectory = "tme", tag = "v1.0.1" }
```

You can also add these two entries to `pyproject.toml` manually, then run `uv sync` to install the module.

Note: `tme` installs its own dependencies (`ntnx-prism-py-client`, `rich` and `urllib3`), so your project only needs to list the packages it imports directly.

## Updating

To move a project to a newer release, change the tag, e.g. `tag = "v1.0.1"`, then run `uv sync`. Projects that are not updated stay on their current release.

## Usage

```python
import ntnx_vmm_py_client

from tme.utils import Utils

utils = Utils()
script_config = utils.get_environment()

vmm_config = ntnx_vmm_py_client.Configuration()
vmm_config.host = script_config.pc_ip
vmm_config.port = "9440"
vmm_config.username = script_config.pc_username
vmm_config.password = script_config.pc_password
vmm_config.verify_ssl = False

vmm_client = ntnx_vmm_py_client.ApiClient(configuration=vmm_config)
vmm_instance = ntnx_vmm_py_client.api.VmApi(api_client=vmm_client)
```

Run the script with your Prism Central details; it will prompt for your password:

```
uv run main.py --pc_ip <prism_central_ip> --username <prism_central_username>
```

Every script also accepts an optional `--debug` flag. `get_environment()` returns its value as `script_config.debug`, and each script decides what additional output to show when it is set.

## Versioning

Each release is a git tag, e.g. `v1.0`. Projects only receive changes when they are updated to a new tag, so existing code samples are never affected by changes they have not opted into.

## License

MIT. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for details.
