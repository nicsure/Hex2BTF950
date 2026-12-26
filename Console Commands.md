# Console commands

This reference describes the text commands implemented in [`Source/serial/commands.c`](Source/serial/commands.c). Entries are ordered by command letter, with the punctuation command first. The [serial protocol dispatcher](Source/serial/protocol.c) passes bytes to this parser when the text console is active.

## Sending commands and reading replies

- The normal serial configuration is **38400 baud, 8 data bits, no parity, 1 stop bit**. Use the current baud rate if it has been changed.
- End each command with **carriage return** (CR, `0x0D`). CRLF works because the parser ignores LF. ASCII letters are case-insensitive.
- When there are arguments, put one ASCII space after the command letter and use the field widths shown below. Keep each command to **31 bytes or fewer**, excluding CR and LF. The input length wraps at 32 bytes.
- Normal reply lines end in CRLF. Reply mode `2` is the default and adds a leading CRLF and a trailing `cmd:` prompt. Use `E 1` for script-friendly replies or `E 0` to suppress replies.
- Errors use `E Invalid <reason>`. Common reasons include `Input` for a malformed line, `Query` for an unrecognized one-letter query, `Command` for an unrecognized command with arguments, and `Parameters` for malformed raw values. Some handlers return before the shared prompt and input-buffer reset, so a malformed command can also affect subsequent input.
- Unless otherwise stated, channel, modulation, frequency, and power commands target the active VFO. The replies below omit framing and the prompt.

## `!` Read a memory byte

- **Request** `! AAAAAAAA`, where the address is exactly eight hexadecimal digits without a prefix.
- **Reply** `! VV`, with the byte in two hexadecimal digits.
- The firmware reads one byte directly at the supplied MCU address. The handler performs no address-range validation.

## `B` Bandwidth

- **Query** `B`.
- **Set** `B W` for wide, `B N` for narrow, or `B A` for automatic.
- **Reply** `B W` or `B N` for the effective bandwidth. A configured automatic bandwidth appends ` A`, as in `B N A`.

## `C` Channel

- **Query** `C`.
- **Set** `C NNN` for a three-digit channel number from `001` through `999`.
- **Reply** `C NNN` with the channel actually loaded. The loader searches forward for a valid channel when needed, within the current group if one is active.
- Both forms require a stored channel to be active. Frequency mode returns `E Invalid Mode`.

## `D` Signal and extra noise

- **Query** `D`.
- **Reply** `D RRR NNN`. The fields are the raw firmware RSSI (`gRssi`) and extra-noise (`gExNoise`) readings, in decimal with a minimum width of three digits each.

## `E` Reply mode

| Request | Effect |
| --- | --- |
| `E 0` | Suppress replies, errors, and the prompt. |
| `E 1` | Send replies and errors without console decoration. |
| `E 2` | Send replies and errors with a leading CRLF and trailing `cmd:` prompt. This is the default. |

There is no separate acknowledgement line. The leading CRLF depends on the mode at the start of the command, and the trailing prompt depends on the mode after the change.

## `F` Receive frequency

