The program understands the usual (Linux) options: --help and --version
./tachyonForth-IDE -h

Usage: ./tachyonForth-IDE [options] filename

Tachyon-4th-IDE

Options:

  -h, --help             Displays this help.

  -v, --version          Displays version information.

  -d, --device <port>    Serial device.

  -b, --baudrate <baud>  Serial baudrate.

Arguments:

  filename               initial file to load

<port> can be any serial port like **ttyUSB0**, /dev/ may be omitted 
<baudrate> can be anything your port supports.
These settings are stored in **Tachyon-4th-IDE.rc** and used the next time when no options are given.

