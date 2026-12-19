# How the Canon reaches Pi

[Packages](../../README.md) / [ControlPlane](../README.md) / Canon slots

The [ControlPlane extension](nyx-controlplane.md) selects one set of instructions for the active model. This is not an additional extension to install.

## If Pi reports `CP2 degraded`

1. Read the reason and recovery message. Check which model you selected.
2. Check its slot in the trusted package. Do not replace the missing instructions with another model’s text.
3. After repairing the installation, run `nyx-controlplane doctor` in the terminal and start a fresh session. Confirm that the warning no longer appears.

ControlPlane does not block commands or enforce file permissions.
