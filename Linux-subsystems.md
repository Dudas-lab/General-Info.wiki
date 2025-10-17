This page is dedicated to setting up a linux based sub-system

# What is WSL?

Windows subsystem for linux (WSL) is a way to use linux based programs and tools within computers with Windows OS. This will create an another OS within Windows to use. To install the WSL run this code on **Powershell**:

<pre> wsl --install </pre>

This will install Ubuntu distro as a default which is enough for most tools. After installation you can open wsl.exe to connect your subsystem. 

First thing needs to be done is to set up your linux account with user name and password. 

Installation on Windows machine (Windows version 10+) can be done through Microsoft store.

![Potato, missing image, so sad](https://learn.microsoft.com/en-us/windows/wsl/media/wsl-install.png "a title")

Once the process of installing your Linux distribution with WSL is complete, open the distribution (Ubuntu by default) using the Start menu. You will be asked to create a User Name and Password for your Linux distribution.

This account will be considered the Linux administrator, with the ability to run sudo (Super User Do) administrative commands.

# Integrate to Visual Studio Code

Visual Studio Code, along with the WSL extension, enables you to use WSL as your full-time development environment directly from VS Code.

Visit the [VS Code install page](https://code.visualstudio.com/download) and select the Windows installer for your current system architecture. Install Visual Studio Code on Windows

When prompted to Select Additional Tasks during installation, be sure to check the Add to PATH option so you can easily open a folder in WSL using the code command.

Install the [Remote Development extension pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack). This extension pack includes the WSL extension, in addition to the Remote - SSH, and Dev Containers extensions, enabling you to open any folder in a container, on a remote machine, or in WSL.

The WSL extension splits VS Code into a “client-server” architecture, with the client (the user interface) running on your Windows machine and the server (your code, Git, plugins, etc) running "remotely" in your WSL distribution.

# How to expand the size of WSL2 Virtual Hard Disk

Expand VHD size using wsl --manage command on PowerShell.
<pre> wsl.exe --shutdown </pre> 
<pre> wsl --manage [distribution name] --resize [memory string] </pre> 
First. Terminate all WSL instances using the command wsl.exe --shutdown
Second. Run wsl --manage <distribution name> --resize <memory string>. Supported memory strings are of the form <Memory Value>B/M/MB/G/GB/T/TB. Decimal values are currently unsupported (e.g. 2.5TB).

# How to allow higher RAM usage on WSL2

At this point Windows provides a simple way. Go to Windows Subsystem for Linux Settings on Start menu and select the memory and processor count size.

![WSL setting image is missing, so sad](https://learn.microsoft.com/en-us/windows/wsl/media/wsl-settings.png "a title")




