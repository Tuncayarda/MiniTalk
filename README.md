# MiniTalk

A client and a server that exchange text using nothing but two UNIX signals: every character travels as eight `SIGUSR1`/`SIGUSR2` signals.

![Server printing a message while the client receives one acknowledgement per bit](docs/images/minitalk-demo.gif)

## About

MiniTalk is a 42 school project about inter-process communication. A signal carries no payload, so the only information the client can send is *which* of two signals arrived. The client encodes each character as eight of them, and the server rebuilds the byte and prints it. To keep signals from being lost, the server confirms every bit and the client waits for that confirmation before sending the next one.

## How it works

`SIGUSR1` means bit 1, `SIGUSR2` means bit 0. Bits are sent most significant first. Sending `H` (`0x48`, `01001000`) looks like this:

```mermaid
sequenceDiagram
    participant C as client
    participant S as server
    Note over C: 'H' = 0 1 0 0 1 0 0 0
    C->>S: SIGUSR2 (bit 0)
    S-->>C: SIGUSR1 (ack)
    C->>S: SIGUSR1 (bit 1)
    S-->>C: SIGUSR1 (ack)
    C->>S: SIGUSR2 (bit 0)
    S-->>C: SIGUSR1 (ack)
    Note over C,S: ... five more bits ...
    Note over S: 8 bits received, print 'H'
```

- **Client** (`srcs/client.c`). For each character it loops from bit 7 down to bit 0, calls `kill(pid, SIGUSR1)` or `kill(pid, SIGUSR2)`, then blocks in `pause()` until the acknowledgement handler has run. Each acknowledgement prints `acknowledge`, so a message of *n* characters prints 8 × *n* lines.
- **Server** (`srcs/server.c`). It installs one handler for both signals with `sigaction` and `SA_SIGINFO`, which gives it the sender's PID. The handler shifts the incoming bit into a `static char`; after eight bits it prints the character and resets. It then answers the sender with `SIGUSR1`.

Because the server learns the sender's PID from each signal, it needs no setup step and can serve one client after another without restarting.

## Build and run

Works on Linux and macOS. Requires `cc` and `make`. Libft and ft_printf are submodules.

```bash
git clone --recurse-submodules https://github.com/Tuncayarda/MiniTalk.git
cd MiniTalk
make
```

This builds two programs, `server` and `client`. Start the server first; it prints its PID:

```
$ ./server
PID:77096
```

In a second terminal, pass that PID and the message to the client:

```
$ ./client 77096 "Hi"
acknowledge
acknowledge
...
```

The server terminal now shows `Hi`.

Other targets: `make clean`, `make fclean`, `make re`.

## Known limitations

- The server prints characters as they arrive and never prints a newline, and there is no end-of-message marker.
- The client does not validate the PID. A PID that does not exist ends with `Sending signal failure!!!`.
- The client checks its "acknowledged" flag and then calls `pause()`. If the acknowledgement arrives between those two steps the client can wait forever. This did not happen in testing, but the window exists.
- One client at a time: two clients sending simultaneously would mix their bits in the server's single buffer.
