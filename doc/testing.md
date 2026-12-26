# Testing Strategy

Testing is split into two tiers based on what each tier validates and what it requires.

## Tier 1 — No hardware

Runs with `cargo test --locked`. No kernel module, no device node, no special
privileges. Runs in standard CI on any Linux host.

### `connector_ddc_adapter` (in `src/discovery.rs`)

Tested against a synthetic sysfs tree constructed in a `tempfile` temporary directory.
Each test creates the expected symlink structure under a configurable root and calls the
internal `connector_ddc_adapter_in` function with that root substituted for
`/sys/class/drm`.

**Covered:**
- Successful resolution of a valid connector with a realistic multi-component symlink target
- `ConnectorNotFound` when the connector directory is absent
- `ConnectorHasNoDdcAdapter` when the connector directory exists but has no `ddc` symlink
- `DdcAdapterIndexUnparseable` when the symlink target's final component does not start
  with `i2c-`
- `DdcAdapterIndexUnparseable` when the suffix after `i2c-` is not all digits
- `DdcAdapterIndexUnparseable` when the suffix is empty (`i2c-` with nothing after it)
- Multi-digit adapter indices

### `I2cErrorKind` errno mapping (in `src/error_tests.rs`)

Unit tests for the `map_errno` function, which maps raw errno integers to `I2cErrorKind`
variants following `Documentation/i2c/fault-codes.rst`, and for the `DdcErrorKind` each
error is.

**Covered:**
- `ENXIO` → `AddressNack`
- `EAGAIN` → `ArbitrationLost`
- `ETIMEDOUT` → `ClockStretchTimeout`
- `EBUSY` → `BusBusy`
- `EPROTO` → `BusProtocolError`
- `ESHUTDOWN` → `AdapterGone`
- `ENODEV` → `AdapterGone`
- `EOPNOTSUPP` → `Unsupported`
- `EIO` → `Unknown { errno: EIO }` (the only errno produced by `amdgpu`)
- Unrecognised errno → `Unknown { errno }`
- Zero errno → `Unknown { errno: 0 }` (an I/O error without an OS errno)
- Each class's `DdcErrorKind`, `NoDevice` as `NoAcknowledge(Address)`, a refusal as
  `Unsupported` and an incomplete transfer as `Other`

### `StubPhy` (in `src/phy_tests.rs`)

Unit tests for the PHY stub, which forwards every `FrlPhy` and `TmdsPhy` call to a
callback as a `PhyCall`.

**Covered:**
- Each `FrlPhy` method forwards the matching `PhyCall` variant with its arguments:
  `set_frl_rate`, `send_ltp`, `set_frl_output` (`GapOnly` and `Active`) and
  `adjust_equalization` (including per-lane TxFFE levels)
- Each `TmdsPhy` method does too: `stop_output`, `configure` (with its configuration),
  `set_scrambling` (on and off) and `start_output`, in the order called
- `capabilities` reports the defaults, or what `with_capabilities` set
- The callback runs once per call
- A stub with a no-op callback accepts calls
- Recorded calls compare as a whole sequence (`PhyCall` is `Copy` and `Eq`)

### `I2cDevBus` (in `src/bus_tests.rs`)

Unit tests for the `DdcBus` implementation, through the crate-private `I2cBus` seam: a mock
records each transfer's messages with their addresses, answers reads, and can fail with an
errno or execute fewer messages than sent.

**Covered:**
- Each operation is one transfer, with the addresses and lengths it should have
- `read_segmented` writes the segment pointer only past segment 0, and a split read is one
  transfer per piece at the right offsets
- Empty buffers make no transfer; a write of no bytes is refused
- Every capability limit (address, write, write-read and read lengths, E-DDC target and
  segment) and the contract's (segment past E-DDC's highest, a read past the segment, a
  message over 8192 bytes) is refused before any transfer, as `Unsupported`
- A failed transfer keeps the first message's address and the errno's class; a transfer the
  kernel cut short is an error
- A poisoned lock is recovered
- The real `LinuxI2CBus` path: opening a missing path fails; on a file that is no I²C
  device, the transfer reaches the ioctl and fails with `ENOTTY`
- `open` against a synthetic sysfs tree: a table adapter's capabilities and name, an
  adapter not in the table and a name that cannot be read (`SMBUS_LEVEL`), a path that is
  not `i2c-N`
- A table adapter's `EAGAIN` and `EINVAL` read as its driver means them; the caller's
  capabilities keep Linux's convention

### SMBus mode (in `src/smbus_tests.rs`)

Unit tests for `open_smbus`'s backend, through the crate-private `Smbus` seam: a mock
register file per address that records each call.

**Covered:**
- Each operation is its SMBus call, and an address is bound only when it changes
- An EDID block at segment 0 is four 32-byte block reads at the right offsets
- What SMBus cannot do is refused by the capabilities; a shape that reaches the backend
  anyway is `EOPNOTSUPP`
- `ENODEV` is `NoAcknowledge(Address)`, and a failed bind is retried on the next call
- A short block read is `EIO` and leaves the buffer
- Opening fails on a missing path and on a file that refuses `I2C_SLAVE`

`tests/smbus_bus.rs` runs the same calls against `i2c-stub` (tier 2, feature `integration`,
the same setup as `tests/scdc.rs`).

