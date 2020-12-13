# Services

## SCM Permissions

### Script Output

TODO

### Description

According to the [documentation](https://docs.microsoft.com/en-us/windows/win32/services/service-control-manager), the Service Control Manager (SCM) is _a Remote Procedure Call (RPC) server_ that provides an interface for managing services on a Windows machine either locally or remotely (e.g.: maintain the database of installed services, start/stop services, enumerate services, etc.). Special permissions can be configured on services to allow low privilege users to manipulate them through the SCM. Although access rights such as `SERVICE_START` (i.e. "start a service"), can usually be given without any worry, other ones such as `SERVICE_CHANGE_CONFIG` (i.e. "change the configuration of a service") may have unintended consequences and allow a low privilege user to execute arbitrary code as SYSTEM.

### Exploitation

TODO

### Remediation

TODO

## Registry Permissions

TODO

## Binary Permissions

TODO

## Unquoted Path

TODO
