---
draft: true
title: Install studioctl
linktitle: Installation
description: How to install, check, update and uninstall studioctl, the command-line tool for Altinn Studio.
toc: true
---

Use studioctl, the command-line tool for Altinn Studio, to work on your app locally.

{{% notice warning %}}
{{% insert "content/altinn-studio/shared/studioctl/preview-warning.en.md" %}}
{{% /notice %}}

## Install studioctl

On macOS and Linux, run this command in a terminal.

```bash
curl -sSL https://altinn.studio/designer/api/v1/studioctl/install.sh | sh
```

On Windows, you can [check the signature before running the installation script]({{< relref "/altinn-studio/v9/develop-a-service/reference/cli/windows-signature" >}}).
The PowerShell command below downloads and runs the script immediately, without giving you a chance to check the signature first.

```powershell
iwr https://altinn.studio/designer/api/v1/studioctl/install.ps1 -useb | iex
```

The installer may ask where you want to install studioctl. It also installs the components studioctl needs to run the local test environment.

On Windows, the installer adds studioctl to your `PATH`. If you already have a terminal open, close it and open a new one before running studioctl.

## Check the installation

Run this command to see which version of studioctl you have.

```bash
studioctl --version
```

Check that your computer has the tools you need to work on your app, including the .NET SDK and one of Docker, Podman or Colima.

```bash
studioctl doctor
```

## Update studioctl

Run this command to get the latest version of studioctl.

```bash
studioctl self update
```

To install a specific version, add `--version`, for example `studioctl self update --version v0.1.0-preview.29`.

## Uninstall studioctl

Run this command to remove studioctl and its data from your computer.

```bash
studioctl self uninstall
```

The command stops the local test environment and deletes your studioctl sign-in details, settings and test data. It leaves your local copies of apps intact.

The command asks for confirmation before removing anything. Add `--yes` to skip the prompt.

## Next steps

- [Upgrade your app to v9](/nb/altinn-studio/v9/new-in-v9/upgrade/) (documentation available in Norwegian only)
- [Test your app locally](/nb/altinn-studio/v9/getting-started/development/localtest/local-dev/) (documentation available in Norwegian only)
