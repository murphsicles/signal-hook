# @sys/signal-hook

**Unix signal handling for Zeta**

Register handlers for SIGINT, SIGTERM, SIGHUP and more. Maps to the Zeta
runtime's signal handler registration infrastructure.

## Usage

```zeta
const signal_hook = @import("@sys/signal-hook");

// Flag-based (polling)
const sigint = try signal_hook.flag.register(.sigint);
defer sigint.unregister();

while (!sigint.isSet()) {
    // do work
}
std.log.info("SIGINT received, shutting down", .{});

// Iterator-based (streaming)
const recv = try signal_hook.iterator.register(.sigterm);
const sig = recv.next(); // blocks until signal arrives
std.log.info("got signal {s}", .{@tagName(sig)});
```

## API

| Module | Type | Description |
|--------|------|-------------|
| `flag` | `SignalFlag` | Pollable boolean flag, set atomically on signal |
| `iterator` | `SignalReceiver` | Channel-based signal stream |
| — | `SignalHandlerId` | Opaque handle for unregistration |
| `registerFlag()` | — | Convenience one-shot registration |

## Supported Signals

SIGHUP, SIGINT, SIGQUIT, SIGILL, SIGTRAP, SIGABRT, SIGBUS, SIGFPE, SIGKILL,
SIGUSR1, SIGSEGV, SIGUSR2, SIGPIPE, SIGALRM, SIGTERM, SIGCHLD, SIGCONT,
SIGSTOP, SIGTSTP

## License

MIT — see LICENSE
