> [!IMPORTANT]
> The client and server must be compiled together in order to work properly. If one of them is an older version or has been modified, they will not connect.

> ❕The first step before making changes to the source code is getting it to compile. Intersect relies on dozens of external libraries and tools and our project is designed to fetch those dependencies automatically from Nuget or in the case of several libraries like `LiteNetLib`, these are “linked” in the repository via git submodules.❕

## Compiling using GitHub Actions `🟢Easy`

### Automated Builds

We use [GitHub Actions](https://github.com/AscensionGameDev/Intersect-Engine/actions) for building and packaging the latest updates for the engine. Releases with downloadable bundles can be found on the [Releases page on our GitHub repository](https://github.com/AscensionGameDev/Intersect-Engine/releases).

You can also use Actions to compile your solution using to `Intersect-Engine/.github/`

<img width="1015" height="485" alt="image" src="https://github.com/user-attachments/assets/84a533fd-db71-48aa-adc6-bfd9c490d415" />


## Compiling using Visual Studio

### Getting started

> [!NOTE]
> If you download the repository as a .zip file (or a tarball) instead of using `Git`, you are going to have to manually download our fork of our git submodule dependencies and copy them to the correct directories. We do not provide support for downloading as a .zip file, we only support using `Git`.

> [!NOTE]
> Before compiling, ensure that you have properly cloned the repository. You should see all of the below files in the `vendor/LiteNetLib` directory. If you do not have `vendor/LiteNetLib` or it is a file instead of a directory, or if it an empty folder, please ensure that you cloned via git and followed the [Getting started](https://github.com/AscensionGameDev/Intersect-Engine/blob/main/README.md#getting-started) section of the main repository’s `README.md`.

### Opening the project

![](https://www.ascensiongamedev.com/resources/filehost/bb694eabb570f22d541f87d1db2fc68f.png)

In order to get started open the `Intersect.sln` file in the Intersect-Engine folder. The solution should open in your preferred .NET development environment (e.g. Visual Studio 2022 or later).

### Compiling the project
In most cases all you should have to do is hit `Build -> Rebuild Solution` at the top of your Visual Studio window and it will fetch all the dependencies for you automatically.

If your build fails, please verify that you have downloaded all of the prerequisites and if a second build attempt doesn’t resolve the errors, please manually run `dotnet restore` in the repository root in a terminal/command line. 

> [!IMPORTANT]
> If you are on Linux or MacOS and did not run the setup script and you are seeing editor compilation issues, you need to disable the Windows-only editor project (Intersect.Editor).

Your first build will probably fail with errors. This is due to the project downloading the dependencies during a build that a successful build depends on.

The compiled version of Intersect can be found in the `bin` directories of each project. There will be a lot of xml files along side the executables but you should only really care about the .exe and .pdb files for the Client, Editor, and Server for now.

> [!WARNING]
> Please note, if you want to run your client or editor using the debugger you will need to [download and place the appropriate assets](https://github.com/AscensionGameDev/Intersect-Assets) in the `/assets/development/client` and `/assets/development/server` directories.