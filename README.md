# openkal-opensbi

An implementation of [openkal](https://github.com/openkal-org/openkal) on the RISC-V Supervisor
Binary Interface: a program the firmware starts, with a serial console and no storage, network or
scheduler.

```toml
[dependencies]
openkal         = "^0.27.0"
openkal-opensbi = "^0.11.0"
```

| | |
|---|---|
| Release | 0.11.0, for openkal 0.27 |
| Interfaces | openkal's core set (`abort`, `stream`, `memory`) with `time` (the `time` CSR) and `env` |
| Absent | `fs`, `process`, `task`, `net`, `datagram`, `space`, `timeout`, `terminal`: absent at the link (clause 6.1), so a program requiring one is refused when it is built |
| Machine | one image for OpenSBI on QEMU's `virt` and on real boards: the portable RISC-V backend knows no board; the memory map is this package's |

The heap is a bump allocator over a static region (64 KiB, `OPENKAL_OPENSBI_HEAP_BYTES`): it bounds
what is available, and exhaustion is `kal_alloc` returning null. A program that needs reuse places
a real allocator above it.

## Documentation

- [Design notes](docs/design.md): the portable backend and a board's own, what is implemented and
  why the rest is absent, the heap, the memory map, two details measured rather than assumed, and
  how it is verified.
- [Changes](docs/changes.md): what each release added or changed.

## License

Apache-2.0.
