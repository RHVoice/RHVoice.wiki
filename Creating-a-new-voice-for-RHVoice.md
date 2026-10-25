# Introduction
This tutorial is a detailed guide of creating new voice for RHVoice synthesizer.
It assumes that user has some practical skills regarding command-line environments, copying and editing files, and so on.
Also the access to some Linux system is needed, with sudo privileges for installing packages.
Windows WSL2 is enough.

The commands are written for Debian and Ubuntu.
Fedora uses other package names and needs a few extra steps; these are described in "On Fedora" parts next to the Debian commands.
All other commands are the same on both.

The knowledge of digital audio processing, recording, mastering, cutting is obvious as needed for preparing new voice audio files, but in this tutorial we'll work with ready to use datasets.

This tutorial  is divided into 3 parts:

- Part 1. Installation of common tools and system dependencies, which need them.
- Part 2. Running original HTS demo CMU ARCTIC SLT, to be sure, that everything works as it should. This step is optional.
- Part 3. Training the real voice for RHVoice.

# Part 1.  Installation of common tools.
Login to your Linux system.
If not using WSL2, but connecting to external server, run the screen session in case of connection interruption.

```
screen
```

To send screen session into background press the shortcut `ctrl+a` then the letter `d`.
To restore screen (even after reconnection) type `screen -r`

Below instructions assume, that `/home/user/` is the user's home folder.
In case of other user name, simply change `/home/user/` to e.g. `/home/john/` in all occurrences.

Using tilde `~` character can be conveniently used in commands for replacing path to user home directory.
It probably will not work placed in some configuration files, so we'll sometimes need to use full path.

## Main working directory
We'll start from creating the folder, where everything will be placed.

```
mkdir ~/tts
cd ~/tts
```

## System packages

