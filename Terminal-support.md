# Command-line interface support

Since Keka version 1.2.11 you can use Keka from the Terminal.

Just run the Keka binary with `-h` or `-help` for the most updated information.

### Usage:

```txt
Usage: Keka [options] --cli [binary] [binary specific options ...]

Run Keka as a command-line interface process.

You should run Keka with the --cli option followed by the binary to use.
Any other Keka option should go before the --cli argument.
Example: Keka --ignore-file-access --cli tar -cf file.tar folder

Options:
  -h, --help                     show this help message and exit
  --version                      show the Keka version
  -v, --verbose                  show verbose logging output
  --cli                          run Keka as a CLI process
  --ignore-file-access           ignore the File Access warning and try the operation anyway

To see each binary options just run --client [binary] --help.
Example: Keka --client 7z --help

Binaries:
  7z
  brotli
  lbzip2
  lrzip
  lzip
  pbzip2
  pigz
  plzip
  rar
  tar
  unace
  unar
  unrar
  xz
  zstd
```

# Optional execution parameters

Starting with Keka version 1.1.0, there're some commands that you can use while calling GUI Keka from the Terminal.

**Those are not used when running the client version.**

### Basic operations:
- `-a`: Automatic operation
- `-c`: Force compression
- `-x`: Force extraction


### More parameters:
- `-sft`: Skip open files timer ([#57](https://github.com/aonez/Keka/issues/57))

### Legacy

Versions from 1.2.11 to 1.2.16 should call `--client` instead of `--cli`