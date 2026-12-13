# pc1-controllers

The PC1 input broker: it exclusively grabs physical gamepads on Linux and hands
games a gated virtual controller, so the console shell always keeps Home and Share.

## What it is

PC1 is a controller-only console OS (see
[MarwanOS](https://github.com/MarwanSummakieh/MarwanOS)). Games must not see
controller input while the player is in the shell's menus, and the shell must
always be able to take the pad back. `router.py` sits between the hardware and
everything else to enforce that.

MarwanOS carries a pinned copy of these files at the same paths, recorded in its
`pc1-components.json`. That is why the source lives under `os/files/...`.

## How it works

- Grabs standard Linux evdev gamepads exclusively and creates a virtual
  `PC1 application controller` through uinput.
- The shell receives full controller state over authenticated loopback UDP; the
  token lives in the player's private runtime directory and sequence numbers
  reject stale packets.
- Applications get input only while a game is in the foreground. Opening the
  overlay or keyboard, minimizing, closing, or losing the one-second shell lease
  neutralizes the virtual pad. Guide and Share never reach applications.
- Controls held when focus changes are suppressed until released.
- The first connected pad drives PC1; disconnect releases every control and another
  pad can take over. `SYN_DROPPED` is recovered without dropping the grab.

Rumble and multiplayer routing are not implemented. Details:
[docs/controller-routing.md](docs/controller-routing.md).

## Tech stack

Python 3 standard library only (evdev and uinput through `ioctl`), Linux.

## Project layout

| Path | Purpose |
|---|---|
| `os/files/usr/lib/marwanos/controller/router.py` | The input broker |
| `tests/test_controller_router.py` | Unit tests for routing policy and read recovery |
| `tests/controller_kernel.py` | Real evdev/uinput acceptance; run as root in a Linux test VM |
| `tests/vm_controller.py`, `tests/installer_controller_*.py` | Gamepad fixtures for VM and installer testing |

## Running the tests

```bash
python3 -m unittest discover -s tests -v
```

This runs the unit tests only. The kernel and VM fixtures need uinput access and are
run by hand; see the docstrings at the top of each file.

## Status

Part of the [PC1 project](https://github.com/users/MarwanSummakieh/projects/3).
Split out of MarwanOS on 2026-10-06; the exported implementation includes the
2026-10-05 work from MarwanOS commit `a634e6ce3001f197524daa8cf357b160383890db`.
Verified in VMs; physical controller acceptance is still pending.

## License

MIT. See [LICENSE](LICENSE).