### On Debian and Ubuntu
First, we'll install the compilers and the tools for downloading the sources.
`gfortran` is needed for building HTS 2.3 (see [Compiling HTS 2.3](#compiling-hts-23)).

```
sudo apt install build-essential gfortran git curl
```

Now it's time to install speech dispatcher development header libraries.

```
sudo apt-get install libspeechd-dev
```
In this part, we will also install other dependencies needed for compilation, to avoid installing these later, so that we can proceed further without any error.
```
sudo apt install gnulib
sudo apt install libx11-dev
sudo apt install libncurses-dev
sudo apt install gawk
sudo apt install csh
sudo apt install python-is-python3 python3-pip sox scons
sudo apt install libasound2-dev wget
```
The wget is needed when downloading praat.
The packages above are needed to build all tools properly.
The 32-bit libraries for HTK are installed later, in the [Compiling HTK](#compiling-htk) section.

### On Fedora
Fedora uses `dnf` and other package names.
One command installs everything from this section, and also the 32-bit libraries for HTK:

```
sudo dnf install \
  gcc gcc-c++ gcc-gfortran make git patch wget curl tar gzip bzip2 \
  speech-dispatcher-devel gnulib-devel ncurses-devel alsa-lib-devel \
  gawk tcsh python-unversioned-command python3-pip sox python3-scons \
  glibc-devel.i686 libX11-devel.x86_64 libX11-devel.i686 libatomic.x86_64 libatomic.i686
```

Fedora doesn't need `dpkg --add-architecture i386` and `apt update`: the 32-bit packages are in the normal x86_64 repository, and you install them by adding `.i686` to the package name.

**Write the `.x86_64` suffix for every package that you also install as `.i686`.**
Here that's `libX11-devel` and `libatomic`.
Without the suffix, dnf may install only the 32-bit version, and it doesn't warn about it:

- `gcc` requires `libatomic` without naming an architecture. When `libatomic.i686` is in the same transaction, dnf treats the requirement as met and doesn't install the 64-bit version.
- On Fedora 45, dnf treats the package names on the command line in the same way: `libX11-devel libX11-devel.i686` installs only `libX11-devel.i686`.

Without the 64-bit packages, the build fails later:

- without `libatomic.x86_64`, nothing links, and the first `./configure` (speech tools) stops with `C++ compiler cannot create executables`. The real cause is in `config.log`: `cannot find /usr/lib64/libatomic.so.1.2.0`.
- without `libX11-devel.x86_64`, SPTK configures without errors, but linking `xgr` fails with `skipping incompatible /usr/lib/libX11.so` and `cannot find -lX11`.

To check that both versions are installed, run:

```
rpm -q libatomic.x86_64 libatomic.i686 libX11-devel.x86_64 libX11-devel.i686
```

You should get four lines with versions, and none saying `is not installed`.
If something is missing, install exactly that package, for example `sudo dnf install libX11-devel.x86_64`.
If you have already configured SPTK without it, run its `./configure` again with the same options, and then `make`.

Package names on Debian and on Fedora:

| Debian / Ubuntu | Fedora | Notes |
| --- | --- | --- |
| `build-essential` | `gcc gcc-c++ make patch` | without `gcc-c++`, SPTK `make` stops in `bin/pitch` with `g++: not found` |
| `gfortran` | `gcc-gfortran` | HTS 2.3 |
| `git curl wget` | `git curl wget` | |
| `libspeechd-dev` | `speech-dispatcher-devel` | building RHVoice in part 3 |
| `gnulib` | `gnulib-devel` | |
| `libx11-dev` | `libX11-devel.x86_64` | with the suffix, see above |
| `libncurses-dev` | `ncurses-devel` | speech tools |
| `gawk` | `gawk` | |
| `csh` | `tcsh` | Fedora has no `csh` package, `tcsh` provides `/usr/bin/csh`. Without it, SPTK `configure` stops with `Cannot find csh` |
| `python-is-python3` | `python-unversioned-command` | provides the `python` command |
| `python3-pip` | `python3-pip` | |
| `sox` | `sox` | |
| `scons` | `python3-scons` | provides the `scons` command |
| `libasound2-dev` | `alsa-lib-devel` | |
| `gcc-multilib` | `glibc-devel.i686` | 32-bit HTK |
| `libx11-dev:i386` | `libX11-devel.i686` | 32-bit HTK |
| — | `libatomic.i686 libatomic.x86_64` | see [Compiling HTK](#compiling-htk) |
| `praat` | — | Fedora has no praat package, use the portable version |
| `libparallel-forkmanager-perl` | `perl-Parallel-ForkManager` | part 3 |
| `jq` | `jq` | part 3 |
| `screen` | `screen` | |

## praat binary
From now on, we have two options to optain praat:
* a) use the package manager of our distro or,
* b) we can use the portable version of praat, and place it somewhere. The newer the praat, the faster the processing, and there is a possibility to have better results, plus latest praat includes the latest bugfixes.
To download the latest portable version of praat, you can issue the following command
```
wget https://github.com/praat/praat/releases/download/v6.3.17/praat6317_linux64barren.tar.gz
tar -xvf praat6317_linux64barren.tar.gz
mv praat_barren praat
```
The archive contains a program called `praat_barren`. The `mv` command renames it to `praat`, because this name is used in the rest of this tutorial (in training.cfg in part 3).

When you have downloaded and installed praat, you will just need to write it's path to the config file.
If you want to install praat from your package repos, please issue your respective commands, for example:
sudo apt install praat
Praat in debian or ubuntu is older than it is in the wild. Newest portable version is recommended, because it's stable and more bug-free.

On Fedora there is no praat package, so use the portable version (option b).

To check that the portable version works, run:

```
./praat --version
```

It should print `Praat 6.3.17 (September 10 2023)`.
This program is statically linked, so it doesn't need any libraries from the system.

## Festival and Speech tools

### Problematic 2.4 version.
Official packages in 2.4 caused after compilation on newer compilers: siod error variable EOF Unbounded.
Instead of version 2.4 available on festvox.org, version 2.5.1 must be downloaded from github.

### Festival 2.5.1
```
git clone --recurse https://github.com/festvox/speech_tools.git
git clone --recurse https://github.com/festvox/festival.git
```

Having downloaded newer Speech tools and Festival repos, we'll configure and compile each of them.
Speech tools must be configured with the flags shown below.
They are needed with GCC 15 and newer, and do no harm with older versions.

```
cd speech_tools
./configure CFLAGS="-g -O2 -std=gnu17" CXXFLAGS="-g -O2 -std=gnu++17"
make
cd ../festival
./configure
make
cd ..
```

To check, run `festival/bin/festival --version`. It should print `Festival Speech Synthesis System: 2.5.1:current July 2020`.

### Why the extra flags
Without them, `make` in speech_tools fails on newer systems with errors like these:

```
editline.c:227:18: error: conflicting types for ‘getenv’; have ‘char *(void)’
editline.c:383:17: error: too many arguments to function ‘getenv’; expected 0, have 1
editline.c:385:9: error: too many arguments to function ‘tgetent’; expected 0, have 2
```

- GCC 15 and newer compile C as C23 by default. In C23, an empty parameter list `()` means "no arguments", but `siod/editline.c` declares functions in the old style (`extern char *getenv();`). `-std=gnu17` fixes this.
- GCC 16 compiles C++ as C++20 by default, which has `std::relation`. Speech tools has its own `relation()` function and uses `using namespace std`, so the name becomes ambiguous (`reference to ‘relation’ is ambiguous`). `-std=gnu++17` fixes this.
- `-g -O2` is there, because giving `CFLAGS` replaces the default `-g -O2` from configure.
- Festival doesn't need its own flags: its configure reads `speech_tools/config/user_flags.mak`, so it uses the same flags as speech tools. That's why both folders must be next to each other, and named exactly `speech_tools` and `festival`.

Some more things to know:

- Don't use `make -j`. The subfolders add objects to the same `lib/*.a` archives, and a parallel build corrupts them.
- If the first `make` already failed, clean the tree before running `./configure` again with the flags: run `git clean -xfd` inside `speech_tools`.
- The built tree can't be moved to another folder later: `bin/` contains links with full paths, and the path to `festival/lib` is compiled into the program.

## Speech Signal Processing Toolkit (SPTK)
> [Speech Signal Processing Toolkit (SPTK)](https://sp-tk.sourceforge.net/) is a suite of speech signal processing tools for UNIX environments, e.g., LPC analysis, PARCOR analysis, LSP analysis, PARCOR synthesis filter, LSP synthesis filter, vector quantization techniques, and other extended versions of them.

We have installed all needed dependencies so, we are ready to prepare the SPTK
Now, we'll download and uncompress the SPTK source files.

```
curl -LO https://downloads.sourceforge.net/project/sp-tk/SPTK/SPTK-3.11/SPTK-3.11.tar.gz
tar -xvf SPTK-3.11.tar.gz
cd SPTK-3.11
```

The SourceForge mirror `kumisystems.dl.sourceforge.net`, which older versions of this page used, no longer exists.
`downloads.sourceforge.net` redirects to a working mirror, that's why `curl` needs the `-L` option.

As earlier, we'll configure the package building:

```
./configure --prefix=$(pwd)/build CFLAGS="-g -O2 -std=gnu17"
```

The prefix parameter causes preparation of installing procedure (which we'll call later) to place final files in given directory: `$(pwd)` means present working directory, so install location will be in subfolder `build` of current directory.

The `CFLAGS` are needed for the same reason as in speech tools.
Without them, GCC 15 and newer stop in `bin/dct/dct.c` with `conflicting types for ‘getfp’; have ‘FILE *(void)’`.

### Patching the SPTK
Next step would be to call make.

Unfortunately before, we must correct some errors which would arise during compilation on newer GCC (Gnu C Compiler).

Some much older GCC would compile our SPTK without errors, but installation of so old compiler could be problematic itself.

#### Patching psgr.h.
First patch is to add extern before struct in line 46 of file psgr.h.

We could open the file, press `ctrl+shift+-` and manually enter line number 46, or use interesting feature of nano editor which allows us to open the file in desired line:

```
nano +46 bin/psgr/psgr.h
```

The line after modification should look like below one:

```
extern struct bbmargin {               /*  Bounding Box Margin  */
```

Save file and exit nano by pressing ctrl+x, then y, and confirm old file name by pressing Enter.

#### Patching psgr.c.
```
nano +80 bin/psgr/psgr.c
```

We must add following line in line 80:

```
struct bbmargin bbm;
```

Save and exit nano.

#### Patching with sed
Instead of using nano, you can make both changes with the commands below.
They do exactly the same: add `extern` in line 46 of psgr.h, and write the declaration into the empty line 80 of psgr.c.

```
sed -i '46s/^struct bbmargin {/extern struct bbmargin {/' bin/psgr/psgr.h
sed -i '80s/^$/struct bbmargin bbm;/' bin/psgr/psgr.c
```

To check the result, run:

```
sed -n 46p bin/psgr/psgr.h
sed -n 80p bin/psgr/psgr.c
```

It should print the two lines shown above.

Without these patches, linking `psgr` fails with `multiple definition of 'bbm'`, because GCC 10 and newer use `-fno-common` by default.

### Compiling SPTK.
Now we're ready to compile SPTK:

```
make
make install
cd ..
```

The step `make install` is needed to have all files in `build` subfolder, instead of each tool in separate folder.
This step was not needed earlier, when we compiled the Festival.

The `build/bin` subfolder now contains 139 programs.
One of them is `xgr`, which shows plots in an X11 window.
The RHVoice training scripts don't use it, so if you don't want X11, you can add `--without-x` to the configure command. `xgr` is then skipped, and you get 138 programs.

Last `cd ..` places us in our base `tts` directory, so we're ready to go further.

## HTS installation
HMM/DNN-based Speech Synthesis System (HTS) is the library used by RHVoice to generate speech.

Unfortunately, it's not a library itself, but a patch for HTK library, which must be extended by other component, called HD Code.

To make things even more interesting, getting the HTK and HD Code components, requires registration on the authors' website.

It seems a bit complicated, so let's go step by step.

### HTK registration
- First, go to [HTK registration page](https://htk.eng.cam.ac.uk/register.shtml).
- Fill in the registration form.
- Wait for the automatically generated email message containing password for entered user id.

### Downloading HTK and HD Code
Having the password, you can download below files directly, using curl, after replacing the userid and password by apropriate information in below commands:

```
curl -O https://userid:password@htk.eng.cam.ac.uk/ftp/software/HTK-3.4.1.tar.gz
curl -O https://userid:password@htk.eng.cam.ac.uk/ftp/software/hdecode/HDecode-3.4.1.tar.gz
```

### Compiling HTK
We want to compile HTK itself, and install it to some folder inside our tts working directory.
So the steps will be: tar, configure with prefix, make, make install:

```
tar -xvf HTK-3.4.1.tar.gz
cd htk
```

Before configuring and compiling, we need to install 32-bit tools.

On Debian and Ubuntu:
```
sudo apt install gcc-multilib
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install libx11-dev:i386
```

On Fedora, you already installed the 32-bit packages `glibc-devel.i686`, `libX11-devel.i686` and `libatomic.i686` in the [System packages](#system-packages) section, so skip this step.
HTK 3.4.1 is always built with `-m32` on x86_64, and here's what happens without them:

- without `glibc-devel.i686`, the first file doesn't compile: `gnu/stubs.h:7:11: fatal error: gnu/stubs-32.h: No such file or directory`;
- without `libatomic.i686`, everything compiles, but linking `HSLab` fails with `cannot find /usr/lib/libatomic.so.1.2.0`. GCC 16 on Fedora adds `-latomic_asneeded` to every link, and the 32-bit library is in a separate package;
- `libX11-devel.i686` is needed for `HSLab`, like `libx11-dev:i386` on Debian.

The HTK programs are 32-bit also when they run, so don't uninstall `glibc.i686` and `libX11.i686` later (they were installed together with the `-devel` packages).


```
./configure --prefix=$(echo ~)/tts/htk341
mkdir $(echo ~)/tts/htk341
```

The `$(echo ~)/tts/htk341` seems a bit strange, but we used earlier similar `$(pwd)` construction.
Basically, dollar and parentheses means for Bash (commands interpreter): run command in parentheses and place result inside the command line.
If instead `$(echo ~)` we would use `~` character only, the configure script will  answer, that prefix must be an absolute path.

Before running make, we must automatically replace spaces to tab characters in line 77 of `HLMTools/Makefile`. Spaces was good in MakeFile years ago, but not now.

```
sed -i '77s/        /\t/' HLMTools/Makefile
make
make install
```

Without this `sed` fix, `make` stops with `Makefile:77: *** missing separator (did you mean TAB instead of 8 spaces?).  Stop.`

Finally we'll remove the htk sources directory, to generate its' clean copy from archive for applying HTS patch.

```
cd ..
rm -r htk
```

We can check, that HTK 3.4.1 binaries (34 programs) are placed in `~/tts/htk341/bin` folder.

### Downloading HTS
For RHVoice-related tasks we'll need HTS 2.3 and older 2.2.

```
curl -O https://hts.sp.nitech.ac.jp/archives/2.3/HTS-2.3_for_HTK-3.4.1.tar.bz2
tar -xvf HTS-2.3_for_HTK-3.4.1.tar.bz2
```

All files were uncompressed to current folder, not to separate one, as previously.

We'll repeat the steps for HTS 2.2:

```
curl -O https://hts.sp.nitech.ac.jp/archives/2.2/HTS-2.2_for_HTK-3.4.1.tar.bz2
tar -xvf HTS-2.2_for_HTK-3.4.1.tar.bz2
```

### Compiling HTS 2.3
We'll uncompress clean copy of htk, apply HTS 2.3 patch on it, then configure, make, and make install.
Fortunately, no configure or MakeFile corrections will be needed now, but along with htk, we must uncompress HDecode too.

`gfortran` (`gcc-gfortran` on Fedora) must be installed, see [System packages](#system-packages).
Run configure **without** `CFLAGS`.

```
tar -xvf HTK-3.4.1.tar.gz
tar -xvf HDecode-3.4.1.tar.gz
cd htk
patch -p1 -d . < ../HTS-2.3_for_HTK-3.4.1.patch
./configure --prefix=$(echo ~)/tts/hts23
mkdir $(echo ~)/tts/hts23
make
make install
cd ..
rm -r htk
```

The output of configure must contain these two lines:

```
checking host system type... x86_64-unknown-linux-gnu
checking whether to compile in 32-bit or 64-bit mode... 64-bit
```

If they are missing, configure didn't find gfortran. Install it, remove the htk folder, and start this section again.

We can check, that `~/tts/hts23/bin` contains newly installed binaries (23 programs).

#### Why without CFLAGS
Older versions of this page used `./configure … CFLAGS="-DARCH=linux"`. With GCC 14 and newer, that doesn't compile.

In the configure script from the HTS 2.3 patch, the detection of the system (`AC_CANONICAL_HOST`) runs only when a Fortran compiler is found (Fortran is used for the L-BFGS method).
Without Fortran, the `$host` variable is empty, so configure skips all settings for Linux: `-ansi`, `-D_SVID_SOURCE`, `-DOSS_AUDIO`, and the definition of `ARCH`.
`CFLAGS="-DARCH=linux"` was meant to add the missing `ARCH`, but on newer GCC it fails either way:

- without Fortran, there is no `-ansi`, and in the default GNU mode `linux` is a built-in macro equal to `1`. So `ARCH` becomes a number, but `esignal.c` uses it as a string. Since GCC 14 this is an error: `passing argument 2 of ‘strcmp’ makes pointer from integer without a cast [-Wint-conversion]`;
- with Fortran, configure adds `-ansi` and `-D'ARCH="x86_64"'`, and `-DARCH=linux` overrides it. In `-ansi` mode there is no `linux` macro, so the error is `‘linux’ undeclared (first use in this function)`.

#### HTS 2.3 without gfortran
If you can't install gfortran, this configure command works too:

```
./configure --prefix=$(echo ~)/tts/hts23 CFLAGS='-g -O2 -ansi -D_SVID_SOURCE -DOSS_AUDIO -DARCH=\"x86_64\"'
```

Copy the quotes and backslashes exactly: writing `-D'ARCH="x86_64"'` inside `CFLAGS` breaks the configure tests (`C compiler cannot create executables`).
`HMGenS` built this way doesn't have the L-BFGS method.
The RHVoice HTS scripts use `OPTKIND=NEWTON` by default, so for normal training this doesn't matter.

### Compiling HTS 2.2
Basically, we must repeat the same steps for HTK 2.2.

```
tar -xvf HTK-3.4.1.tar.gz
tar -xvf HDecode-3.4.1.tar.gz
cd htk
patch -p1 -d . < ../HTS-2.2_for_HTK-3.4.1.patch
./configure --prefix=$(echo ~)/tts/hts22
mkdir $(echo ~)/tts/hts22
make
make install
cd ..
rm -r htk
```

`~/tts/hts22/bin` should now contain 23 programs.
In the HTS 2.2 patch, the system detection doesn't depend on Fortran, so this version builds correctly also without gfortran (then without the L-BFGS method).

## Downloading and compiling HTS engine
> [The HTS engine](https://hts-engine.sourceforge.net) is software to synthesize speech waveform from HMMs trained by the HMM-based speech synthesis system (HTS).

```
curl -LO "https://downloads.sourceforge.net/project/hts-engine/hts_engine%20API/hts_engine_API-1.10/hts_engine_API-1.10.tar.gz"
tar -xvf hts_engine_API-1.10.tar.gz
cd hts_engine_API-1.10
./configure --prefix=$(echo ~)/tts/hts_engine_api110
mkdir $(echo ~)/tts/hts_engine_api110
make
make install
cd ..
rm -r hts_engine_API-1.10
```

New package is installed in `~/tts/hts_engine_api110`.

## Checking the installation
To check that all tools were built, run:

```
cd ~/tts
./praat --version
festival/bin/festival --version
ls SPTK-3.11/build/bin | wc -l
ls htk341/bin | wc -l
ls hts23/bin | wc -l
ls hts22/bin | wc -l
ls hts_engine_api110/bin
htk341/bin/HCopy -V | grep -m1 HCopy
hts23/bin/HERest -V | grep -m1 HERest
hts22/bin/HERest -V | grep -m1 HERest
hts_engine_api110/bin/hts_engine 2>&1 | sed -n 2p
echo 1 2 3 | SPTK-3.11/build/bin/x2x +ad | SPTK-3.11/build/bin/x2x +da | tr '\n' ' '; echo
```

The output should be:

```
Praat 6.3.17 (September 10 2023)
festival/bin/festival: Festival Speech Synthesis System: 2.5.1:current July 2020
139
34
23
23
hts_engine
HCopy      3.4.1      CUED   12/03/09  : $Id: HCopy.c,v 1.1.1.1 2006/10/11 09:54:59 jal58 Exp $
HERest     3.4.1      CUED   12/03/09  : $Id: HERest.c,v 1.54 2015/12/21 02:02:24 uratec Exp $
HERest     3.4.1      CUED   12/03/09  : $Id: HERest.c,v 1.49 2011/06/16 04:18:29 uratec Exp $
Version 1.10 (http://hts-engine.sourceforge.net/)
1 2 3
```

The two `HERest` lines differ in the file version: `1.54 … 2015` is HTS 2.3, and `1.49 … 2011` is HTS 2.2.
If you built SPTK with `--without-x`, the third line is 138 instead of 139.

The steps of part 1 were tested in October 2026 on Debian 13 (GCC 14), Ubuntu 26.04 (GCC 15), Fedora 44 and Fedora 45 (GCC 16).

Now we're ready to go to part 2 of this tutorial.

# Part 2. (optional), can be skipped, Running original HTS demo CMU ARCTIC SLT.
This part is optional, intended only for advanced users, who wants to better understand the internal of voice creation processes.
<details>
<summary>
Show me this optional content.
</summary>

The goal of this part is to ensure, that all downloaded components work correctly, so we'll be able to start in RHVoice way in next part.
CMU arctic SLT is one of sample voice data used by Festival speech synthesis system.

HTS demo CMU ARCTIC SLT is a package generated from Festival's one, but prepared for easy usage in HTS.
It demonstrates the process of voice generation for HTS.

RHVoice uses some steps from this demo, some steps are modified, but for sure understanding original HTS workflow will help us to understand RHVoice's way.

## Downloading
Ensure that we're still in our base working directory (/home/user/tts), download and uncompress the file :

```
cd ~/tts
curl -O https://hts.sp.nitech.ac.jp/archives/2.3/HTS-demo_CMU-ARCTIC-SLT.tar.bz2
tar -xvf HTS-demo_CMU-ARCTIC-SLT.tar.bz2
cd HTS-demo_CMU-ARCTIC-SLT
```

## Patching and configuring
Originally, most time-consuming training stage is run in background.
We're using WSL or screen on real server, so background is not needed, but makes things a bit more complicated.

Second problem which we'll solve is to ensure, that PERL interpreter correctly finds the configuration file.

For this to happen, we must patch line 52 of Makefile.in, adding `./` before scripts (in both occurences), and deleting last `&` character.

So:
```
nano +52 Makefile.in
```

and the line after modifications should look like below:

```
	@PERL@ ./scripts/Training.pl ./scripts/Config.pm > log 2>&1
```

After saving the modified file, we can run configuration script, giving as parameters paths to all needed tools.

Remember to preserve backslashes at the end of lines, they're instructing shell, that started command will be continued in next line.

```
./configure --with-fest-search-path=$(echo ~)/tts/festival/examples \
  --with-sptk-search-path=$(echo ~)/tts/SPTK-3.11/build/bin \
  --with-hts-engine-search-path=$(echo ~)/tts/hts_engine_api110/bin \
  --with-hts-search-path=$(echo ~)/tts/hts23/bin
```

If everything went well, and configure found all needed tools, the Makefile was generated.

## Running
After we run Makefile processing, the data will be analyzed, statistical voice synthesis model will be built, and finally some sample sentences will be synthesized in wav files.
It may take few hours, especially the training.pl script, which call we seen before in Makefile.in.

Starting the operation is as simple as executing:
```
make
```

Now, having pretty much time, we can try to understand a bit what is already going on...

## Waiting and understanding
`make` command processes the Makefile and runs so-called targets, described there.
We can think about targets as named procedures. For source code compilation, for which make is often used, targets are also a single or multiple source or object files.

The configure command is a Bash script (analogous to batch scripts in Windows).
One of processes there is to take `Makefile.in` as a template, and generate real Makefile with given parameters.
For example @perl@ in line 52 which we modified, will be replaced by path to PERL tool.

The configure script is also generated from configure.ac template, by other tool autoconf.

### Data types

The [Preparing data to train an HTS voice](https://www.cs.columbia.edu/~ecooper/tts/data.html) excellent document, contains short explanation of the process and used file formats.

To summarize used data types:

- Text - textual phrase.
- utterance - linguistic representation of textual phrase (Festival .utt format).
- lab: hts.lab format, flattened .utt, showing phonemes in context.
- raw: audio representation of textual phrase (.raw format). The raw audio is data-only format, without any header, so we must know the files parameters (sample rate, bits per sample, mono or stereo, little or big endian) to process or play such file. For some, perhaps historical reasons, Festival and other speech tools works on such files, not on wav.
- lf0: log fundamental frequency. Derived from raw audio analysis.
- bap: band a-periodicities. Derived from raw audio analysis.
- mgc: Mel-Generalised Cepstrum. Derived from raw audio analysis.
- questions: language-specific files used in decision trees of training.

Some more thorough explanations of some specific file formats can be found in [Getting started with the Merlin Speech Synthesis Toolkit](https://jrmeyer.github.io/tts/2017/02/14/Installing-Merlin.html)

### Folder structure
In original HTS-demo_CMU-ARCTIC-SLT we have two folders: data and scripts.

The `scripts` folder contains the Training.pl script, and its' configuration in Config.pm file.

The `data` folder contains few set of files.

- data/raw - audio in raw format.
Each file has name consisting of some constant prefix and number,e.g. `cmu_us_arctic_slt_a0001.raw`.
- data/scripts: scripts related to this set of data in languages such interesting as PERL, SIOD (Festival system, files .scm), AWK.
- data/txt: text of each audio file, with file basename same as files in data/raw, but with txt extension.
- data/utts: utterances in utt format. Most probably generated by the text2utt tool from Festival based on data/txt.
- data/labels/gen:  labels for test synthesis generation. Named alice01 to alice40. Generated at the end testing wav files will have the same base names.
- data/win: window files for parameter generation: bap, lf0, mgc .win1, .win2 and .win3.

### Main Makefile
The main Makefile contains 3 interesting targets: all, data and voice.
- all: target used when no other is passed as a parameter to make command. After colon, targets belonging to all are listed: data, voice.

Alternatively in Makefile syntax, indented lines below the target name, are the commands which should be executed as given target procedure.

### make clean
Calling `make clean` would execute the cleaning procedure, often used in compilation processes to clear all intermediate and result files, to later be able to generate everything from scratch.

### make data
`make data` enters the data folder, and executes `make` on Makefile present there.

Investigating the Makefile, we have:
```
all: analysis labels
analysis: features cmp
labels: lab mlf list scp
```

So, all targets in order are: features, cmp, lab, mlf, list, scp.

#### Data make features
For each .raw file:

- Saves base frequency to lf0/basename.lf0;
- Saves Mel Generalised Cepstrum to mgc/basename.mgc;
- Saves band a-periodicities to bap/basename.bap.

#### Data make cmp: composing training data.
For each .raw file: composes data from bap, lf0 and mgc to cmp/basename.cmp using scripts/window.pl script.

#### Data make lab: Extracting monophone and fullcontext labels
For each .utt file: generates labels/mono/basename.lab and labels/full/basename.lab.

labels/full are phonemes in context, and labels/mono are each single phonemes without context.

#### Data make mlf: Generating monophone and fullcontext Master Label Files (MLF)
Creates labels/mono.mlf and labels/full.mlf files.

#### Data make list: Generating a fullcontext model list file
Creates list of unique labels to lists/full.list and "list file which includes unseen models" to lists/full_all.list.

Also monophone list file in lists/mono.list

For each labels/full/basename.lab and labels/mono/basename.lab: requires cmp/basename.cmp, but doesn't use it.

#### Data make scp: Generating a training data script
Lists all cmp/basename.cmp to file train.scp.

Lists all label/gen/basename.lab to file gen.scp.

### make voice
`make voice` would simply run the `./scripts/Training.pl` perl script.

#### Config.pm
This file contains configuration of training process.

Generated by configure command from Config.in template file.

- Settings section contains some variables related to used synthesis (e.g. `$spkr        = 'slt';`), many related to mathematical model statistics and internal operation arrays.
- Two especially interesting are: `qnum = '001'; ver = '1';` All files generated by Training, will be stored in somefolder/q{qnum}/ver{ver}.
- Section "Directories & Commands" (starting in line 210) shows how many external utils will be used in the training process. Every path is properly setup by configure command, so nothing to change here.
- Finally, section "Switch" allows to switch off some stages of training process, if they were done earlier. It shows main stages of the Training.pl script.

#### Training.pl
- Works on data/scp/train.scp files list.
- Generates voice in HTS format.
- Generates sample synthesis based on  data/scp/gen.scp files list.

All files are stored in somefolder/q001/ver1/, where somefolder is:

- gen: generated samples. `gen/qst001/ver1/hts_engine` folder will contain alice01 to alice40 in few formats, final audio in .raw and .wav. Listening to it, we can say, that it sounds very similar to SLT voice from RHVoice, which is rather expected observation.
- voices: final voices. `voices/qst001/ver1` contains `cmu_us_arctic_slt.htsvoice`, and many other files.
- Other folders, e.g. configs, edfiles, proto, are most probably intermediate files which can be used for continuing interrupted training, or running its' different stages after some advanced parameters tuning.

Comparing the `voices/q001/ver1` folder to some RHVoice voice folder, e.g. `AppData\Roaming\nvda\addons\RHVoice-voice-English-Slt\data\24000` we see, that files lists are similar:
- Both contains: dur.pdf, lf0 (.pdf, .win1, .win2, .win3), mgc (.pdf, .win1, .win2, .win3), tree-dur.inf, tree-lf0.inf, tree-mgc.inf.
- Only RHVoice contains: bap (.pdf, .win1, .win2, .win3), bpf.txt, tree-bap.inf, and voice.data.

</details>

# Part 3. Creating the real voice for RHVoice.
The goal of this part is to create fully qualified voice for RHVoice.

## Installation
We installed all needed dependencies. In the next step, we are going to install python tools which are used by voice building utils.

We'll install them into a Python virtual environment: a separate folder with its own Python packages.
This is safer than installing them into the system Python, because pip can't break the packages installed by the distribution.
Newer Debian and Ubuntu even refuse `pip install` outside a virtual environment, with the error `externally-managed-environment`.

### Creating the virtual environment
First, install the venv support and the Python headers.
`webrtcvad` and `pyworld` don't have ready-made packages for every Python version, so pip may need to compile them; without the headers this fails with `fatal error: Python.h: No such file or directory`.

On Debian and Ubuntu:

```
sudo apt install python3-venv python3-dev
```

On Fedora (venv support is already part of Python there):

```
sudo dnf install python3-devel
```

Now create the virtual environment in `~/tts/venv`, and activate it:

```
python3 -m venv ~/tts/venv
source ~/tts/venv/bin/activate
```

After activating, the command prompt starts with `(venv)`, and the `python`, `python3` and `pip` commands use the virtual environment.

### Installing the Python packages
With the virtual environment active, install the packages:

```
pip install "setuptools<82"
pip install matplotlib argparse cython pysoundfile
pip install numpy scipy webrtcvad pyworld tqdm
```

- `pyworld` and `webrtcvad` need the `pkg_resources` module from setuptools. A new virtual environment has no setuptools, and setuptools 82 and newer don't contain `pkg_resources` any more. Without the first command, voice-building-utils stops with `ModuleNotFoundError: No module named 'pkg_resources'`.
- Because of this, voice-building-utils prints the warning `UserWarning: pkg_resources is deprecated as an API` every time it starts. It's harmless and can be ignored.
- `tqdm` shows progress bars in voice-building-utils, and voice-building-utils doesn't start without it.

**Activate the virtual environment every time you open a new terminal** (also in a new screen window, or after restarting WSL), before running any voice-building-utils or make command in this part:

```
source ~/tts/venv/bin/activate
```

Otherwise the system Python is used, and voice-building-utils stops with `ModuleNotFoundError: No module named 'scipy'`.
To leave the virtual environment, type `deactivate`.

### Perl module and jq
Before going forward, we need to install one more package needed for training the voices, that is parallel perl module, which allows us to specify more processor cores for speeding up training. For now, we can specify up to 4 cores.
We will also install jq to make our life easier whe editing json syntax structure.
```
sudo apt install libparallel-forkmanager-perl jq
```

On Fedora, the Parallel::ForkManager module is in the `perl-Parallel-ForkManager` package:

```
sudo dnf install perl-Parallel-ForkManager jq
```

### Cloning the repo
We'll clone the RHVoice repository with recurse downloads of needed submodules placed in other repositories.

```
cd ~/tts
git clone --recurse https://github.com/RHVoice/RHVoice.git
```

### Building RHVoice
To compile everything, RHVoice uses scons, which we installed before. The scons tool has similar purpose that make, but is a few decades newer, and based on Python language.

```
cd RHVoice
scons dev=True
cd ..
```

We called the scons with `dev=True` to compile tools needed  for voice development.

### Audio dataset
To make results easier to compare, we'll use the English CMU SLT dataset, in originally published version, not the "demo" prepared by HTS team.

```
cd ~/tts
curl -O https://festvox.org/cmu_arctic/cmu_arctic/packed/cmu_us_slt_arctic-0.95-release.tar.bz2
tar -xvf cmu_us_slt_arctic-0.95-release.tar.bz2
```

Archive contains many files and folders, but for this tutorial goal, only interesting are audio and textual transcription:

- wav/: audio recordings in wav format. Each file contains short phrase.
- etc/arctic.data, etc/txt.done.data: transcript of recording as text, both files are identical.

After successful processing, we'd like to get the RHVoice of the same quality as SLT already present in the synthesizer.

## Processing
Having RHVoice and audio dataset, we're now ready to start creating the voice.

### Creating working directory
We'll now create a folder for our RHVoice related experiments. Let's call it rhwork.

```
cd ~/tts
mkdir rhwork
cd rhwork
```

### Initializing directory
To initialize the working directory, we'll call the voice-building-utils script from RHVoice repo.
Other RHVoice specific tasks are also programmed in this script.

```
../RHVoice/src/scripts/general/voice-building-utils  init
```

The data and scripts folders were created.

it's the basic structure of HTS-demo_CMU-ARCTIC-SLT, without speaker-related data.

Here we have also training.cfg file, used by the voice-building-utils, and scripts/convert-audio new script.

### Common bin directory
As we know from part 2, the next step would be to call the configure script, giving various paths as parameters.

in RHVoice this step is defined in the `configure` command of voice-building-utils.
This command expects the parameter `"bindir"` of training.cfg to contain path to common directory with binaries of hts23, HTS engine and SPTK which we have currently under separate folders.

This "bindir" is set as value of multiple parameters of configure script:

```
		for name in ["--with-sptk-search-path","--with-hts-search-path","--with-hts-engine-search-path"]:
			params[name]=self.settings["bindir"]
```

The same "bindir" is used in other steps of the script, so instead patching the voice-building-utils, we'll create the common bin directory as is expected by the tool.

To do it, we'll create a directory, and then copy as symbolic links needed files from separate folders.

```
cd ~/tts
mkdir bin
cd bin
cp --symbolic-link ../SPTK-3.11/build/bin/* ./
cp --symbolic-link ../hts_engine_api110/bin/* ./
cp --symbolic-link ../hts23/bin/* ./
cd ../rhwork
```

### Editing the training.cfg
The training.cfg is the main configuration file of voice building in RHVoice.

Initially, some parameters are set, but many of them requires setup (has a null value).

We'll return to setting some parameters in this file few times in further reading, but of course, instead of editing the file many times, it can be done in one step.

At the moment, we'll set the festdir, bindir and htk_bindir, hts22_bindir.

We can edit the file manually using nano, or automatically using the `jq` linux tool, used to query and modify files in JSON format.

Editing manually, make sure, that after pasting new key: value, you delete old key: null from the file.

```
jq --arg pwd "$(pwd)" --arg tts "$(echo ~)/tts" \
'.festdir=$tts+"/festival/"|
.bindir=$tts+"/bin"|
.htk_bindir=$tts+"/htk341/bin"|
.praat_path=$tts+"/praat"|
.f0_method="praat_ac|sptk_reaper"|
.hts22_bindir=$tts+"/hts22/bin"' \
training.cfg >training2.cfg &&
mv training2.cfg training.cfg
```

Note: if you're using praat installed as a system package, set the `praat_path` to simply praat command, replacing apropriate above line by:

```
.praat_path="praat"|
```

We're creating an updated training.cfg in training2.cfg file, and then replacing original by updated version.

### Prepare wav folder
Normally we'd create the wav folder, and copy all our audio files to it.
Having this folder ready, extracted from cmu_us_slt_arctic, we can simply symlink to it:

```
mkdir wav
cd wav
cp -s ../../cmu_us_slt_arctic/wav/* ./
cd ..
```

### Configure
This step is managed by voice-building-utils, which automatically sets needed parameters calling ./configure.
After calling it, the confirmation will be displayed, and if the given paths are correct, simple confirm by pressing "y" and Enter.

Before doing it, we must edit our training.cfg and set:

```
jq --arg pwd "$(pwd)" \
'.wavedir=$pwd+"/wav"|
.speaker="myvoice"|
.language="English"|
.gender="female"' \
training.cfg >training2.cfg &&
mv training2.cfg training.cfg
```

Now, we can safely run:

```
../RHVoice/src/scripts/general/voice-building-utils  configure
```

### Converting transcript to ssml
In RHVoice the transcript should be stored in ssml file.

Each single phrase of this file should be synchronized with ordered alphabetically audio files, so first phrase should transcribe wav/arctic_a0001.wav, and last one the file arctic_b0539.wav.

In cmu_us_slt_arctic/etc/txt.done.data we have each phrase in single line, formatted as follows:

```
( arctic_a0001 "Author of the danger trail, Philip Steels, etc." )
( arctic_a0002 "Not at this particular case, Tom, apologized Whittemore." )
...
( arctic_b0538 "At the best, they were necessary accessories." )
( arctic_b0539 "You were making them talk shop, Ruth charged him." )
```

We'd like to convert it into ssml format, as follows:

```
<speak xml:lang="en">
<s> Author of the danger trail, Philip Steels, etc. </s>
<s> Not at this particular case, Tom, apologized Whittemore. </s>
...
<s> At the best, they were necessary accessories. </s>
<s> You were making them talk shop, Ruth charged him. </s>
</speak>
```

The task is simple using any programming language, but even simpler from the command line using sed and regular expressions.

```
printf "<speak xml:lang=\"en\">\n" >prompts.ssml &&
sed -re 's/\([^"]*\"/<s> /g;s/\" \)/ <\/s>/g' \
<../cmu_us_slt_arctic/etc/txt.done.data \
>> prompts.ssml &&
printf "</speak>\n" >>prompts.ssml
```

We have now prompts.ssml in our current directory.

### Preparing test.ssml
One more thing is to manually prepare test.ssml file.
It will be used to generate labels/gen, which will not be synthesized, but for probably historical reasons, the file is required.

```
echo '<speak xml:lang="en">
<s> This is just a test. </s>
</speak>' >test.ssml
```

### Text and test in training.cfg
Now in training.cfg we must put paths to our prompts and test file:

```
jq --arg pwd "$(pwd)" \
'.text=$pwd+"/prompts.ssml"|
.test=$pwd+"/test.ssml"' \
training.cfg >training2.cfg &&
mv training2.cfg training.cfg
```

### Import recordings
Next step is to convert our wave files to raw format, used by HTS training process.
"myvoice" is the test name, in real scenario we would set an other.

Before calling the script, we should give the permissions to praat to operate in case it was downloaded as a binary, not installed as package, and if for some reason the execute attribute wasn't set after unpacking the binary.

```
cd ..
chmod +x praat
cd rhvork
```

Now we can call:

```
../RHVoice/src/scripts/general/voice-building-utils import-recordings
```

`data/wav` and `data/raw` directories were created, each containing all audio files named RHVoice_myvoice_ (0001 to 1132) (.raw or .wav).

### Guess f0 range
F0 parameter is the base frequency of speaker's voice.
It's changing in time due to intonation.

One of "features" step in HTS-demo was extraction of lf0 (which is derived from F0 itself).
To have success in this process, the possible range of F0 must be defined.

In HTS-demo, it was set in configure.ac file as a parameters which user can change, but having default values:

```
AC_ARG_VAR([LOWERF0],[lower limit for F0 extraction in Hz (default=110)])
AC_ARG_VAR([UPPERF0],[upper limit for F0 extraction in Hz (default=280)])
```

In the file `cmu_us_slt_arctic/f0range` we find values from 110 to 250 Hz.

Those values, as calculated by scientists, are probably correct for this dataset, but what about our own recordings?
We have no clue about minimum and maximum f0 of the voice. It's where the sptk_reaper tool is used.
We can go in the two possible directions:

a) editing the training.cfg manually and changing the lower and upper values as suggested values (these calculated by the scientists), and then skip guessing below or,
b) proceed to the guessing range

If we proceed to the option b), we do as follows:
If we use the option a), we can edit the ranges, and safely ignore the guessing step. 
Guessing is needed when we don't know the speakers f0. 

```
../RHVoice/src/scripts/general/voice-building-utils guess-f0-range
```

Summary of the process is:

```
Saved in training.cfg: 109 - 273 HZ.
```

### Extracting LF0
This step is one of steps replacing the original features target in data Makefile we discussed in HTS-demo in part 2.

```
../RHVoice/src/scripts/general/voice-building-utils extract-f0
```

#### Assertion error

This error appears, when we set non-combined method for extracting f0. That is not the case for our setup, so we don't need to worry about it.
After few hundrets of files, we get unexpected output:
```
Processing RHVoice_myvoice_0626
Residual symmetry: P:3322.265869  N:2191.555420  MEAN:0.140663
Inverting signal
Traceback (most recent call last):
  File "../RHVoice/src/scripts/general/voice-building-utils", line 1542, in <module>
    args.func(args)
  File "../RHVoice/src/scripts/general/voice-building-utils", line 750, in __call__
    assert(len(nzvalues)>0)
AssertionError
```

It seems, that only solution is to change a bit earlier calculated F0 range, so edit the train.cfg and round to nearest tenth:

```
jq '.lower_f0=110|
.upper_f0=280' \
training.cfg >training2.cfg &&
mv training2.cfg training.cfg
```

Then we'll repeat the last voice-building-utils step.

#### Two news: good and bad.
Good news is, that the F0 extraction process will continue from problematic file, not from beginning.
Bad news is, that assertion error persists.

Finally the process continues after setting:

```
jq '.lower_f0=100|
.upper_f0=280' \
training.cfg >training2.cfg &&
mv training2.cfg training.cfg
```

Process finishes without error, and we have data/lf0 folder created.

### Bap extraction
```
../RHVoice/src/scripts/general/voice-building-utils extract-bap
```

After processing, data/bap folder will be created.

### Rest of analysis
For completeness, we lack the `mgc` generation, which was a part of target features in data/Makefile of original HTS-demo.

Comparing original HTS-demo and RHVoice template, we can observe changes in data/Makefile.in:

- The features target in RHVoice has commented step of generation of lf0/basename.lf0, which is obvious as it's generated inside voice-building-utils.
- The mgc generation is performed in RHVoice version using scripts/convert-audio, not by x2x tool.

So, the mgc generation will be processed by make, without risk of overwriting anything done previously.

```
cd data
make analysis
cd ..
```

Analysis consist of features target (in our case mgc generation), and cmp target (combined training features in cmp folder).
This method is recommended for low voices and low quality audio.

### alternative mgc generation and analysis

Note that from now on, we can generate MGC without the analysis step, so that this step is more enhanced.
Note the following:
MGC generation is the pitch extraction step. It aims to analyse the proper intonation of the voice, thus enhancing voice quality. 
This step is recommended  if you have the high quality audio .

```
../RHVoice/src/scripts/general/voice-building-utils extract-mgc
```

After that, we are going to do the training data generation.

```
cd data
make cmp
cd ..
```

After the process finished, we went back to the parent directory.

Now, we are ready for the next step. 

### Resynthetizing
```
../RHVoice/src/scripts/general/voice-building-utils synth
```

Resynthesizes the audio phrases from .raw files processing it using .lf0 and .mgc files generated before.

Note: during this process, usually there will be many messages saying: x2x : warning: input data is over the range of type 'short'!
These warnings are not errors, and can be ignored.
 
Result is placed in data/synth/*.wav.

It sounds similar to the resulting voice synthesizer which will be created.

Some clicks and short beeps, are artifacts related to resynthesis, and will not be present in generated voice.

If the result is inacceptable, following steps must be repeated:

- Edit training.cfg and change F0 range.
- Remove data/lf0 folder, to force whole set recalculation.
- Running F0 extraction.
- Repeat resynthesize step and inspect the results.

So, after changing the F0 range in training.cfg, run following commands:

```
rm -r data/lf0
../RHVoice/src/scripts/general/voice-building-utils extract-f0
../RHVoice/src/scripts/general/voice-building-utils synth
```

### Segmenting
In this step, RHVoice tools convert our transcript to phonemes and creates the mono labels and the basic model structure.

Before we start this process, we can edit the training.cfg file and turn on the silence detection in order to detect the pauses properly.
To do that, we add the following parameter in the training.cfg:

```
jq '.seg_init_sil="true"' \
training.cfg >training2.cfg &&
mv training2.cfg training.cfg
```

We start this step by executing:

```
../RHVoice/src/scripts/general/voice-building-utils segment
```

The data/labels/mono folder with content was created.

Also the htk folder with many files was created in our rhwork working directory.

### Labelling
```
../RHVoice/src/scripts/general/voice-building-utils label
```

Uses `RHVoice/local/bin/RHVoice-make-hts-labels`.
Creates `data/labels/gen` from file in `test` key of training.cfg.
Creates `data/labels/full`  from file in `text` key of training.cfg. 

Also in data folder make was called with following targets:

- make mlf: Creates labels/mono.mlf and labels/full.mlf files.
- make list: Creates list of unique labels to lists/full.list and "list file which includes unseen models" to lists/full_all.list. Also monophone list file in lists/mono.list.
- make scp: Lists all cmp/basename.cmp to file train.scp. Lists all label/gen/basename.lab to file gen.scp.

So functionally this step replaces Makefile label target from data folder.
Because we finished previously the Makefile analysis step, we're done with Makefile data target at this point.

### Making questions
```
../RHVoice/src/scripts/general/voice-building-utils make-questions
```

Creates data/questions. These questions are derived from the language data, especially phonemes.xml.

###  Creating LPF
```
../RHVoice/src/scripts/general/voice-building-utils make-lpf
```

Creates files in `voices/qst001/ver1`:

- lpf.pdf contains values calculated from `sample_rate` key in training.cfg.
- tree-lpf.inf: contains values based on sibilants defined in language phoneset (phonemes.xml in RHVoice/data/languages/lang).
- lpf.win1: constant numerical values.

### Training
Tip: before running training, we can edit the Config.pm file in the scripts directory to use more processor cores to slightly improve training speed:
For example:

```
$NUMPROC = 4;
```

We run training process by executing:

```
make voice
```

After some time, possibly few hours, models, trees and other training-related folders will be created.

Look into the huge log file, to inspect are there some errors in the process.

One of typical could be information about too small count of observations, meaning, that our audio dataset not contains enough audio to build statistical model.

### Exporting voice

```
../RHVoice/src/scripts/general/voice-building-utils export-voice
```

Voice files are exported to path set as outdir in training.cfg, set up automatically as data/voices in `~/tts/RHVoice` folder.

### Testing the voice
To test the voice, we'll use RHVoice-test program, saving output in wav file:
```
echo "This is just a simple test of this speech synthesis." |
../RHVoice/local/bin/RHVoice-test -p Myvoice -o ./test.wav
```

## Realigning
This step is optional and may improve voice quality.

```
../RHVoice/src/scripts/general/voice-building-utils realign
```
`realigned/$ver` folder is created, data/labels/full.mlf and data/labels/mono.mlf are updated to point to realigned label files.

`$ver` in scripts/Config.pm is increased, so results of next training will be placed in 'voices/qst001/ver2` folder.

After realign, make lpf, training and voice exporting of new version must be repeated.

### 16 KHz version
The 16 KHz version of voice must be provided, and is used in minimal quality RHVoice synthesizer mode.

It can be generated by setting sample_rate to 16000 in training.cfg, cleaning working folder, and then repeating process starting from voice import step.

```
jq '.sample_rate=16000' \
training.cfg >training2.cfg &&
mv training2.cfg training.cfg
```

Cleaning working folder can be done by executing following commands:

```
make clean
rm -r htk data/raw data/wav 
```


Repeating voice building steps starting from audio import, we can skip the guessing F0 step, as it's already investigated and setup in training.cfg.
