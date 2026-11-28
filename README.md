# Galimi

Galimi is a custom proof-of-work cryptocurrency created by Eddie Galimi. It is a fork of Monero, which is itself based on CryptoNote, and inherits Monero's privacy features, including ring signatures, stealth addresses, and confidential transactions.

This repository contains the core implementation: the daemon, command-line wallet, and related tools.

- **Coin:** GAL
- **Decimals:** 12
- **Supply:** No hard supply cap, perpetual emission
- **Premine:** Zero — the genesis coinbase is empty

## Table of Contents

- [Introduction](#introduction)
- [Specifications and emission](#specifications-and-emission)
  - [v17 emission curve](#v17-emission-curve)
  - [v18 time bonus and punishment](#v18-time-bonus-and-punishment)
  - [Current status](#current-status)
- [Links](#links)
- [Network](#network)
- [Compiling Galimi from source](#compiling-galimi-from-source)
  - [Dependencies](#dependencies)
  - [Cloning the repository](#cloning-the-repository)
  - [Build instructions](#build-instructions)
- [Running galimid](#running-galimid)
- [Pruning](#pruning)
- [Debugging](#debugging)
- [Credits and license](#credits-and-license)

## Introduction

Galimi uses a distributed peer-to-peer consensus network. Every transaction is cryptographically secured by the network, and individual wallets are controlled by a 25-word mnemonic seed that is displayed once when the wallet is created. Wallet files should be encrypted with a strong passphrase.

**Privacy:** Transactions are not easily revealed on the blockchain by default. Ring signatures provide untraceability and ambiguity, so transfers cannot easily be tied back to an individual user or computer. Stealth addresses ensure that only the sender and receiver can determine where a payment was sent.

**Decentralization:** Anyone can run the Galimi software, validate the integrity of the blockchain, and participate in the network using consumer-grade commodity hardware.

As with the upstream project, the repository on GitHub should be carefully considered before use in a production environment, unless it contains a patch for a particular show-stopping issue. For stability, use a tagged release where available.

## Specifications and emission

| Parameter | Value |
| --- | --- |
| Ticker | GAL |
| Decimals | 12 |
| Target block time | 120 seconds |
| Proof of work | Proof-of-work, inherited from Monero (RandomX family) |
| Supply cap | None |
| Premine | None — genesis coinbase is empty |
| Tail emission | None as a separate mechanism — see below |

### v17 emission curve

The v17 emission curve has been live since height 100.

The block reward is a pure function of the current difficulty:

```
block reward = GALIMI_CURVE[floor(log2(target))] GAL
where target = (2^256 − 1) / difficulty
```

Anchors:

- **255 GAL maximum** at difficulty 1
- **128 GAL** at the r=216 anchor (Monero-scale difficulty)
- **1 GAL minimum** at extreme difficulty

Because the reward depends only on current difficulty, it has no ratchet and no memory:

- When difficulty falls, the reward rises.
- When difficulty rises, the reward falls.

Emission is perpetual and never reaches zero. There is **no tail emission** and **no hard cap**. Total supply is therefore a function of difficulty history, not a fixed number set in advance.

### v18 time bonus and punishment

Hardfork v18 activates at mainnet height 40,000. It modifies the v17 reward with a multiplier based on block timing.

Let:

```
dt = this block's timestamp − previous block's timestamp (seconds)
```

The v17 base reward is multiplied as follows:

| dt (seconds) | Multiplier |
| --- | --- |
| dt < 30 | 150% |
| 30–59 | 125% |
| 60–119 | 110% |
| 120–240 | 90% |
| 241–600 | 75% |
| dt > 600 | 50% |

The reward never drops below 50% of the v17 base, so perpetual emission is preserved under v18.

Design intent: the bands are tilted to stay roughly emission-neutral over the natural block-time distribution, and they reward miners for keeping hashrate online consistently rather than arriving in bursts.

### Current status

As of 2026-11-27:

- Hardfork v17 is live.
- Chain height is approximately 37,745.
- Block reward is approximately 198 GAL at a difficulty of approximately 61,336.
- Hardfork v18 is scheduled to activate at height 40,000.

## Links

- Wallet & downloads: https://galimi.pregman.trade
- Block explorer: https://explore.pregman.trade
- Core repository: https://github.com/EddieExcel/galimi
- Wallet GUI repository: https://github.com/EddieExcel/galimi-gui

## Network

| Parameter | Value |
| --- | --- |
| P2P port | 28080 |
| RPC port | 28081 |
| Restricted public RPC port | 28089 |
| Data directory | `~/.galimi` |
| Daemon binary (release) | `galimid` |
| CLI wallet binary (release) | `galimi-wallet-cli` |
| GUI wallet binary (release) | `galimi-wallet-gui` |

Note: in the core source tree, the build targets and binaries are still named `monerod` / `monero-wallet-cli`. Release packages rename them to `galimid` / `galimi-wallet-cli`.

## Compiling Galimi from source

### Dependencies

The following table summarizes the tools and libraries required to build. A few of the libraries are also included in this repository (marked as "Vendored"). By default, the build uses the library installed on the system and ignores the vendored sources. However, if no library is found installed on the system, then the vendored source will be built and used. The vendored sources are also used for statically-linked builds because distribution packages often include only shared library binaries (`.so`) but not static library archives (`.a`).

| Dep | Min. version | Vendored | Debian/Ubuntu pkg | Arch pkg | Void pkg | Fedora pkg | Optional | Purpose |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GCC | 7 | NO | `build-essential` | `base-devel` | `base-devel` | `gcc` | NO | |
| CMake | 3.10 | NO | `cmake` | `cmake` | `cmake` | `cmake` | NO | |
| pkg-config | any | NO | `pkg-config` | `base-devel` | `base-devel` | `pkgconf` | NO | |
| Boost | 1.69 | NO | `libboost-all-dev` | `boost` | `boost-devel` | `boost-devel` | NO | C++ libraries |
| OpenSSL | 1.1.1 | NO | `libssl-dev` | `openssl` | `openssl-devel` | `openssl-devel` | NO | cryptography |
| libzmq | 4.2.0 | NO | `libzmq3-dev` | `zeromq` | `zeromq-devel` | `zeromq-devel` | NO | ZeroMQ library |
| libunbound | 1.4.16 | NO | `libunbound-dev` | `unbound` | `unbound-devel` | `unbound-devel` | NO | DNS resolver |
| libsodium | ? | NO | `libsodium-dev` | `libsodium` | `libsodium-devel` | `libsodium-devel` | NO | cryptography |
| libunwind | any | NO | `libunwind-dev` | `libunwind` | `libunwind-devel` | `libunwind-devel` | YES | Stack traces |
| libreadline | 6.3.0 | NO | `libreadline-dev` | `readline` | `readline-devel` | `readline-devel` | YES | Input editing |
| GTest | 1.5 | YES | `libgtest-dev` | `gtest` | `gtest-devel` | `gtest-devel` | YES | Test suite |
| ccache | any | NO | `ccache` | `ccache` | `ccache` | `ccache` | YES | Compil. cache |
| Doxygen | any | NO | `doxygen` | `doxygen` | `doxygen` | `doxygen` | YES | Documentation |
| Graphviz | any | NO | `graphviz` | `graphviz` | `graphviz` | `graphviz` | YES | Documentation |
| libhidapi | ? | NO | `libhidapi-dev` | `hidapi` | `hidapi-devel` | `hidapi-devel` | YES | Hardware wallet |
| libusb | ? | NO | `libusb-1.0-0-dev` | `libusb` | `libusb-devel` | `libusb1-devel` | YES | Hardware wallet |
| libprotobuf | ? | NO | `libprotobuf-dev` | `protobuf` | `protobuf-devel` | `protobuf-devel` | YES | Hardware wallet |
| protoc | ? | NO | `protobuf-compiler` | `protobuf` | `protobuf` | `protobuf-compiler` | YES | Hardware wallet |
| Rust | 1.85 | NO | `rustc`, `cargo` | `rust` | `rust` | `rust`, `cargo` | NO | FCMP++ crypto |

Install all dependencies at once on Debian/Ubuntu:

```
sudo apt update && sudo apt install build-essential cmake pkg-config libssl-dev libzmq3-dev libunbound-dev libsodium-dev libunwind-dev libreadline-dev libhidapi-dev libusb-1.0-0-dev libprotobuf-dev protobuf-compiler libboost-chrono-dev libboost-date-time-dev libboost-filesystem-dev libboost-locale-dev libboost-program-options-dev libboost-regex-dev libboost-serialization-dev libboost-system-dev libboost-thread-dev python3 ccache doxygen graphviz git curl
```

Install all dependencies at once on Arch:

```
sudo pacman -Syu --needed base-devel cmake boost boost-libs openssl zeromq unbound libsodium libunwind readline python ccache doxygen graphviz hidapi libusb protobuf rust
```

Install all dependencies at once on Fedora:

```
sudo dnf install gcc gcc-c++ cmake pkgconf boost-devel openssl-devel zeromq-devel unbound-devel libsodium-devel libunwind-devel readline-devel ccache doxygen graphviz hidapi-devel libusb1-devel protobuf-devel protobuf-compiler rust cargo
```

On macOS, install dependencies with the provided Brewfile: `brew update && brew bundle --file=contrib/brew/Brewfile`. On FreeBSD: `pkg install git gmake cmake pkgconf boost-libs libzmq4 libsodium unbound rust`. On openSUSE, use `zypper` to install the Fedora/Debian equivalents listed in the table above.

### Cloning the repository

Clone recursively to pull in needed submodule(s):

```
git clone --recursive -b galimi https://github.com/EddieExcel/galimi.git
```

If you already have a repo cloned, initialize and update:

```
cd galimi && git submodule init && git submodule update
```

Note: If there are submodule differences between branches, you may need to use `git submodule sync && git submodule update --init` after changing branches to build successfully.

### Build instructions

Galimi uses the CMake build system and a top-level Makefile that invokes cmake commands as needed.

#### On Linux and macOS

- Install the dependencies.
- Change to the root of the source code directory, check out the `galimi` branch, and build:

    ```bash
    cd galimi
    git checkout galimi
    make
    ```

    Optional: If your machine has several cores and enough memory, enable parallel build by running `make -j<number of threads>` instead of `make`. For this to be worthwhile, allow one core and about 2 GB of RAM per thread.

- The resulting executables can be found in `build/release/bin`. In the source tree they are named `monerod`, `monero-wallet-cli`, and related tools; release packages rename them as described in [Network](#network).

- Add `PATH="$PATH:$HOME/galimi/build/release/bin"` to `.profile`.

- Run Galimi with `monerod --detach` from a source build, or `galimid --detach` from a release package.

- Optional: build and run the test suite to verify the binaries:

    ```bash
    make release-test
    ```

    Note: the `core_tests` test may take a few hours to complete.

- Optional: to build binaries suitable for debugging:

    ```bash
    make debug
    ```

- Optional: build documentation in `doc/html` (omit `HAVE_DOT=YES` if `graphviz` is not installed):

    ```bash
    HAVE_DOT=YES doxygen Doxyfile
    ```

#### On Windows

Binaries for Windows can be built on Windows using the MinGW toolchain within the [MSYS2 environment](https://www.msys2.org). The MSYS2 environment emulates a POSIX system. The toolchain runs within the environment and cross-compiles binaries that can run outside of the environment as a regular Windows application.

Preparing the build environment:

- Download and install the [MSYS2 installer](https://www.msys2.org). Installing MSYS2 requires 64-bit Windows 10 or newer.
- Open the MSYS shell via the `MSYS2 MSYS` shortcut, update packages with `pacman -Syu`, then install dependencies:

    ```bash
    pacman -S mingw-w64-x86_64-toolchain make mingw-w64-x86_64-cmake mingw-w64-x86_64-boost mingw-w64-x86_64-openssl mingw-w64-x86_64-zeromq mingw-w64-x86_64-libsodium mingw-w64-x86_64-hidapi mingw-w64-x86_64-unbound
    ```

- Open the MingW shell via the `MSYS2 MINGW64` shortcut, clone, and build:

    ```bash
    git clone --recursive -b galimi https://github.com/EddieExcel/galimi.git
    cd galimi
    make release-static -j $(nproc)
    ```

The resulting executables can be found in `build/release/bin`. For debugging binaries, run `make debug -j $(nproc)` instead; they will be in `build/debug/bin`.

#### On FreeBSD

The project can be built from scratch by following the instructions for Linux above (but use `gmake` instead of `make`). If you are running Galimi in a jail, you need to add `sysvsem="new"` to your jail configuration, otherwise LMDB will throw the error message: `Failed to open lmdb environment: Function not implemented`.

#### On OpenBSD

Add the required packages with `pkg_add cmake gmake zeromq libiconv boost libunbound`, then build with `gmake`. If compilation runs out of memory, increase the data ulimit to 2 GB first: `ulimit -d 2000000`.

#### Cross compiling

You can also cross-compile static binaries on Linux for Windows and macOS with the `depends` system.

- `make depends target=x86_64-linux-gnu` for 64-bit Linux binaries.
- `make depends target=x86_64-w64-mingw32` for 64-bit Windows binaries.
- `make depends target=x86_64-apple-darwin` for Intel macOS binaries.
- `make depends target=arm64-apple-darwin` for Apple Silicon macOS binaries.
- `make depends target=aarch64-linux-gnu` for armv8 binaries.
- `make depends target=riscv64-linux-gnu` for RISC-V 64-bit binaries.

See the upstream `depends` documentation in the repository for the full list of targets and required packages.

#### Hardware wallet support

If you have an issue building with Trezor support, you can disable it by setting `USE_DEVICE_TREZOR=OFF`:

```bash
USE_DEVICE_TREZOR=OFF make release
```

## Running galimid

The build places the binary in the `bin/` sub-directory within the build directory from which cmake was invoked (repository root by default). Release packages provide the same daemon as `galimid`.

To run in the foreground:

```bash
./bin/galimid
```

From a source build, use `./bin/monerod` instead — it is the same daemon before the release rename.

To list all available options, run `./bin/galimid --help`. Options can be specified either on the command line or in a configuration file passed by the `--config-file` argument. To specify an option in the configuration file, add a line with the syntax `argumentname=value`, where `argumentname` is the name of the argument without the leading dashes, for example, `log-level=1`.

To run in the background:

```bash
./bin/galimid --log-file galimid.log --detach
```

Start `galimid` and it will sync with the Galimi network using the default data directory `~/.galimi`, P2P port 28080, and RPC port 28081.

To mine, start mining from the daemon or wallet once synced, providing your wallet address:

```
start_mining <address>
```

Mining can also be started from the wallet GUI. See https://galimi.pregman.trade for wallet downloads.

If you plan on hosting a public remote node, start `galimid` with `--restricted-rpc`. The restricted public RPC port is 28089.

On macOS, you may need to add the `--max-concurrency 1` option to `galimi-wallet-cli`, and possibly to `galimid`, if you get crashes refreshing.

## Pruning

A pruned blockchain stores only part of the historical chain data and can serve only part of that data to other peers, but is otherwise identical in functionality to a full blockchain. To use a pruned blockchain, it is best to start the initial sync with `--prune-blockchain`. It is also possible to prune an existing blockchain using the blockchain prune tool or the `--prune-blockchain` daemon option with an existing chain. Pruning an existing chain will temporarily require disk space to store both the full and pruned blockchains.

## Debugging

First, ensure you are running the latest version built from the GitHub repo.

On Unix systems, `gdb` can be used to obtain a stack trace from a stalled build, and `ulimit -c unlimited` can be used to enable core dumps. To analyse memory corruption, the build can be configured with the `-D SANITIZE=ON` cmake flag, or run under `valgrind`. See the upstream debugging notes in the repository history for detailed LMDB inspection commands using `mdb_stat` and `mdb_dump`.

## Credits and license

Galimi is based on Monero and CryptoNote. It is a fork, not a from-scratch implementation, and it does not claim authorship of the upstream code.

Portions copyright (c) 2014-2026, The Monero Project.  
Portions copyright (c) 2012-2013, The Cryptonote developers.

The code is released under the BSD-3 license — see the [LICENSE](LICENSE) file in this repository for the full text.