- **Query** `F`.
- **Set** `F HHHHHHHHHH`, using exactly ten decimal digits in hertz, zero-padded, with no decimal point. For example, `F 0027010000` sets 27.010 MHz.
- **Reply** `F HHHHHHHHHH` with the resulting RX frequency in hertz. The setter moves TX by the same amount to preserve the current TX–RX offset before VFO validation.
- Frequency input and readback use 10 Hz resolution. The units digit is parsed and discarded. The input validation range is 1,000,000 through 999,999,990 Hz. [Frequency constants](Source/hub/hub.h#L1110)

## `G` Group

- **Query** `G`.
- **Set** `G A` through `G Z`.
- **Reply** `G L` for the resulting group. A successful set also sends `C NNN`.
- Requires an active group. The setter selects the requested group if populated, otherwise searches forward and wraps from Z to A. It loads the channel last used in that group for the active VFO, seeking forward when needed.

## `KISS ON` Stage KISS mode

Send `KISS ON` to set the pending KISS mode flag, then send `RESTART` to apply it. The first command has no dedicated acknowledgement and uses the normal prompt behavior.

## `M` Operating mode

- **Query** `M`.
- **Set** `M V`, `M F`, or `M 0` for frequency mode, `M C` or `M 1` for channel mode, and `M G` or `M 2` for group mode.
- **Reply** `M 0`, `M 1`, or `M 2` for the resulting mode. The setter invokes the same mode action as the radio UI.

## `P` Keypad key

- **Set** `P K` to assign the remote keypad key. Send `P X` to release it.
- **Reply** `P K`, echoing the requested key code.

| Key code | Meaning |
| --- | --- |
| `0` through `9` | Number keys |
| `*`, `#` | Star and hash |
| `G`, `R` | Menu and Exit |
| `U`, `D` | Up and Down |
| `S`, `T` | Side keys S1 and S2 |
| `E` | Emergency key |
| `X` | Release the remote key |

## `Q` Modulation

- **Query** `Q`.
- **Set** `Q 0` for FM, `Q 1` for AM, `Q 2` for sideband mode (internal `MODULATION_DSB`), or `Q 3` for automatic modulation.
- **Reply** `Q N` for the effective modulation. Automatic configuration appends ` A`, as in `Q 0 A`. Sideband mode uses the channel's existing USB/LSB selection. [Sideband display](Source/ui/text.c#L124)

## `R` BK4829 register

- **Read** `R RR`.
- **Write and read back** `R RR VVVV`. Use a two-digit hexadecimal register address from `00` through `7F` and a four-digit hexadecimal value without a prefix.
- **Reply** `R RR VVVV`, for example `R 40 34C0`.
- The command targets the BK4829 chip currently selected by the driver. During interrupt-driven AM/SSB transmit, the driver returns cached values and ignores ordinary writes. [Register driver](Source/hardware/bk4829.c#L222)

## `RESTART` Apply pending serial mode

Send `RESTART` after `KISS ON` to enter KISS mode. The handler copies the pending flag into `kissMode` and returns immediately, before the usual trailing prompt and buffer reset. The pending flag starts at zero when the firmware boots.

## `S` Squelch state

- **Query** `S`.
- **Reply** `S 0` for closed or `S 1` for open.

## `T` Transmit frequency

- **Query** `T`.
- **Set** `T HHHHHHHHHH`, using the same ten-digit hertz format, range, and 10 Hz resolution as `F`. For example, `T 0027010000` sets 27.010 MHz.
- **Reply** `T HHHHHHHHHH`. The setter assigns the TX frequency before VFO validation.

## `U` SI4732 transaction

- **Request** `U XX XX ...`, optionally followed by ` | NN` for the response length in hexadecimal. Use spaces on both sides of the pipe. The response defaults to one byte and can be set to `01` through `10` (1–16 bytes).
- **Example** `U 14 | 01` sends byte `14` and requests one response byte.
- **Reply** `SI4732: XX XX ...`, with one two-digit hexadecimal field per response byte. The handler waits for the chip, writes the request, waits again, then reads the response.
- Request tokens accept one or two hexadecimal digits. The 31-byte console limit applies to the entire line. Invalid input can stop parsing and leave a valid prefix to be sent. An empty request or an out-of-range response length produces no transaction reply.

## `V` Active VFO

- **Query** `V`.
- **Set** `V A` or `V 1`, `V B` or `V 2`, and `V C` or `V 3`.
- **Reply** `V 1`, `V 2`, or `V 3`. A set also updates the multiwatch VFO, clears the squelch override, and refreshes the display and radio.

## `W` Raw settings field

- **Read** `W OOOO B`.
- **Write and read back** `W OOOO B VVVVV`.
- **Reply** `W OOOO B VVVVV`. For example, `W 0000 1` reads the first settings byte.
- `OOOO` is a four-digit decimal byte offset from `0000` to `1022` in the firmware's live `settings` structure. `B` is `1` for a byte or `2` for a 16-bit value. A 16-bit access uses the containing aligned word, so an odd offset addresses the same word as the preceding even offset.
- Use five decimal digits for the value. The intended ranges are `00000`–`00255` for a byte and `00000`–`65535` for a 16-bit value. The parser accumulates the value in 16 bits, so larger five-digit inputs wrap before storage or byte-range checking.
- A write updates the settings structure in RAM and refreshes the VFO and display. Offsets depend on the firmware build's settings layout. [Settings definition](Source/hub/hub.h)

## `X` Remote PTT

- **Set** `X 1` to request PTT or `X 0` to release the remote request.
- **Reply** `X 1` when remote PTT is requested and the active VFO has a nonzero TX power setting, otherwise `X 0`. The reply reports the request state. Actual RF keying follows the radio's normal TX logic.

## `Y` Transmit power

- **Query** `Y`.
- **Set** `Y N`, where `N` is a power setting index from `0` through `6`.
- **Reply** `Y N` with the active VFO's resulting power index. Index `0` disables TX on that VFO. The indices represent firmware settings.

## `Z` Squelch, signal, and extra noise

- **Query** `Z`.
- **Reply** `Z S RRR NNN`. This combines the squelch state from `S` with the RSSI and extra-noise fields from `D`.

## Shared C functions

- `commandByte()` accepts one UART byte and assembles the command. `commandProcess()` dispatches the completed command. `commandReset()` clears the command buffer and length.
- `commandReply()` sends a reply line. `commandReplyNoLine()` sends text without appending CRLF. Both respect the reply mode.
- `commandReportError()` writes the standard error prefix and reason. `commandReportInvalidMode()` emits the mode error used by channel and group commands.
- `commandReportBandwidth()`, `commandReportChannel()`, `commandReportFreq()`, `commandReportGroup()`, `commandReportMode()`, `commandReportPeek()`, `commandReportModulation()`, `commandReportRegister()`, `commandReportSignal()`, `commandReportSquelchState()`, `commandReportVfo()`, `commandReportPTT()`, `commandReportPower()`, and `commandReportSquelchAndSignal()` format the command replies described above.
