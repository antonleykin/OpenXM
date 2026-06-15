# Building OpenXM / Risa\_Asir on macOS (Apple Silicon)

Build instructions for Apple Silicon macOS (arm64) using
[Homebrew](https://brew.sh).  These supplement the Debian instructions in
[README.md](README.md).

## 1. Prerequisites

```sh
xcode-select --install   # if not already installed

# Build tools and the X11 stack (Xaw/Xt pull in the rest)
brew install autoconf automake libtool bison wget nkf
brew install libx11 xorgproto libxt libxaw libxmu libxext libice libsm
```

OpenXM builds its own GMP, MPFR, MPC, MPFI, libedit and Boehm GC under
`OpenXM/src`; you do not need Homebrew versions of those.

## 2. Clone the sources

```sh
mkdir -p ~/T && cd ~/T
git clone https://github.com/openxm-org/OpenXM
git clone https://github.com/openxm-org/OpenXM_contrib2
```

`OpenXM` and `OpenXM_contrib2` must sit side by side in the same parent
directory (here `~/T`).

## 3. Build

```sh
cd ~/T/OpenXM/src

export CPPFLAGS="-I/opt/homebrew/include -I/opt/homebrew/opt/libx11/include"
export CFLAGS="-I/opt/homebrew/include -I/opt/homebrew/opt/libx11/include"
export LDFLAGS="-L/opt/homebrew/lib -L/opt/homebrew/opt/libx11/lib"
export ac_cv_have_x="have_x=yes ac_x_includes=/opt/homebrew/include ac_x_libraries=/opt/homebrew/lib"

make configure
make install
```

Binaries are installed under `OpenXM/bin` (you do not need to be root).

Then generate the `openxm` driver script:

```sh
cd ~/T/OpenXM/rc
make
mkdir -p ~/bin && cp openxm ~/bin

# Test
openxm asir
```

## 4. Minor updates

For minor updates of Risa/Asir a full rebuild is not necessary:

```sh
cd ~/T/OpenXM_contrib2 && git pull
cd ~/T/OpenXM && git pull
cd src/asir2018
rm .*done
make
cd ..
make install
```

## Versions known to work

Verified with the following Homebrew package versions on arm64 macOS:

| Package    | Version  |
|------------|----------|
| libx11     | 1.8.13   |
| xorgproto  | 2025.1   |
| libxt      | 1.3.1    |
| libxaw     | 1.0.16   |
| libxmu     | 1.3.1    |
| libxext    | 1.3.7    |
| libice     | 1.1.2    |
| libsm      | 1.2.6    |
