# Terminal client support

Since Keka version 1.2.11 you can use Keka from the Terminal.

Just run the Keka binary with `-h` or `-help` for the most updated information.

### Usage:

```txt
Usage: Keka [options] --client [binary] [binary specific options ...]

Run Keka as a Terminal client.

You should run Keka with the --client option followed by the binary to use.
Any other Keka option should go before the --client argument.
Example: Keka --ignore-file-access --client tar -cf file.tar folder

Options:
  -h, --help                     show this help message and exit
  --version                      show the Keka version
  -v, --verbose                  show verbose logging output
  --client                       run Keka as a Terminal client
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
- `-a`: Automatic operation.
- `-c`: Force compression.
- `-x`: Force extraction.


### More parameters:
- `-sft`: Skip open files timer ([#57](https://github.com/aonez/Keka/issues/57)).