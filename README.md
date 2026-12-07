# TME Python Module

A small Python module that provides functions shared across the Nutanix v4 Python SDK code samples, so each sample does not have to repeat them.

## What It Provides

- `tme.utils.Utils`
  - `get_environment()`: reads the `--pc_ip`, `--username` and optional `-p`/`--poll` command line arguments, then prompts for the Prism Central password so it is never stored in plain text. Returns a `Config` object.
  - `confirm(message)`: asks the user a yes/NO question and returns `True` only for "yes".
  - `get_task(ext_id)`: gets the details of a Prism Central task.
  - `monitor_task(...)`: polls a Prism Central task and shows its progress until it finishes, then returns the elapsed time.
- `tme.utils.Config`: dataclass holding the Prism Central IP address or FQDN, username and password.
- `tme.apiclient.ApiClient`: creates a configured API client for any Nutanix v4 SDK namespace, e.g. `ntnx_vmm_py_client`.

## Requirements

- Python 3.9 or later
- [`uv`](https://docs.astral.sh/uv/)
- Access to a Nutanix Prism Central instance, running Nutanix Prism Central 7.6 or later

## Installation

Add the module to your project directly from this repository, pinned to a release tag:

```
uv add "tme @ git+https://github.com/nutanixdev/tme-public@v1.0#subdirectory=tme"
```

To move a project to a newer release, run the same command with the new tag.

## Usage

```python
import ntnx_vmm_py_client

from tme.utils import Utils
from tme.apiclient import ApiClient

utils = Utils()
script_config = utils.get_environment()

vmm_client = ApiClient(config=script_config, sdk_module="ntnx_vmm_py_client")
vmm_instance = ntnx_vmm_py_client.api.VmApi(api_client=vmm_client.api_client)
```

Run the script with your Prism Central details; it will prompt for your password:

```
uv run main.py --pc_ip <prism_central_ip> --username <prism_central_username>
```

## Versioning

Each release is a git tag, e.g. `v1.0`. Projects only receive changes when they are updated to a new tag, so existing code samples are never affected by changes they have not opted into.

## License

MIT. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for details.
