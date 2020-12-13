# Services

## SCM Permissions

### Script Output

:construction: TODO :construction:

### Description

According to the [documentation](https://docs.microsoft.com/en-us/windows/win32/services/service-control-manager), the Service Control Manager (SCM) is _a Remote Procedure Call (RPC) server_ that provides an interface for managing services on a Windows machine either locally or remotely (e.g.: maintain the database of installed services, start/stop services, enumerate services, etc.). Special permissions can be configured on services to allow low privilege users to manipulate them through the SCM. Although access rights such as `SERVICE_START` (i.e. "start a service"), can usually be given without any worry, other ones such as `SERVICE_CHANGE_CONFIG` (i.e. "change the configuration of a service") may have unintended consequences and allow a low privilege user to execute arbitrary code as SYSTEM.

### Exploitation

:construction: TODO :construction:

### Remediation

:construction: TODO :construction:

## Registry Permissions

### Script Output

```console
+------+------------------------------------------------+------+
| TEST | SERVICES > Registry Permissions                | VULN |
+------+------------------------------------------------+------+
| DESC | Parse the registry and check whether the current user |
|      | can modify the configuration of any registered        |
|      | service.                                              |
+------+-------------------------------------------------------+
[+] Found 1 result(s).

Name              : SomeService
ImagePath         : C:\MyService\service.exe
User              : NT AUTHORITY\LocalService
ModifiablePath    : {Microsoft.PowerShell.Core\Registry::HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\SomeService}
IdentityReference : NT AUTHORITY\Authenticated Users
Permissions       : {ReadControl, AppendData/AddSubdirectory, ReadData/ListDirectory}
Status            : Running
UserCanStart      : True
UserCanRestart    : False
```

### Description

On Windows, the configuration of each installed service is saved in the registry under the key `HKLM\SYSTEM\CurrentControlSet\Services`. For example, if the name of a given service is `SomeService`, a registry key with the same name is created: `HKLM\SYSTEM\CurrentControlSet\Services\SomeService`, and is populated with some mandatory sub-keys and values. Since registry keys are securable objects, fine-grained access rights can be configured (in a similar way to file system folders for example). This means that low privilege users could be granted special permissions that are not present by default. Such permissions would allow low privilege users to alter the configuration of an existing service and therefore escalate their privileges.

### Exploitation

Exploitation depends on the rights that are reported by the script.

- `WriteData/AddFile` rights - In this case, a user can simply modify the `ImagePath` and `ObjectName` values, and execute an arbitrary file as SYSTEM.

- `AppendData/AddSubdirectory` rights - In this case, a user can create a `Performance` sub-key and make the WMI service load a specifically crafted DLL with SYSTEM privileges as described [here](https://itm4n.github.io/windows-registry-rpceptmapper-eop/).

⚠️ In both cases, the Service Control Manager needs to load the new configuration from the registry, which means that a service restart is required. The `UserCanStart` and `UserCanRestart` values that are reported by the script are here to help you quickly see if the current user can either start or restart the service. If the current user does not have the ability to restart the service, a machine reboot will be required.

### Remediation

:construction: TODO :construction:

## Binary Permissions

### Script Output

:construction: TODO :construction:

### Description

:construction: TODO :construction:

### Exploitation

:construction: TODO :construction:

### Remediation

:construction: TODO :construction:

## Unquoted Path

### Script Output

:construction: TODO :construction:

### Description

:construction: TODO :construction:

### Exploitation

:construction: TODO :construction:

### Remediation

:construction: TODO :construction:
