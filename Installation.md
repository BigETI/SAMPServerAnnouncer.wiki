# Dependencies
Since this software requires atleast the .NET Core 2.0, you should make sure to install that to your distribution.
- https://dotnet.microsoft.com/
- https://www.mono-project.com/

# Installing on Linux

## Most desktop distributions like CentOS, Debian, Fedora, Ubuntu and derivatives
1. Get the latest stable version of [SAMPServerAnnouncer](https://github.com/BigETI/SAMPServerAnnouncer/releases) from one of the following resources:
- [SAMPServerAnnouncer-linux-x64.7z](https://github.com/BigETI/SAMPServerAnnouncer/releases/download/1.0/SAMPServerAnnouncer-linux-x64.7z)
- [SAMPServerAnnouncer-linux-x64.tar.gz](https://github.com/BigETI/SAMPServerAnnouncer/releases/download/1.0/SAMPServerAnnouncer-linux-x64.tar.gz)
- [SAMPServerAnnouncer-linux-x64.zip](https://github.com/BigETI/SAMPServerAnnouncer/releases/download/1.0/SAMPServerAnnouncer-linux-x64.zip)
2. Unzip contents in your server directory.
3. Configure "announce.json", read [this documentation](https://github.com/BigETI/SAMPServerAnnouncer/wiki/Configuration) for more information.

## Lightweight distributions using musl like Alpine Linux
1. Get the latest stable version of [SAMPServerAnnouncer](https://github.com/BigETI/SAMPServerAnnouncer/releases) from one of the following resources:
- [SAMPServerAnnouncer-linux-musl-x64.7z](https://github.com/BigETI/SAMPServerAnnouncer/releases/download/1.0/SAMPServerAnnouncer-linux-musl-x64.7z)
- [SAMPServerAnnouncer-linux-musl-x64.tar.gz](https://github.com/BigETI/SAMPServerAnnouncer/releases/download/1.0/SAMPServerAnnouncer-linux-musl-x64.tar.gz)
- [SAMPServerAnnouncer-linux-musl-x64.zip](https://github.com/BigETI/SAMPServerAnnouncer/releases/download/1.0/SAMPServerAnnouncer-linux-musl-x64.zip)
2. Unzip contents in your server directory.
3. Configure "announce.json", read [this documentation](https://github.com/BigETI/SAMPServerAnnouncer/wiki/Configuration) for more information.

# Installing on Windows
1. Get the latest stable version of [SAMPServerAnnouncer](https://github.com/BigETI/SAMPServerAnnouncer/releases) from one of the following resources:
- [SAMPServerAnnouncer-win-x86.7z](https://github.com/BigETI/SAMPServerAnnouncer/releases/download/1.0/SAMPServerAnnouncer-win-x86.7z)
- [SAMPServerAnnouncer-win-x86.tar.gz](https://github.com/BigETI/SAMPServerAnnouncer/releases/download/1.0/SAMPServerAnnouncer-win-x86.tar.gz)
- [SAMPServerAnnouncer-win-x86.zip](https://github.com/BigETI/SAMPServerAnnouncer/releases/download/1.0/SAMPServerAnnouncer-win-x86.zip)
2. Unzip contents in your server directory.
3. Configure "announce.json", read [this documentation](https://github.com/BigETI/SAMPServerAnnouncer/wiki/Configuration) for more information.

# Building from source
1. Clone https://github.com/BigETI/SAMPServerAnnouncer.git
2. Since it's a .NET Core 2.0 project, you can just use [dotnet](https://dotnet.microsoft.com/learn/dotnet/hello-world-tutorial/intro) or [mono](https://www.mono-project.com/docs/). Check the official documentation for the tools you are using.
3. Move the compiled binaries to your server directory.
4. Configure `announce.json`, read the [documentation](https://github.com/BigETI/SAMPServerAnnouncer/wiki/Configuration) at https://github.com/BigETI/SAMPServerAnnouncer/wiki/Configuration for more information.