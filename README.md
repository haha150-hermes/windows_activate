# windows_activate

Ansible role that activates **Windows 10/11 client** and **Windows Server
(2012R2 - 2025)** using [Microsoft Activation Scripts (MAS)](https://massgrave.dev)
— unattended, no interactive menus.

Works both as a [Ludus](https://github.com/Cybthesis/ludus) user-defined role
(one-shot range activation) and as a plain Ansible role in any playbook.

## Requirements

- Ansible core `>= 2.14`
- collection `ansible.windows` - install via a `requirements.yml` next to your playbook:

  ```yaml
  collections:
    - name: ansible.windows
  ```

  (Ludus resolves role collections from `meta/main.yml` automatically.)
- Target hosts: Windows 10/11, Windows Server 2012R2/2016/2019/2022/2025, reachable over WinRM
- The WinRM user must be a local administrator - the MAS wrapper self-elevates, no `become` is used (the default `sudo` become method is unsupported on Windows)
- Internet access on the target the first time (MAS downloads its payloads; TSforge can then also activate offline)

> **Trust model**: the role executes the script served live by `mas_script_url`
> (default: massgrave.dev's official endpoint). For fully deterministic runs, point
> `mas_script_url` at your own pinned fork/mirror of the MAS script.

## Activation methods

| Method        | MAS switch   | Applies to                          | License type                     |
|---------------|--------------|-------------------------------------|----------------------------------|
| `auto` (default) | HWID / Z-Windows | client → HWID, server → TSforge | permanent                        |
| `hwid`        | `/HWID`      | Windows 10/11 client only           | permanent digital license        |
| `tsforge`     | `/Z-Windows` | Windows client + Server, all editions | permanent (online or offline)  |
| `kms`         | `/K-Windows` | Server 2012+, client                | 180 days, auto-renewal task      |

`auto` is recommended: HWID for desktops, TSforge for servers, decided from the
facts Ansible already collected.

## Installation

### Via Ansible Galaxy

```
ludus ansible role add haha150-hermes.windows_activate
```

### From this repo

```
git clone https://github.com/haha150-hermes/windows_activate.git
ludus ansible role add -d ./windows_activate
```

## Usage (Ludus)

Add the role to a VM in your range config - roles are plain strings, variables go
in the sibling `role_vars:` block (full example in [`ludus-config.yaml`](ludus-config.yaml)):

```yaml
ludus:
  - vm_name: "{{ range_id }}-dc01"
    hostname: dc01
    template: win2022-server-x64-template
    vlan: 10
    ip_last_octet: 11
    roles:
      - haha150-hermes.windows_activate
    role_vars:
      mas_activation_method: tsforge
```

> The role string must match `ludus ansible roles list` output: use
> `haha150-hermes.windows_activate` if added from Galaxy, or `windows_activate`
> if added by cloning this repo.

Deploy only this role against existing VMs:

```
ludus range deploy -t user-defined-roles --only-roles haha150-hermes.windows_activate
```

## Usage (plain playbook)

```yaml
---
- hosts: windows
  roles:
    - role: haha150-hermes.windows_activate
      mas_activation_method: tsforge
```

## Role variables

| Variable                | Default                          | Description                                                        |
|-------------------------|----------------------------------|--------------------------------------------------------------------|
| `mas_activation_method` | `auto`                           | `auto`, `hwid`, `tsforge` or `kms`                                  |
| `mas_script_url`        | `https://get.activated.win`      | MAS wrapper endpoint (pin your own fork/mirror here)                |
| `mas_skip_if_activated` | `true`                           | Skip hosts whose Windows edition already reports licensed           |
| `mas_reboot`            | `false`                          | Reboot the host after activation                                    |
| `mas_timeout`           | `900`                            | Timeout in seconds for the MAS run / reboot                         |
| `mas_defender_toggle`   | `true`                           | Best-effort pause of Defender real-time protection during activation (never fails the run) |

Idempotency: the role queries `SoftwareLicensingProduct` first and changes nothing
when the host is already activated; re-running a converged range is a no-op.

## License

MIT — see [LICENSE](LICENSE). MAS itself: [massgrave.dev](https://massgrave.dev).
