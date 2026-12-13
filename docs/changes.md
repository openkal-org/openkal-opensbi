# openkal-opensbi: what each version changed

Newest first, as the README kept them before it was shortened; the README states the current release.

## What 0.11.0 changes (openkal 0.27)

openkal 0.27 converges the surface (its `docs/model.md` is the model, `docs/migration/0.27.md` the
names), and this implementation follows it: what it provided behaves as before under the new names, and what is
new is stated here. `src/general.cpp` holds the
general operations: `kal_close` and `kal_stream_of` dispatch on a handle's kind, `kal_props` on an
interface's position, to the unit that implements each. `openkal.fs` is not provided, so neither is a file with no name: the machine has no file system.

## What 0.10.1 corrects

The manifest states the interfaces this implementation provides,
`[kernel-abi] provides-interfaces`: `openkal.abort`, `openkal.env`,
`openkal.memory`, `openkal.stream` and `openkal.time`, which `kal_interfaces()`
answered already. A package that states no list is read as providing every
interface, so a C library above it (openkal-musl, which asks
`cfg(interface = ...)`) was built calling `openkal.fs`, `.process` and `.task`,
and the link failed on the names this implementation does not define.

A program's status leaves the machine. SBI's system reset carries a reason,
none or failure, and not a number, so a program that ended with 7 and one that
ended with 0 shut the machine down alike: measured under OpenSBI on QEMU's
`virt`, the emulator ended with 0 for a program that returned 7. The standalone
start reads the device tree the firmware hands over in `a1`; where it describes
a test finisher (a node compatible with `sifive,test1` or `sifive,test0`),
`kal_exit` writes the status to its register, `(status << 16) | 0x3333`, or
`0x5555` for zero, and the machine ends with that status; an abort writes 134.
Where the tree describes none, the reset's reason is what remains, and nothing
is written to a machine that has no such device.

## What 0.10 changes (openkal 0.26)

Nothing but the specification's version: the manifest declares `openkal =
"^0.26.0"`. openkal 0.26 requires two things of `openkal.process`, a start
bounded by the environment alone (clause 7.6) and a unit claimed only where a
reference can be made (clause 7.18). This implementation does not provide that
interface, and a program here receives no arguments and no variables, so there
is nothing of either clause to hold.

## What 0.9.1 corrects

The manifest declares `openkal = "^0.25.0"`. An implementation written against a
patch release of the specification conforms to every later patch of that minor
version (openkal clause 8); with an exact version, a consumer that names openkal
0.25.1 could not resolve with this implementation.

## What 0.9 adds (openkal 0.25)

The interfaces this implementation provides are those of openkal 0.25.
`kal_memory_info` (0.23) states the allocator's region and what of it is not yet
handed out; `kal_env_image`, `kal_env_loader` and `kal_env_system` (0.17) report
`kal_err_not_found`, since a program here is started from no named image, by no
loader and on firmware that names no system; `kal_env_resources` (0.23) is the
default preference.
