# About

Shows how to use the [ironrdp-agent](https://github.com/Devolutions/IronRDP/tree/master/crates/ironrdp-agent) to control a Windows machine via the Remote Desktop Protocol (RDP).

## Usage

Install rust.

Install `ironrdp-agent`:

```bash
wget -O- https://github.com/Devolutions/IronRDP/releases/download/ironrdp-agent-v0.2.0/ironrdp-agent-0.2.0-linux-x64.tar.gz | tar xzf - -C "$PWD"
alias ironrdp-agent="$PWD/ironrdp-agent"
#cargo install --git https://github.com/Devolutions/IronRDP.git --rev de18d6d59a6f13f2d0f56f8ddd92bf0f4a6fc680 ironrdp-agent
ironrdp-agent --help
ironrdp-agent --help-agent
```

Use `ironrdp-agent`:

```bash
ironrdp-agent \
    daemon \
    start \
    --skip-certificate-check
ironrdp-agent \
    daemon \
    status
# export AGENT_RDP_USERNAME=Administrator
# export AGENT_RDP_PASSWORD=vagrant
ironrdp-agent \
    connect \
    --server 192.168.8.22 \
    --username Administrator \
    --password vagrant \
    --prop desktopwidth:i:1280 \
    --prop desktopheight:i:720
ironrdp-agent \
    status
ironrdp-agent \
    query-props
ironrdp-agent \
    query-logs
ironrdp-agent \
    mouse-move \
    --x 38 \
    --y 690
ironrdp-agent \
    mouse-button \
    --button left \
    --pressed true
ironrdp-agent \
    mouse-button \
    --button left \
    --pressed false
ironrdp-agent \
    screenshot \
    desktop.png
xdg-open desktop.png
# NB you must install the Devolutions Agent inside the RDP server machine. e.g., using the powershell script:
#       $archiveUrl = 'https://github.com/Devolutions/devolutions-gateway/releases/download/v2027.1.0/DevolutionsAgent-2027.1.0-x64.msi'
#       $archivePath = "$env:TEMP\$(Split-Path -Leaf $archiveUrl)"
#       (New-Object System.Net.WebClient).DownloadFile($archiveUrl, $archivePath)
#       $logPath = "$archivePath.install.log"
#       # NB this installs the binaries to C:\Program Files\Devolutions\Agent.
#       # NB this installs and starts the DevolutionsAgent service (runs-as SYSTEM).
#       msiexec /i $archivePath /qn /L*v $logPath | Out-String -Stream
#       if ($LASTEXITCODE) {
#           throw "installation failed with exit code $LASTEXITCODE (0x$($LASTEXITCODE.ToString('X8'))). See $logPath."
#       }
#       Get-Service DevolutionsAgent
# see https://github.com/Devolutions/IronRDP/issues/1889
ironrdp-agent \
    now \
    capabilities
ironrdp-agent \
    now \
    exec \
    process \
    whoami.exe \
    --parameters '/all'
ironrdp-agent \
    now \
    pwsh \
    'whoami /all'
ironrdp-agent \
    now \
    pwsh \
    '$PSVersionTable'
ironrdp-agent \
    now \
    powershell \
    '$PSVersionTable'
ironrdp-agent \
    now \
    exec \
    process \
    query.exe \
    --parameters 'user'
# logoff.
ironrdp-agent \
    logoff
# or disconnect.
ironrdp-agent \
    disconnect
ironrdp-agent \
    status
ironrdp-agent \
    daemon \
    status
ironrdp-agent \
    daemon \
    stop
```

Install `ironrdp-viewer`:

```bash
wget -O- https://github.com/Devolutions/IronRDP/releases/download/ironrdp-viewer-v0.2.0/ironrdp-viewer-0.2.0-linux-x64.tar.gz | tar xzf - -C "$PWD"
alias ironrdp-viewer="$PWD/ironrdp-viewer"
#sudo apt-get update && sudo apt-get install libasound2-dev cmake
#cargo install --git https://github.com/Devolutions/IronRDP.git --rev de18d6d59a6f13f2d0f56f8ddd92bf0f4a6fc680 ironrdp-viewer
```

Use `ironrdp-viewer`:

```bash
# NB --drive in only supported when executed from a windows host.
ironrdp-viewer \
    --username Administrator \
    --password vagrant \
    --desktop-width 1280 \
    --desktop-height 720 \
    --scale-desktop 200 \
    --drive "host,$PWD" \
    192.168.8.22
```

## Alternatives

* https://github.com/FlaUI/FlaUI
* https://github.com/floatingbrij/desktop-pilot-mcp
* https://github.com/sh3ll3x3c/native-devtools-mcp
* https://github.com/thisnick/agent-rdp

## References

* https://github.com/Devolutions/IronRDP
