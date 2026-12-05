## Native hub.exe

This is the easiest option in case you just want to call Hub CTL from command-line.

Download [latest release](https://github.com/epam/hubctl/releases/latest/download/hub_Windows_x86_64.zip), unzip it, put `hub.exe` in `PATH`, and you're done with the install.

## Windows Subsystem for Linux

The [Windows Subsystem for Linux] lets developers run a GNU/Linux environment - including most command-line tools, utilities, and applications - directly on Windows, unmodified, without the overhead of a virtual machine.

Here we're assuming WSL 1 which is different from WSL 2. [WSL 2](https://docs.microsoft.com/en-us/windows/wsl/wsl2-index) is a true virtual machine (Hyper-V) but it is still work in progress on Microsoft side - the experience is not so polished as with WSL 1, and you [must](https://docs.microsoft.com/en-us/windows/wsl/wsl2-install) have Windows 10 build 18917 or later from the Windows Insider Program.

WSL could be [installed](https://docs.microsoft.com/en-us/windows/wsl/install-win10) from Microsoft Store. The examples below are given for the Ubuntu Linux distribution.

After Linux distribution is installed and initial user is configured, download and install `hub`:

```shell
curl -LJ "https://github.com/epam/hubctl/releases/latest/download/hub_$(uname -s)_$(uname -m).tar.gz" | tar xz -C /tmp
sudo mv /tmp/hub /usr/local/bin
```

Note, that this only gives you `hub`, yet actual software provisioning from local machine requires quite a bit of additional provisioning tools - such as [Terraform], kubectl, [Helm], etc., that you must install separately.

Inside WSL `C:\` is mounted under `/mnt/c` so it is straightforward to share files between Linux and Windows.

### Hub CTL extensions

Hub CTL is extendable via scripts. There is a number of well-know extensions, such as `hubctl pull`, `hub ls`, etc. hosted in [hub-extensions](https://github.com/epam/hub-extensions).

To install:

```shell
hubctl extensions install
```

## epam/toolbox with Docker Desktop

This is the most advanced and out-of-the-box feature-rich option.

[Install](https://hub.docker.com/editions/community/docker-ce-desktop-windows) [Docker Desktop].

We recommend to also install [Windows Terminal] from Microsoft Store for better terminal experience - tabs, [etc](https://github.com/microsoft/terminal).

### Powershell script

This script launches Toolbox container. You should go into Docker Desktop Settings > Resources > [File Sharing](https://docs.docker.com/docker-for-windows/#file-sharing) and make drive `C` available to your containers > Apply & Restart.

Save the script as [`toolbox-run.ps1`](https://github.com/epam/toolbox/blob/master/toolbox-run.ps1):

```PowerShell
$IMAGE = "agilestacks/toolbox:stable"
$TOOLBOX_SHELL = "/bin/bash"

$BASEDIR = (pwd).Path
$USER    = $env:UserName
$HOMEDIR = "/home/$USER"
$WINHOME = "C:\Users\$USER"
$homevol = "{0}:{1}" -f "$WINHOME", "$HOMEDIR"
$basevol = "{0}:{1}" -f "$BASEDIR", "/workspace"

echo $homevol
echo $basevol

& "C:\Program Files\Docker\Docker\resources\bin\docker.exe" run -ti --rm `
-h toolbox-"$env:computername" `
-e "USER=$USER" `
-e "UID=1000" `
-e "GID=1000" `
-e "HOME=$HOMEDIR" `
-e "SHELL=$TOOLBOX_SHELL" `
-e 'PS1=\u@\e[92m\h\e[0m \w $ ' `
-v "$homevol" `
-v "$basevol" `
--privileged=true `
--cap-add=NET_ADMIN `
-w "/workspace" `
"$IMAGE" "$args"

echo "Shutting down toolbox... bye!"
```

Run it and a PowerShell terminal window will open. The Toolbox is rather large image over 1GB size compressed so it will take a while to download an unpack first time.

Current directory will be mapped to `/workspace` and your Windows user home directory to `/home/<user name>`.

[Windows Subsystem for Linux]: https://docs.microsoft.com/en-us/windows/wsl/about
[Docker Desktop]: https://docs.docker.com/desktop/
[agilestacks/toolbox]: https://hub.docker.com/r/agilestacks/toolbox
[Windows Terminal]: https://aka.ms/windowsterminal
[Terraform]: https://www.terraform.io/
[Helm]: https://helm.sh/
