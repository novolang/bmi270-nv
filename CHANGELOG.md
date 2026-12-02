# Changelog

## 0.3.0 — 2026-12-02

The register reads and writes are devices-nv's `RegPort`, and `BmiLink` is smaller by the two methods that carried them.  The release depends on devices-nv 0.4.1, as 0.2.1 does.

### Breaking

- **`BmiLink` has the supertrait `RegPort` and no longer declares `link_read` and `link_write`.**  A type that implements `BmiLink` for a bus of its own moves them into an `impl RegPort`: `link_read` is `read_regs`, `link_write` is `write_regs`, and `write_reg`, which writes one register, is new.  *Migration:* with `use dev_bus.{ RegPort }`,

  ```novo
  impl RegPort for MyLink
      fn read_regs(self, reg: Int, n: Int, var dst: DevBytes) -> Bool [hw]
          ...
      fn write_reg(self, reg: Int, v: Int) -> Bool [hw]
          ...
      fn write_regs(self, reg: Int, src: DevBytes) -> Bool [hw]
          ...

  impl BmiLink for MyLink
      ...                      // link_wait, link_wake and link_chunk stay where they are
  ```

  `write_reg` builds a one-byte `DevBytes` and calls `write_regs`.  The package's own `Bmi270Link` is migrated.  A caller that holds one is unaffected.

### Deprecated

- `reg_get` is a one-line function over `RegPort.read_reg`.  It warns W1001 at a call with the replacement named, and is removed in the next release.  `BmiLink` itself is the driver's trait and stays.

### Changed

- The driver reads registers with `RegPort`'s `read_reg` and `read_regs`, and writes them with `write_regs`.  `reg_set` and `reg_modify` stay: `reg_set` waits the 450 us the part needs between writes, and `reg_modify` answers the byte it wrote, which `RegPort.update_reg` does not.
- The 16-bit words of the sample, temperature and FIFO reads are `bytes.read_u16_le`, in place of the private `word_le`, 3 lines.  No signature and no answer changed.
- Image size of `examples/imu_reader.nv`, flash total, before and after: 25,908 and 25,900 bytes on nrf52840-dk, 27,300 on nrf54lm20-dk and 21,732 on nrf52-qemu, equal on the last two.
- The suite gains a test of the deprecated function, and the two link doubles implement `RegPort`.

## 0.2.1 — 2026-11-29

The package asks for devices-nv ^0.4.1, which holds the interrupt-level read that the package wrote for itself.

### Changed

- `irq_level_of` reads the line with `dev_bus.wiring_irq_level`.  No signature and no answer changed.
- The package keeps `BmiLink` and its own `reg_get`, `reg_set` and `reg_modify`: the link writes a run of bytes with `link_write`, and `reg_set` waits 450 microseconds after each write, which devices-nv's `RegPort.write_reg` does not, so `RegPort` does not apply.
- Image size of `examples/imu_reader.nv`, flash total, before and after: 26,228 bytes on nrf52840-dk, 27,692 on nrf54lm20-dk and 22,052 on nrf52-qemu, equal in each.

## 0.2.0 — 2026-11-23

The package asks for embedded-hal-nv ^0.4.0 (was ^0.3.2) and devices-nv ^0.4.0 (was ^0.3.2), the minor of both trait packages that the other drivers and the board packages ask for, so one version of each serves a program that takes this package beside any of them.  Under the older ranges, a program that named this package and a driver on 0.4 stopped with "no version of 'embedded-hal-nv' satisfies every requirement".

The minor moves because devices-nv 0.4.0's `GyroRange` has a value for the part's +-125 dps range, and the driver answers for it.

- `gyr_range_of(4)` answers `GyroRange125dps`, as do the reserved codes 5 to 7; it answered `GyroRange250dps`.  `gyro_range` follows.
- `gyr_range_code` answers 4 for `GyroRange125dps` and -1 for the four ranges the part does not have, `GyroRange15dps`, `GyroRange31dps`, `GyroRange62dps` and `GyroRange4000dps`.  `gyr_range_write` and the trait's `gyro_set_range` refuse those four without a bus access.
- `gyr_range_write_125` is `gyr_range_write` with `GyroRange125dps`.

The device program builds for the boards its README names, flash nrf52840-dk 26,968 B before and 26,892 B after; nrf54lm20-dk 28,448 B before and 28,372 B after; nrf52-qemu 22,800 B before and 22,724 B after.

## 0.1.0

The first release: a driver for Bosch Sensortec's BMI270 six-axis IMU on an
I2C or an SPI bus.

- `Bmi270` (I2C) and `Bmi270Spi` (SPI), the types a board's device table
  builds from the part's wiring, implementing devices-nv's `Accelerometer`,
  `Gyroscope`, `Imu`, `Thermometer` and `Identifiable`.
- The start-up of data sheet section 4.4: the SPI wake-up read, the soft
  reset, advanced power save off, the 8192-byte configuration file in
  bursts of 32 bytes on I2C and 30 on SPI with the base address set before
  each, and the poll of INTERNAL_STATUS. The file is in the module
  `bmi270_config`, unchanged from Bosch Sensortec's BMI270 Sensor API
  v2.86.1 (BSD 3-Clause; the notice is in the module and in `LICENSE`), as
  a read-only table.
- The power modes of Table 6, with a 450 µs wait after every register
  write, which advanced power save needs.
- The accelerometer in milli-g and the gyroscope in milli-degrees per
  second at the sensitivities of Tables 2 and 3, the ranges (the gyroscope
  also at 125 dps) and the rates by filter mode, the data-ready flags, the
  interrupt pin set-up and the data-ready map, and the temperature.
- The headerless FIFO, the accelerometer's and the gyroscope's
  self-tests, and the readback of the configuration file.
- The device program `examples/imu_reader.nv`, a reading loop. Built for the
  nRF52840-DK it is 31,816 B of flash and for the nRF54LM20-DK 33,440 B.
  When the package was written the two Nordic boards answered for I2C as
  absent hardware and the images were 27,560 B and 29,200 B, without the
  reading path; the TWIM drivers landed on 2026-11-10.
- Not verified on hardware: no board on the bench carries the chip. A reply
  from a BMI270 over the Nordic boards' TWIM buses is NOT VERIFIED until
  the driver rig.
- Not implemented: the auxiliary and OIS interfaces, the built-in motion
  features, the gyroscope's CRT and the offset compensation, the FIFO in
  header mode, three-wire SPI, and the async form of the traits.
- `novo pkg build --bin <name> --target=<board>` hands the board's slug to
  clang as a target triple (`bugs/pkg/build-bin-board-target.md` in the
  novo-lang repository), and a `[[bin]]` entry makes the registry list a
  library as a program. The device program is therefore built by
  `tests/device_build.sh`, as the main of a scratch package, and the
  manifest has no `[[bin]]` entry.
