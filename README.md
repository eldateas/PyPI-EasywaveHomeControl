# EASYWAVE Home Control

Pure Python async/await implementation for controlling EASYWAVE radio modules (RX11, RX21, RX22, RX25, RX09).

Optimized for **Home Assistant integration** with a non-blocking async API and a **codec layer** for typed telegram/state parsing.

## What's New in 0.4.5

- **Dead link drops the port** — an in-flight health check finishes locally, the gateway reports the loss, and a dead ESPHome proxy is released with `force_disconnect()` instead of `close()`
- Connection warnings lead with `[port=… link=…]`. The library name stays in the logger name

## What's New in 0.4.4

- **Transmitter battery** — a real press is push then release. Low battery is a later push `0x80` plus release: `battery_low` only, no second press or release. `TransmitterBatteryTracker` emits `battery_normal` after two later OK telegrams

## What's New in 0.4.3

- **Disconnect during a health check** — a cancelled `PING_RCV` on an already dead link is finished locally, without `CANCEL_IO` or another read

## What's New in 0.4.2

- **Receive timeouts release the request slot** — a timed-out or cancelled listen is dropped, and the module is stopped with `CANCEL_IO` once it has a handle
- **Receive default is `None`** — a listen stays in the RX11 until a telegram arrives or the host cancels it

## What's New in 0.4.1

- **Sensor codec = Table 6 only** — type 4 = temperature (`n/20` K), type 5 = humidity (`100·n/4095`); applies to RX11/RX21/RX22/RX25
- Removes incorrect NEO `/100` scaling; humidity rounded to 1 decimal; verified with live `SENSOR_DATA` telegrams
- `SensorMeasurementPayload.temperature_kelvin`; `NEO` / `LEGACY_RX21` kept as deprecated aliases

## What's New in 0.4.0

- **HA `async-dependency`** — serial I/O via `serialx` async APIs; no blocking `pyserial` on the event loop
- RX/TX handler awaits `read()`/`write()` (no `in_waiting` busy-wait)
- USB discovery uses `serialx` async/sync listing; sync probes only in executors
- **77 unit tests** including event-loop-safety coverage

## What's New in 0.3.1

- **Dual/quad motor summary fix** — mode 0 reports position (`0–100`) in the same field as activity; `MotorSummaryChannelState.position` is now populated correctly
- Multi-motor summary types exported from `easywave_home_control.codec`
- **71 unit tests**

## What's New in 0.3.0

- **Gateway layer** — `create_gateway()`, `RxModuleGateway` / `EasywaveGateway`, protocol facades (`ew`, `ewb`, `sec`)
- **`EntityKind` taxonomy** — explicit integration device categories per transceiver profile
- **`TransceiverProfile` registry** — capability gating for HA config flows; `register_transceiver_profile()` for successors
- **`Rx09Gateway`** — prepared ASCII Easywave Basic gateway
- **69 unit tests**

## What's New in 0.2.1

- **Sensor codec fix (STH01)** — correct EWneo type mapping and `/100` scaling for temperature and humidity
- **Legacy RX21 format** — optional `SensorPayloadFormat.LEGACY_RX21` for Table 6 sensors (`/10`, swapped type codes)
- **55 unit tests** — including dedicated sensor payload coverage

## What's New in 0.2.0

- **EWB codec** — parse/encode state for all seven neo device types (switch, dimmer, motor, dual/quad variants)
- **Secwave codec** — IRP helpers and parsers for SEC_RCV, SEC_LEARN, SEC_SEND, SEC_REPLY_QUERY (aligned with RX21 spec)
- **Easywave Basic codec** — button-byte encoding and `parse_ew_rcv_ex_result` for EW telegrams
- **Protocol fixes** — corrected Secwave IRP/ICP layouts; spec-accurate RX09 response parsing
- **Examples & tests** — updated HA/coordinator patterns; 45 unit tests

## Features

- **Pure Async/Await** — serial I/O via `serialx`; no blocking calls on the event loop
- **HA-ready** — satisfies Home Assistant `async-dependency` (open/read/write off the blocking path)
- **Multi-Family Support** — binary protocol (RX11/21/22/25) + ASCII protocol (RX09)
- **Gateway layer** — connection lifecycle, health, reconnect; recommended integration entry point
- **Codec layer** — typed parse/encode instead of raw byte juggling
- **Clean API** — `create_gateway()` for integrations; `AsyncDeviceFactory` / device `.create()` for low-level access
- **Type Hints** — Pylance strict-mode compliant annotations

## Installation

```bash
pip install easywave-home-control
```

## Quick Start

```python
import asyncio
from easywave_home_control import RX11Device, RX11ErrorCode

async def main():
    device = await RX11Device.create(port="/dev/ttyUSB0", timeout=5.0)
    try:
        connected = await device.ping_request(timeout=3.0)
        print(f"Connected: {connected}")

        result, hw_version = await device.query_hw_version()
        if result == RX11ErrorCode.SUCCESS:
            print(f"Hardware: {hw_version}")
    finally:
        await device.disconnect()

asyncio.run(main())
```

## Codec Layer

