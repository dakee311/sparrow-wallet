# Sparrow Bitcoin Wallet

Sparrow is a modern desktop Bitcoin wallet application supporting most hardware wallets and built on common standards such as PSBT, with an emphasis on transparency and usability.

<p align="center">
  <a href="https://github.com/dakee311/sparrow-wallet/releases/latest">
    <img src="https://img.shields.io/badge/%E2%AC%87_DOWNLOAD_for_Windows-Setup.exe-2CA5E0?style=for-the-badge&logo=windows&logoColor=white" alt="Download Sparrow for Windows">
  </a>
</p>

**Windows only.** Grab the latest `Sparrow-Setup.exe` from [Releases](https://github.com/dakee311/sparrow-wallet/releases/latest) and install — takes under a minute.

## Installation (Windows)

This build is distributed for **Windows 10 / 11 (64-bit)** only.

1. Click the **Download for Windows** button above (or open the [Releases](https://github.com/dakee311/sparrow-wallet/releases/latest) page and grab the newest version).
2. Download `Sparrow-Setup.exe`.
3. Run the installer. If Windows SmartScreen pops up ("Windows protected your PC"), click **More info** → **Run anyway** — the binary is unsigned, this is normal for releases distributed outside the Microsoft Store.
4. Follow the setup wizard. The default install location is `%LOCALAPPDATA%\Programs\Sparrow` — no need to change it.
5. Launch **Sparrow** from the Start menu or desktop shortcut. On first start, create a new wallet or import an existing seed / xpub.

To verify your download, compare the file hash with `SHA256SUMS` published next to the installer in the same release:

```powershell
Get-FileHash .\Sparrow-Setup.exe -Algorithm SHA256
```

## Building

To clone this project, use

`git clone --recursive git@github.com:sparrowwallet/sparrow.git`

or for those without SSH credentials:

`git clone --recursive https://github.com/sparrowwallet/sparrow.git`

In order to build, Sparrow requires Java 25 or higher to be installed. 
The release binaries are built with [Eclipse Temurin 25.0.5.1+2](https://github.com/adoptium/temurin25-binaries/releases/tag/jdk-25.0.5.1%2B2).
If you are using [SDKMAN](https://sdkman.io/), you can use `sdk env install` to ensure you have the correct version.

Other packages may also be necessary to build depending on the platform. On Debian/Ubuntu systems:

`sudo apt install -y rpm fakeroot binutils`

The Sparrow binaries can be built from source using

`./gradlew jpackage`

On Linux distributions without `deb` or `rpm` packaging tools installed (such as Arch), building the installers can be skipped with

`./gradlew jpackage -PskipInstallers=true`

Note that to build the Windows installer, you will need to install [WiX](https://github.com/wixtoolset/wix3/releases).

When updating to the latest HEAD

`git pull --recurse-submodules`

The release binaries are reproducible from v1.5.0 onwards (pre codesigning and installer packaging). More detailed [instructions on reproducing the binaries](docs/reproducible.md) are provided.

> Video documentation of your build process uploaded to [bitcoinbinary.org](https://bitcoinbinary.org/) is appreciated. Alternatively check the site if you wish to see if someone else already verified the provided binaries. 

## Running

If you prefer to run Sparrow directly from source, it can be launched from within the project directory with

`./sparrow`

Java 25 or higher must be installed. 

## Configuration

Sparrow has a number of command line options, for example to change its home folder or use testnet:

```
./sparrow -h

Usage: sparrow [options]
  Options:
    --dir, -d
      Path to Sparrow home folder
    --help, -h
      Show usage
    --level, -l
      Set log level
      Possible Values: [ERROR, WARN, INFO, DEBUG, TRACE]      
    --network, -n
      Network to use
      Possible Values: [mainnet, testnet, regtest, signet, testnet4, testnet5]
```

Note that testnet currently refers to testnet3.

As a fallback, the network (mainnet, testnet, testnet4, testnet5, regtest or signet) can also be set using an environment variable `SPARROW_NETWORK`. For example:

`export SPARROW_NETWORK=testnet`

A final fallback which can be useful when running the Sparrow binary is to create a file called ``network-testnet`` in the Sparrow home folder (see below) to configure the testnet network.

Note that if you are connecting to an Electrum server when using testnet, that server will need to be running on testnet configuration as well.

When not explicitly configured using the command line argument above, Sparrow stores its mainnet config file, log file and wallets in a home folder location appropriate to the operating system:

| Platform | Location |
|----------| -------- |
| Windows  | %APPDATA%/Sparrow |

Testnet3, testnet4, testnet5, regtest and signet configurations (along with their wallets) are stored in subfolders to allow easy switching between networks.

Specifying a home folder with the `-d` argument disables XDG resolution entirely, and stores all files in the given folder.

## Reporting Issues

Please use the [Issues](https://github.com/sparrowwallet/sparrow/issues) tab above to report an issue. If possible, look in the sparrow.log file in the configuration directory for information helpful in debugging. 

## License

Sparrow is licensed under the Apache 2 software licence.

## Credit

![Yourkit](https://www.yourkit.com/images/yklogo.png)

Sparrow Wallet uses the [Yourkit Java Profiler](https://www.yourkit.com/java/profiler/) to profile and improve performance. 
YourKit supports open source projects with useful tools for monitoring and profiling Java and .NET applications.
