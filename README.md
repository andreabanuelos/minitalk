# minitalk

![42](https://img.shields.io/badge/42-Urduliz-000000)
![C](https://img.shields.io/badge/C-99-A8B9CC)

A small **client–server** program that sends text from one process to another
using only two UNIX signals: `SIGUSR1` and `SIGUSR2`.

## How it works

- The **server** starts, prints its PID and waits for signals.
- The **client** takes the server's PID and a message. It sends each character
  **bit by bit**, from the most significant bit: `SIGUSR1` for a `1`, `SIGUSR2` for a `0`,
  with a short pause between signals.
- The server's signal handler collects 8 bits, rebuilds the byte and prints it.
  At the end of the message the client sends a newline.

```
client: 'K' = 01001011  ──►  SIGUSR2 SIGUSR1 SIGUSR2 SIGUSR2 SIGUSR1 SIGUSR2 SIGUSR1 SIGUSR1  ──►  server prints 'K'
```

## Usage

```bash
make
./server
# Server PID: 12345

./client 12345 "Kaixo from 42 Urduliz!"
```

Compiled with `-Wall -Wextra -Werror` and written following the 42 Norm.
