# STM32N6 QEMU co-simulation — workspace setup

Umbrella guide for the five-repo setup that runs an STM32N6 (Cortex-M55)
QEMU machine with virtual mechanisms (sheet transport, PWM motor) that
guest firmware controls, a browser co-sim panel, and FreeRTOS + Zephyr
guests. Clone this repo next to the others; it changes nothing — it
explains where everything goes and how to rebuild it on a fresh host.

## Repos

| Repo | Content |
|---|---|
| `qemu` (fork) | QEMU fork with the `stm32n6570-dk` machine and device models (`hw/arm/stm32n6.c`, `hw/misc/sheet_transport.c`, `hw/misc/pwm_motor.c`, `hw/timer/stm32n6_tim.c`, `hw/gpio/stm32n6_gpio.c`, ...), our commits on `master` over an upstream tag |
| `stm32n6-cosim` | scenario launchers, browser GUI + websocket protocol (`printer-transport/`), end-to-end test battery (`tests/`), bundle maker |
| `freertos-m55` | FreeRTOS guest firmware: `transport/` sheet controller + `demo/` motor demo (lives at `~/qemu/freertos-m55`, Makefiles use `../` paths) |
| `zephyr-n6-guests` | Zephyr RTOS apps: `transport/` (sheet controller) and `motor/` (motor co-sim demo) |
| this repo | the glue documentation + bootstrap script |

## Suggested workspace layout (paths matter to the launchers)

```
~/qemu/                       <- stm32n6-cosim checkout
├── qemu/                     <- qemu fork checkout (nested, its own repo)
│   └── build/                <- meson build dir (qemu-system-arm)
├── freertos-m55/             <- FreeRTOS guests (Makefiles use ../ paths)
├── printer-transport/        <- GUI + PROTOCOL.md
├── tests/                    <- st_*.py websocket battery
└── run-n6-*.sh               <- one launcher per scenario
~/zephyr/                     <- upstream zephyr @ v4.3.0 (west manifest project)
~/modules/                    <- west modules (only hal/* needed, see below)
~/zephyr-n6-guests/           <- this project's zephyr apps
~/build/zephyr-{transport,motor}   <- west build trees
```

## Bootstrap

```bash
# 1. QEMU fork + cosim suite
git clone https://github.com/alexian79/qemu ~/qemu/qemu
git clone https://github.com/alexian79/stm32n6-cosim ~/qemu   # do this first or move files
git clone https://github.com/alexian79/freertos-m55 ~/qemu/freertos-m55
git -C ~/qemu/freertos-m55 submodule update --init   # FreeRTOS-Kernel

# 2. build the machine
cd ~/qemu/qemu && mkdir -p build && cd build
../configure --target-list=arm-softmmu --disable-docs --disable-gtk \
  --disable-sdl --disable-vnc --disable-curses --disable-opengl \
  --disable-spice --disable-slirp --disable-virtfs --disable-attr \
  --disable-linux-io-uring
ninja -j$(nproc) qemu-system-arm

# 3. Zephyr workspace (west topdir = $HOME so the launchers' paths hold)
python3 -m venv ~/zenv && ~/zenv/bin/pip install west
git clone --branch v4.3.0 https://github.com/zephyrproject-rtos/zephyr ~/zephyr
cd ~ && ~/zenv/bin/west init -l zephyr
# minimal module set for the stm32n6570_dk board build:
~/zenv/bin/west update hal_stm32 cmsis cmsis_6

# 4. Zephyr apps
git clone https://github.com/alexian79/zephyr-n6-guests ~/zephyr-n6-guests
```

Toolchain: `arm-none-eabi-gcc` on PATH (this box uses the
distro-packaged one at `/usr` via `ZEPHYR_TOOLCHAIN_VARIANT=gnuarmemb`), `cmake` ≥
3.20, `ninja`, `meson`, `dtc`, python3 ≥ 3.10. QEMU build deps per its
own docs.

## Build & run matrix

| What | Build | Run |
|---|---|---|
| transport FW (FreeRTOS) | `cd ~/qemu/freertos-m55/transport && make N6=1` | `~/qemu/run-n6-transport.sh` |
| motor demo (FreeRTOS) | `cd ~/qemu/freertos-m55/demo && make` (motor flavor) | `~/qemu/run-n6-motor.sh` |
| Zephyr transport | `cd ~ && PATH=$HOME/bin:$PATH ZEPHYR_TOOLCHAIN_VARIANT=gnuarmemb GNUARMEMB_TOOLCHAIN_PATH=/usr ZEPHYR_BASE=$HOME/zephyr ~/zenv/bin/west build -b stm32n6570_dk -d ~/build/zephyr-transport ~/zephyr-n6-guests/transport` | `~/qemu/run-n6-zephyr-transport.sh` |
| Zephyr motor | same, app `.../motor`, `-d ~/build/zephyr-motor` | `~/qemu/run-n6-zephyr-motor.sh` |
| GUI panel | none (single-file web app) | `python3 -m http.server 8098` in `printer-transport/gui` (or the bundled `serve.py` with no-store headers), open `http://127.0.0.1:8098/?radio=qemu` |

After cloning `zephyr-n6-guests`, symlink the app dirs where the
launchers' comments reference them (optional, cosmetic):

```bash
ln -s ~/zephyr-n6-guests/transport ~/zephyr-transport
ln -s ~/zephyr-n6-guests/motor    ~/zephyr-motor
```

## Verify (end-to-end acceptance battery)

```bash
cd ~/qemu && ./run-n6-transport.sh &            # or the zephyr variant
uv run --with websockets python tests/st_multi2.py   # gate, overlap, freeze, HOLD, resume
```

Expected on the FW console: `IN blk → M1 drive → S1 blk → M2 drive →
S2 blk → M1 off → EXIT blk → EXIT clr → COMPLETE` per note.

## Known traps (read before debugging)

- Zephyr `GPIO_IN` does not exist (use `GPIO_INPUT`); `GPIO_DISCONNECTED`
  programs MODER=analog and the QEMU GPIO model only feeds IDR from pads
  in input/AF mode — inputs configured DISCONNECTED read dead zero.
- Zephyr `pwm_stm32` channels are 1-based (CH1 → 1).
- `CONFIG_LOG=y` or `LOG_INF` silently vanishes.
- Enabling a `st,stm32-timers` node in an overlay requires the
  binding-required `st,prescaler` property.
- The panel websocket is single-client: close the GUI tab before running
  the python tests.
- `freertos-m55` objects are shared between `N6=1` and default builds —
  `make clean` when toggling.

See `~/qemu/README.md` (cosim repo) for the per-scenario details and
`printer-transport/PROTOCOL.md` for the device↔GUI contract.
