# MCC Melody Peripheral Configuration

All peripherals are configured using **MPLAB Code Configurator (MCC) Melody**. The MCC project file is located at `dsPIC33AK512MC510_MCLV48V300W_T1S/mcc/dspic33ak512_t1s.mc3`. Generated driver source files are in `dsPIC33AK512MC510_MCLV48V300W_T1S/mcc_generated_files/` and should never be edited manually — regenerate from MCC instead.

<img src="assets/MCC/mcc_resources.png" alt="MCC Project Resources" title="All resources included in the MCC project" width="30%">

## Motor Control Peripherals

### Pin Manager

Pin assignments for motor control signals, Hall sensor inputs (RD4/RD5/RD6 — configured but not used by the sensorless FOC), user buttons (RA12/RB6), LEDs, and communication interfaces (SPI1, I2C1, UART1). The T1S Click signals (`XPRO1_*`, I2C1) are routed to the XPRO1 header. See [T1S Click on XPRO1: Pin Assignment in MCC Melody](#t1s-click-on-xpro1-pin-assignment-in-mcc-melody).

<img src="assets/MCC/pin_manager.png" alt="Pin Manager" title="MCC Pin Manager configuration" width="40%">

> **Note:** This screenshot predates the XPRO1 rerouting. It still shows I2C3 and `XPRO1_INT` on RB3 / `XPRO1_RST` on RG0. The table in the XPRO1 section below is authoritative.

### PWM (PG1 / PG2 / PG3)

Three PWM generators in center-aligned complementary mode at 20 kHz (400 MHz PWM clock). Dead time: 0.75 µs. Master period set by PG1. All generators use independent duty cycle registers (PG1DC, PG2DC, PG3DC). Generator 1 additionally generates trigger signals to the ADCs. Generators 2 and 3 are configured identically to Generator 1 (parts 1 and 2) without the ADC trigger output.

<img src="assets/MCC/pwm_master.png" alt="PWM Master" title="MCC PWM Master settings" width="50%">

<img src="assets/MCC/pwm_gen1_1.png" alt="PWM Generator 1 — Part 1" title="MCC PWM Generator 1 settings — general" width="50%">

<img src="assets/MCC/pwm_gen1_2.png" alt="PWM Generator 1 — Part 2" title="MCC PWM Generator 1 settings — duty/dead-time" width="50%">

<img src="assets/MCC/pwm_gen1_3.png" alt="PWM Generator 1 — Trigger" title="MCC PWM Generator 1 settings — ADC trigger" width="50%">

### ADC1 / ADC2 / ADC3

All ADC modules use **Clock Generator 6** as their clock source.

- **ADC1** — Phase A current (Ia) via OPA1 output
- **ADC2** — Phase B current (Ib) via OPA2 output, potentiometer (speed reference). PWM trigger drives 20 kHz sampling
- **ADC3** — DC bus current (Ibus) via OPA3 output, DC bus voltage (Vbus)

<img src="assets/MCC/adc_clk.png" alt="ADC Clock" title="MCC ADC shared clock configuration" width="50%">

<img src="assets/MCC/adc1.png" alt="ADC1 Configuration" title="MCC ADC1 configuration" width="80%">

<img src="assets/MCC/adc2.png" alt="ADC2 Configuration" title="MCC ADC2 configuration" width="80%">

<img src="assets/MCC/adc3.png" alt="ADC3 Configuration" title="MCC ADC3 configuration" width="80%">

### CMP3 / DAC3

Comparator 3 monitors the DC bus current (CMP3A input) against a DAC3 reference for hardware overcurrent protection. DAC3 default value: 2900 counts (valid range: 0–3890 / 0x000–0xF32). Comparator blanking is enabled (CBE) with 45 mV hysteresis. Leading-edge blanking (TMCB = 500 ns) is configured in firmware post-init.

<img src="assets/MCC/cmp3_dac3.png" alt="CMP3 DAC3 Configuration" title="MCC CMP3/DAC3 configuration" width="50%">

### OPA (OPA1 / OPA2 / OPA3)

On-chip operational amplifiers configured for current sense signal conditioning. The screenshot shows OPA1; **OPA2 and OPA3 are configured identically**. OPA1 and OPA2 amplify phase current shunt signals for ADC1 and ADC2. OPA3 amplifies the DC bus current shunt signal for ADC3 and CMP3.

<img src="assets/MCC/opa.png" alt="OPA1 Configuration" title="MCC OPA1 configuration" width="50%">

## System and Communication Peripherals

### Clock Configuration

External Input Clock Source is **None**. System clock: 200 MHz FCY. Peripheral clock: 200 MHz (Fp). PWM clock: 400 MHz.

<img src="assets/MCC/clock_pll.png" alt="Clock PLL" title="MCC Clock PLL configuration" width="50%">

<img src="assets/MCC/clock_system.png" alt="Clock System" title="MCC System clock configuration" width="50%">

<img src="assets/MCC/clock_pwm.png" alt="Clock PWM" title="MCC PWM clock configuration" width="50%">

<img src="assets/MCC/clock_adc.png" alt="Clock ADC" title="MCC ADC clock configuration" width="50%">

<img src="assets/MCC/clock_dac.png" alt="Clock DAC" title="MCC DAC clock configuration" width="50%">

<img src="assets/MCC/clock_spi.png" alt="Clock SPI" title="MCC SPI clock configuration" width="50%">

<img src="assets/MCC/clock_ccp.png" alt="Clock CCP" title="MCC CCP clock configuration" width="50%">

### SPI1

SPI1 at 20 MHz communicates with the LAN8651 10BASE-T1S MAC-PHY.

<img src="assets/MCC/spi.png" alt="SPI1 Configuration" title="MCC SPI1 configuration" width="50%">

### DMA (DMA0 / DMA1)

DMA channels 0 and 1 provide TX/RX acceleration for zero-copy TC6 frame transfers between SPI1 and the LAN8651.

<img src="assets/MCC/dma0.png" alt="DMA0 Configuration" title="MCC DMA Channel 0 configuration" width="50%">

<img src="assets/MCC/dma1.png" alt="DMA1 Configuration" title="MCC DMA Channel 1 configuration" width="50%">

### I2C1

I2C1 reads the MAC address from the EEPROM (address 0x58) on the LAN8651 Click board at startup. It uses the fixed pins SDA1 = RB3 and SCL1 = RB4 on the XPRO1 header. Host mode is interrupt-driven, at ~400 kHz (`I2C1HBRG = I2C1LBRG = 0x66`).

<img src="assets/MCC/i2c.png" alt="I2C Configuration" title="MCC I2C configuration" width="50%">

> **Note:** This screenshot predates the XPRO1 rerouting and shows I2C3. The settings are otherwise unchanged; only the PLIB instance moved to I2C1.

### UART1

UART1 provides printf debug output (startup banner and status messages). Used for development diagnostics only.

<img src="assets/MCC/uart.png" alt="UART Configuration" title="MCC UART1 configuration" width="50%">

### Timers (TMR1 / SCCP1)

- **TMR1** — System tick timer (10 µs resolution) for non-real-time timing (LED heartbeat, button debounce, lwIP timeouts)
- **SCCP1** — FOC execution time measurement timer. Started/stopped around the FOC ISR to measure loop time (~15.6 µs)

<img src="assets/MCC/tmr1.png" alt="TMR1 Configuration" title="MCC TMR1 — System tick timer" width="60%">

<img src="assets/MCC/timerMeasurement.png" alt="Timer Measurement Configuration" title="MCC SCCP1 — FOC execution time measurement" width="60%">

## T1S Click on XPRO1: Pin Assignment in MCC Melody

The Two-Wire ETH (LAN8651) Click sits on the **XPRO1** header of the MCLV-48V-300W. Earlier versions of this project used the XPRO2 I2C pins (I2C3) and wrong INT/RST pins, so the MAC EEPROM read hung at startup. The fix (commit `3e6024b`) was first made by editing the MCC-generated files directly. To keep it through regeneration, the MCC project `dspic33ak512_t1s.mc3` must contain the same assignment. This section describes how to set it in MCC Melody.

### Target assignment

| Signal | MCC name | Pin | DIM pin | Configuration |
|---|---|---|---|---|
| MAC EEPROM SDA | I2C1 SDA1 | **RB3** | DIM:098 | Fixed I2C pin, digital |
| MAC EEPROM SCL | I2C1 SCL1 | **RB4** | DIM:100 (R42) | Fixed I2C pin, digital |
| LAN8651 IRQ | `XPRO1_INT` | **RA8** | DIM:094 (R32) | GPIO input, digital, IOC negative edge |
| LAN8651 reset | `XPRO1_RST` | **RD9** | DIM:086 (R38) | GPIO output, digital |
| LAN8651 chip select | `XPRO1_CS` | RA14 | — | GPIO output (unchanged) |

Previous (wrong) assignment: I2C3 on RC6/RC7, `XPRO1_INT` on RB3, `XPRO1_RST` on RG0.

Sources: MCLV-48V-300W User's Guide table D-1 (XPRO1 header) and the dsPIC33AK512MC510 Motor Control DIM Information Sheet (DS70005553). RB3/RB4 are also PGD1/PGC1. This does not conflict with debugging, because the DIM routes the PKoB4 to PGC2/PGD2 (RA1/RA0).

### Steps in MCC Melody

1. **Open the project.** In VS Code, open MPLAB Code Configurator on `dsPIC33AK512MC510_MCLV48V300W_T1S/mcc/dspic33ak512_t1s.mc3`.
2. **Switch the I2C peripheral.** In *Project Resources*, select the **I2C Host** driver and change its PLIB dependency from **I2C3** to **I2C1**. Keep the existing settings: host mode, interrupt-driven, ~400 kHz (BRG `0x66`). If I2C3 still appears under *Project Resources → PLIB*, remove it.
3. **Check the I2C pins.** In *Pin Grid View*, SDA1 must be locked on **RB3** and SCL1 on **RB4**. On this device they are fixed pins, not PPS. RC6/RC7 must no longer show an I2C function.
4. **Move the GPIOs.** In the *Pins* row of the Pin Grid:
   - Unlock the GPIO on **RB3** (old INT) and on **RG0** (old RST).
   - Lock **RA8** as *GPIO input* and **RD9** as *GPIO output*.
5. **Name and configure the pins.** In *Pin Manager → Pins* (table view):
   - RA8: Custom Name `XPRO1_INT`, Analog **unchecked**, IOC **negative**, no pull-up.
   - RD9: Custom Name `XPRO1_RST`, Analog **unchecked**, output, no pull-up.

   The custom names matter: `src/hal/T1S/t1s_lwip_hal.h` and the TC6 glue code use the `XPRO1_*` macros from `pins.h`.
6. **Interrupts.** In *System → Interrupt Manager*, enable **I2C1** (general interrupt) and **Change Notice A** at priority **1**, which matches the other T1S interrupts. Change Notice B is no longer needed for `XPRO1_INT`.
7. **Generate**, then do the checks that are needed after every regeneration of this project:
   - Delete the stub `dsPIC33AK512MC510_MCLV48V300W_T1S/main.c` that MCC recreates. `main()` lives in `src/main.c`.
   - `mcc_generated_files/system/src/system.c` is hand-merged and MCC does not overwrite it. Check that it includes `../../i2c_host/i2c1.h` and calls `I2C1_Initialize()`, not I2C3. Also check that other modules such as `SCCP2_Timer_Initialize()` are still called.
   - The fileSet in `.vscode/AK512_FOC_T1S.mplab.json` must list `mcc_generated_files/i2c_host/src/i2c1.c`, not `i2c3.c`. In the parent Blue Wedge repository, the same applies to `.vscode/AIoT_Smart_Motor_dspic33ak.mplab.json`.
8. **Verify the result** against the committed code:
   ```
   git status dsPIC33AK512MC510_MCLV48V300W_T1S/mcc_generated_files
   git diff   dsPIC33AK512MC510_MCLV48V300W_T1S/mcc_generated_files
   ```
   Only cosmetic differences are expected, such as comments or ordering. The functional lines must stay the same:

   | File | Expected content |
   |---|---|
   | `system/pins.h` | `XPRO1_INT_*` → `_LATA8`/`_RA8`/`_TRISA8`, `XPRO1_RST_*` → `_LATD9`/`_RD9`/`_TRISD9` |
   | `system/src/pins.c` | `ANSELA = 0x0EFF`, `ANSELB = 0xFFE7`, `ANSELD = 0xFC00`, `TRISD = 0xFDF0`, `TRISG = 0x0007`, `CNEN1Abits.CNEN1A8 = 1`, `CNCONAbits.ON = 1`, `_CNAInterrupt` |
   | `system/src/interrupt.c` | `IPC10bits.I2C1IP = 1`, `IPC15bits.CNAIP = 1` |
   | `i2c_host/src/i2c1.c` | `I2C1HBRG = I2C1LBRG = 0x66` |

   If any of these change, or if `i2c3.c` / `_CNBInterrupt` reappear, MCC does not have the assignment yet. Fix the setting in MCC rather than in the generated file.

On hardware, the UART1 message `MAC EEPROM: I2C timeout, using fallback MAC` at startup means that I2C1 is not reaching the Click. The board still joins the network, but with the default MAC.