### The `adapters` table (in `src/adapters_tests.rs`)

**Covered:**
- The general adapters, by name and name prefix
- Each reshaping and limited adapter's characteristic limits
- Names not in the table (including near misses), and `SMBUS_LEVEL`'s values
- Which adapters' `EAGAIN` is a timeout

### `read_edid` (in `src/edid_tests.rs`)

Unit tests for the EDID read driver, against a double of a sink's EDID store reached only
through `read_segmented`, which refuses what its capabilities rule out, can fail from a
block on, and records each call.

**Covered:**
- Every block read across segments, at the segment and offset the plan names, one block per
  call, and the result parsed by `piaf::parse_edid`
- A bus that reads segment 0 only gets two blocks, and the plan reports the rest as not read
- The caller's buffer and `ReadOptions::capacity` bound the read too; an empty buffer is
  `NoRoom`
- A bus error names its block, with one attempt per block; a bus without segmented reads
  fails at the base block
- A bad base block is refused; a bad extension block is read and reported
- The errors print and chain; an unsized (`dyn`) bus works

### `read_edid` against a simulated sink (in `tests/edid.rs`)

The same driver against [maquette](https://docs.rs/maquette)'s simulated sink: its EDID
store behind the E-DDC segment pointer, reached over the bench's DDC bus, with the bus's
capabilities and faults set per test.

**Covered:**
- A one-block EDID read whole; blocks past segment 0 read through the segment pointer
- A bus that splits reads still reads every block
- A bus that reaches segment 0 only reads two blocks and says so; a sink without a segment
  pointer serves segment 0 only
- A failed block read names the block
- A bad base block is refused; a bad extension block is read and reported
- A sink without an EDID does not answer

## Tier 2 — `i2c-stub` integration tests

Gated behind `--features integration`. Requires the `i2c-stub` kernel module and a
device node with appropriate permissions. See [`doc/setup.md`](setup.md) for setup
instructions. **Not run in standard CI.** Must be run before any release.

These tests exercise SCDC as the stack does it, `hdmi-hal`'s `ScdcOverDdc` over an
`I2cDevBus` opened with `open_smbus` (`tests/scdc.rs`), and that bus's own operations
(`tests/smbus_bus.rs`), through the SMBus ioctls (`I2C_SMBUS`), and validate things that the
Tier 1 tests cannot: that the calls are made correctly, that the address is bound, and that
the round trip through the kernel produces correct results.

**Covered:**
- An unwritten register reads back as `0x00` (stub initialises all registers to zero)
- A write operation returns `Ok(())`
- A value written to a register can be read back (round-trip correctness)
- Multiple registers are independent
- A block read returns consecutive registers: 9 bytes (0x50–0x58, the CED block), 2 bytes,
  and the 32-byte maximum, each written first; `i2c-stub` supports the SMBus I2C block read
  by default (`I2C_FUNC_SMBUS_I2C_BLOCK`)
- A 33-byte block read is refused by the bus's capabilities (`Refused` with `TooLong`)
- A 32-byte block read from 0xF0 is a `Transfer` error with `Unknown { errno: EIO }` and the
  buffer left as it was: `i2c-stub` returns at most `256 - command` bytes
- A transport made with `ScdcOverDdc::bytewise` reads a block a register at a time
- The bus's byte, byte-data and block writes and reads, binding another address and back,
  and the adapter's name read from sysfs
- An address with no chip is `NoAcknowledge(Address)`: `i2c-stub` returns `ENODEV` for it,
  which a bus opened for SMBus takes as `NoDevice`. The tests at 0x54, a register read and a
  block read over SCDC and a byte-data read on the bus, need the stub without a chip there,
  so they run in a second pass ([`setup.md`](setup.md), "NACK tests")

A test whose adapter variable is unset is skipped and prints `skipped: <variable> not set`;
run with `--nocapture` to see skips, as a skipped test still reports `ok`. With
`I2C_STUB_REQUIRED=1`, as in CI and for a release, an unset variable fails the test
instead ([`setup.md`](setup.md), "Step 3").

The block-read tests each use registers no other test writes (0x50–0x58, 0x60–0x61,
0xA0–0xBF, 0xD0–0xD3, 0xF0–0xFF), as all tests share one stub.

**Intentionally not covered:**
- Bus errors, clock stretch timeouts, and arbitration loss — `i2c-stub` always ACKs
  registered addresses; these conditions require misbehaving real hardware. Their
  errno→`I2cErrorKind` mapping is validated by the Tier 1 unit tests.
- `connector_ddc_adapter` end-to-end against a real sysfs tree — the Tier 1 synthetic
  tests are sufficient; the sysfs parsing logic has no dependency on a live system.

## Mutation testing

Coverage shows which lines the tests run; mutation testing shows whether they would notice
those lines being wrong. [`cargo-mutants`](https://mutants.rs) makes one small change at a
time and runs the tests again: a change no test fails on is a missed mutant.

On a pull request CI tests the mutants in the changed lines and fails on a miss. Weekly, and
by hand, it tests all of them and keeps the misses in one issue labelled `mutants`. A mutant
that no test can catch is excluded in `.cargo/mutants.toml`, with the reason, and listed in
`.cargo/mutants-excluded.txt`.