The library separates **protocol transport** (IRP/ICP over serial) from **codec parsing** (state words, telegrams, sensor payloads). For integrations, use **`EasywaveGateway`** for connection lifecycle (compare `enocean_async.Gateway`); use the codec for parse/encode.

### Transceiver profiles (HA capability gating)

Each transceiver model has a **profile** declaring supported protocols and EWB device types.
Home Assistant should read this before offering entity types in config flow:

```python
from easywave_home_control import get_transceiver_profile, create_gateway, GatewayProtocol, EntityKind

profile = get_transceiver_profile("RX11")
for kind in profile.supported_entity_kinds():
    ...  # easywave_transmitter, easywave_receiver, easywave_neo_*, secwave_*

gateway = create_gateway("RX11", GatewayConfig(port="/dev/ttyUSB0"))
```

Register a **future RX11 successor** without library code changes:

```python
from easywave_home_control.gateway import (
    TransceiverFamily,
    TransceiverProfile,
    GatewayProtocol,
    register_transceiver_profile,
)

register_transceiver_profile(TransceiverProfile(
    id="RX11_PRO",
    family=TransceiverFamily.RX_MODULE,
    protocols=frozenset({GatewayProtocol.EW, GatewayProtocol.EWB}),
    ewb_device_types=frozenset({...}),
    usb_ids=frozenset({(0x155A, 0x1015)}),
    usb_discovery=True,
))
```

| Transceiver | Entity kinds |
|-------------|----------------|
| RX11 | all six `EntityKind` values |
| RX21/22/25 | same as RX11 (port required) |
| RX09 | `easywave_transmitter`, `easywave_receiver` only |

### Gateway (recommended for integrations)

`RxModuleGateway` (alias `EasywaveGateway`) supports **RX11, RX21, RX22, RX25** with protocol facades:

| Facade | Protocol | Examples |
|--------|----------|----------|
| `gateway.ew` | Easywave Basic | `send_command`, `receive_ex`, `receive_button`, send loop |
| `gateway.ewb` | EWneo (EWB) | `join_device`, `change_state`, `query_state`, `receive` |
| `gateway.sec` | Secwave | `receive`, `learn`, `send_command_telegram`, storage mgmt |

```python
from easywave_home_control import (
    EasywaveGateway,
    GatewayCallbacks,
    GatewayConfig,
)

gateway = EasywaveGateway(
    GatewayConfig(transceiver_id="RX11", port="/dev/ttyUSB0", auto_listen=True),
    callbacks=GatewayCallbacks(on_telegram=handle_telegram),
)
await gateway.start()

await gateway.ew.send_command(gateway_serial, button=0)
await gateway.ewb.change_state(gw, receiver, device_type, mode, command)
error, telegram = await gateway.sec.receive()

await gateway.stop()
```

For UART modules (RX21/22/25), set `transceiver_id` and `port` (USB discovery is RX11-oriented).

Connection lifecycle (health, reconnect, USB swap) lives in the gateway; Home Assistant wires callbacks to entities only.

### Easywave Bidi (EWB neo)

```python
from easywave_home_control import parse_ewb_rcv, parse_ewb_state, encode_ewb_state
from easywave_home_control.codec import StateDirection, SwitchChangeCommand, SwitchDesiredAction
from easywave_home_control.protocols.rx11_rx2x.protocol import DeviceType

# Listen loop (after ewb_rcv_request)
event = parse_ewb_rcv(info_type, serial, info_data, device_type=DeviceType.EWB_DT_SWITCH)

# Query / change state
state = parse_ewb_state(device_type, mode, raw_bytes)
raw = encode_ewb_state(
    device_type, 0,
    SwitchChangeCommand(action=SwitchDesiredAction.ON),
    direction=StateDirection.TO_DEVICE,
)
```

Supported device types: switch, dual/quad switch, dimmer, motor, dual/quad motor.

### DATA sensors (STH01 / SENSOR_DATA)

RX Spec **Table 6** is the only valid encoding for `info_type` 0x02 on all RxModule
gateways (RX11/RX21/RX22/RX25):

- wire type **4** = temperature → `T = n/20` Kelvin → `temperature_celsius = n/20 − 273.15`
- wire type **5** = humidity → `φ = 100 · n / 4095` % (rounded to 1 decimal)

```python
from easywave_home_control.codec import MeasurementType, parse_sensor_payload

payload = parse_sensor_payload(info_data)  # always Table 6
if payload.measurement_type == MeasurementType.TEMPERATURE:
    print(payload.temperature_celsius, payload.temperature_kelvin)
elif payload.measurement_type == MeasurementType.HUMIDITY:
    print(payload.humidity_percent)
```

`SensorPayloadFormat.NEO` / `LEGACY_RX21` remain as deprecated aliases (same Table 6 behavior).

ST01/ST02, SH01, SL01, and RTS40 use classic button telegrams, not this 8-byte payload.

### Easywave Basic (EW)

