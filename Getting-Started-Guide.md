# Getting Started Guide

Welcome to SharkGo! This guide will help you get started with the installation and basic usage of SharkGo.

## Requirements

Before you begin, make sure your system meets the following requirements:

### Windows

- [.NET Framework 4.5.1 or newer](https://dotnet.microsoft.com/download/dotnet-framework) (pre-installed on Windows 8 & Windows 10)
- [iTunes](https://www.apple.com/itunes/download/) (Microsoft Store version or Win32/Win64 is fine)
- [Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145)

### Mac OSX

- [.NET 6.0 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/6.0) (macOS 10.13 "High Sierra" or newer) - **Make sure it's the x64 version, even if you have an M1/M2 Mac**

### Ubuntu

- [.NET 6.0 Runtime](https://docs.microsoft.com/en-gb/dotnet/core/install/linux-ubuntu) (only `dotnet-runtime-6.0` package is required)

## Download

To get started, visit the [Releases](https://github.com/sharklatan/SharkGo/releases) page and download the latest release.

## Running

Once you have downloaded SharkGo, follow these steps to run it on your system:

### Windows

1. Run the executable called `SharkGo.exe`.

### Mac OSX

1. Open the DMG file and drag the application to your Desktop or Applications folder.

2. Double-click to run the app.

### Ubuntu

1. Open your terminal and navigate to the directory where SharkGo is located.

2. Run the following commands:

   ```bash
   chmod +x ./SharkGo
   ./SharkGo


## Troubleshooting

If you encounter any issues while using SharkGo, refer to the following troubleshooting tips:

### Common Problems and Solutions

- **Q: My device doesn't show up on the list?**
  - A: Ensure that it is plugged in, you have trusted your PC, and that the device is visible on iTunes.

- **Q: Help, it says that it can't mount the image or some other generic error?**
  - A: Make sure your iDevice is trusted with the PC/Mac, and if everything you've tried is not working, usually a reboot of your device will fix the issue.

- **Q: Unable to load shared library 'imobiledevice' or one of its dependencies**
  - A: Set the environment variable `DYLD_LIBRARY_PATH` to the folder which has the `libimobiledevice` files, and run the project with specified framework and runtime. For example:
    ```shell
    export DYLD_LIBRARY_PATH=$HOME/SharkGo/SharkGo/bin/Debug/net6.0/runtimes/osx-x64/native
    dotnet run --project ./SharkGo/SharkGo.csproj --framework net6.0 --runtime osx-x64
    ```

### Ubuntu Users: Issue with "Refresh" Button Click

Some users have reported an error when clicking the "Refresh" button within the application. The error they've encountered is as follows:

**Unable to load shared library 'imobiledevice' or one of its dependencies.** In order to help diagnose loading problems, consider setting the LD_DEBUG environment variable: libimobiledevice: cannot open shared object file: No such file or directory

This issue has been observed on systems running Ubuntu 20.04 with version 1.6 of our application.

#### Solution

We've investigated this problem and have found a solution that might address it on your Ubuntu 20.04 system. Please follow these steps:

1. Download the `libimobiledevice.so` file from [here](http://security.ubuntu.com/ubuntu/pool/main/o/openssl1.0/) and place it in a location of your choice on your system. (you only need ```libssl1.0.0_1.0.2n-1ubuntu<latest version>_<arch>.deb```)

3. Open a terminal and navigate to the location where you placed the `libimobiledevice.so` file.

4. Run the following command to copy the file and rename it:

    ```shell
    cp libimobiledevice.so libimobiledevice
    ```

4. Ensure that version `libssl1.0.0` is installed on your system. This version isn't available by default on Ubuntu 20.04 onwards. You can download the corresponding deb file from [this link](http://security.ubuntu.com/ubuntu/pool/main/o/openssl1.0/). Then, install it using the following command:

    ```shell
    sudo apt install FILE_NAME.deb
    ```

Once you've completed these steps, you should be able to click the "Refresh" button without encountering the aforementioned error.

We hope this solution proves helpful. If you continue to experience issues, please feel free to [create an issue](https://github.com/sharklatan/SharkGo/issues) in our GitHub repository so that we can assist you further.