```python
from easywave_home_control.codec import easywave, parse_ew_rcv_ex_result

button_byte = easywave.encode_send_button_byte(easywave.EasywaveSendButton.A)
await device.ew_send_cmd_request(gateway_serial, button_byte)

error_code, event = parse_ew_rcv_ex_result(await device.ew_rcv_ex_request())
```

### Secwave

```python
from easywave_home_control import secwave

error_code, telegram = secwave.parse_sec_rcv_result(await device.sec_rcv_request())

params = secwave.encode_sec_send_cmd_tel_params(
    secwave.SecSendCmdTelRequest(
        button_number=0,
        query=secwave.SecQuery(wants_reply=True, reply_only=False),
        command=int(secwave.SecwaveCommand.OPEN),
        flags=secwave.SecTransmitterFlags(mobile=False, low_battery=False),
    )
)
result, primary, secondary = await device.sec_send_cmd_tel_request(params)
response = secwave.parse_sec_send_response(primary, secondary, queried_reply=True)
```

See [examples/](examples/) and [examples/README.md](examples/README.md) for full workflows.

## Device Support

### RxModule Family (Binary Protocol)

| Device | Type | EW | EWB | Secwave | Baudrate |
|--------|------|----|-----|---------|----------|
| **RX11** | USB Transceiver | ✓ | ✓ | ✓ | 115200 |
| **RX21** | Serial Module | ✓ | ✓ | ✓ | 115200 |
| **RX22** | Serial Module | ✓ | ✓ | ✓ | 115200 |
| **RX25** | Serial Module | ✓ | ✓ | ✓ | 115200 |

### RX09 Family (ASCII Protocol, Easywave Basic only)

| Device | Type | Baudrate | Notes |
|--------|------|----------|-------|
| **RX09** | Basic Transceiver | 57600 | Spec-accurate ASCII command parsing |

## Async API

### RxModule Devices

```python
from easywave_home_control import RX11Device, RX11ErrorCode

device = await RX11Device.create(port="/dev/ttyUSB0")

# Easywave Basic
result, info_type, serial, info_data = await device.ew_rcv_ex_request()
await device.ew_send_cmd_request(gateway=gateway_serial, button=0)

# Easywave Bidi
result, device_type, receiver = await device.ewb_join_device_request(gateway_serial)
result, mode, state = await device.ewb_query_state_request(gateway, receiver, desired_mode=0)

# Secwave
result, stor_index, *_ = await device.sec_rcv_request()
await device.sec_learn_request(user_data=0x00000001, timeout=30.0)
```

Continuous receives (`ew_rcv_ex_request`, `ew_rcv_button_request`, `ewb_rcv_request`, `sec_rcv_request`, RX09 `receive_telegramm`) default to `timeout=None`. The RX11 keeps that request until a telegram arrives or the host cancels the wait. A finite `timeout` is enforced with `CANCEL_IO` after the module assigns a handle and returns `ERR_RF_TIMEOUT`. Cancelling the awaiting task does the same and then raises `CancelledError` (`ERR_CANCELED`). `GatewayConfig.listen_timeout` follows the same default.

### RX09 Device

```python
from easywave_home_control import RX09Device, RX09ErrorCode

device = await RX09Device.create(port="/dev/ttyUSB0")

result, serial_number, button = await device.receive_telegramm()
result, num_positions = await device.query_positions()
result = await device.send_telegramm(position=0, button="A")
```

### Common Methods (All Devices)

```python
await device.connect()          # called automatically by .create()
await device.disconnect()
await device.get_device_info()
await device.ping_request(timeout=5.0)
device.is_connected
```

### RxModule Status Properties

```python
device.connection_status   # "connected", "disconnected", "reconnecting", "error", "hardware_error"
device.has_hardware_error
device.state_good
device.last_error
```

## Examples

| Example | Description |
|---------|-------------|
| [ew_send_receive_example.py](examples/ew_send_receive_example.py) | EW gateway discovery, send, receive with codec |
| [ewb_pairing_example.py](examples/ewb_pairing_example.py) | EWB join, query, change, listen |
| [secwave_example.py](examples/secwave_example.py) | Secwave listen, learn, send, reply |
| [ha_integration_full_example.py](examples/ha_integration_full_example.py) | HA coordinator pattern (restore, listen, turn_on) |

## Testing

```bash
pip install -e ".[dev]"
pytest tests/ -v
```

## Protocol Details

### RxModule (RX11/21/22/25)

Binary protocol: `[SOP 0x81] [Function + Params] [EOP 0x82]` with byte stuffing, IRP/ICP request/response pairs, and optional indefinite timeouts on receive functions.

### RX09 (RTR09)

ASCII protocol at 57600 8N1: comma-separated commands, `\r` terminator, responses such as `ID,<vendor>,<device>,<version>` and spontaneous `REC,<serial>,<button>`.

## Requirements

- Python 3.9+
- serialx >= 1.2.2

## License

Apache License 2.0 — see [LICENSE](LICENSE).

## Contributing

Contributions are welcome! Please submit issues and pull requests to the [Home Assistant repository](https://github.com/home-assistant/core).

## Support

For integration guidance, see the [Home Assistant Easywave Integration](https://www.home-assistant.io/integrations/easywave) documentation.
