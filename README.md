# LocalWiZ-MQTT Bridge

A bridge between WiZ smart lights and MQTT, enabling local control and integration with home automation systems like Home Assistant.

## Features

- 🏠 Local control of WiZ smart lights without cloud dependency
- 🔄 Automatic discovery of WiZ lights on your network
- 🌐 MQTT integration for use with Home Assistant and other smart home systems
- 💡 Light groups — control several lights as one and get an aggregated group status
- 🐳 Docker and Docker Compose support for easy deployment
- 🔄 Periodic rediscovery of lights to handle network changes
- 🔒 Secure MQTT authentication support

## Prerequisites

- Python 3.9+
- Docker and Docker Compose (optional)
- MQTT broker (e.g., Mosquitto)
- WiZ smart lights connected to your local network

## Installation

### Using Docker (Recommended)


1. Clone this repository:
   ```bash
   git clone https://github.com/jussikin/localwiz-mqtt.git
   cd localwiz-mqtt
   ```

2. Copy the example environment file and edit it:
   ```bash
   cp .env.example .env
   nano .env
   ```

3. Update the `.env` file with your MQTT broker details and network configuration.

4. Start the service using Docker Compose:
   ```bash
   docker-compose up -d
   ```

### Manual Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/localwiz-mqtt.git
   cd localwiz-mqtt
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -e .
   ```

4. Copy the example environment file and edit it:
   ```bash
   cp .env.example .env
   nano .env
   ```

5. Run the service:
   ```bash
   python main.py
   ```

## Configuration

Edit the `.env` file to configure the bridge:

```ini
# Broadcast addresses for WiZ light discovery (comma-separated)
BROADCAST_ADDRESSES=192.168.1.255,192.168.0.255

# MQTT broker connection details
MQTT_BROKER=your-mqtt-broker
MQTT_PORT=1883
MQTT_USERNAME=your-username
MQTT_PASSWORD=your-password

# Base MQTT topic (will be used as prefix for all topics)
MQTT_TOPIC=wiz/lights

# Logging level (DEBUG, INFO, WARNING, ERROR, CRITICAL)
LOG_LEVEL=INFO

# How often to rediscover lights (in seconds, default: 300 = 5 minutes)
DISCOVERY_INTERVAL=300

# Consecutive missed discovery cycles before a light is marked offline (default: 3)
OFFLINE_AFTER_MISSES=3
```

> **Connectivity stickiness:** WiZ discovery uses UDP broadcast, so an occasional
> reply can be dropped even when a light is present. To avoid flapping, a light is
> only reported `offline` after `OFFLINE_AFTER_MISSES` consecutive missed discovery
> cycles (default 3). During the grace period it keeps its last-known state and its
> `last_seen` timestamp stays at the time it actually last responded. The effective
> grace window is roughly `DISCOVERY_INTERVAL × OFFLINE_AFTER_MISSES` seconds.

## MQTT Topics

The bridge uses the following MQTT topic structure:

- `{MQTT_TOPIC}/discovery` - Discovery status messages
- `{MQTT_TOPIC}/{MAC_ADDRESS}/state` - Current state of the light
- `{MQTT_TOPIC}/{MAC_ADDRESS}/set/command` - Send commands to the light

Multiple lights can also be controlled together as a group — see [Light Groups](#light-groups).

### Commands

Send one of the following commands to the `.../set/command` topic:

- `ON` - Turn the light on
- `OFF` - Turn the light off
- `0-255` - Set brightness (0-255)

## Light Groups

You can control several lights as a single unit. Define groups in `.env` using
`GROUP_<NAME>=mac,mac,...` — members are MAC addresses (colons optional), and the group
name becomes lowercase in the topics. For example:

```ini
# .env
GROUP_LIVINGROOM=a8bb50aabbcc,a8bb50ddeeff
GROUP_KITCHEN=a8bb50112233
```

### Group topics

Each group gets its own set of topics under `{MQTT_TOPIC}/groups/{name}`:

| Topic | Direction | Payload |
| --- | --- | --- |
| `{MQTT_TOPIC}/groups/{name}` | published | Aggregated status JSON — `state`, `brightness`, `members_total`, `members_online`, `members_on`, `connected`, `status` |
| `{MQTT_TOPIC}/groups/{name}/state` | published | `ON` if **any** member is on, otherwise `OFF` |
| `{MQTT_TOPIC}/groups/{name}/brightness` | published | Average brightness of the members that are on |
| `{MQTT_TOPIC}/groups/{name}/connected` | published | `online` if any member is reachable, otherwise `offline` |
| `{MQTT_TOPIC}/groups/{name}/set/command` | subscribed | `ON` / `OFF` / `0-255` — applied to **every** member |

### How aggregation works

- **State** — the group is `ON` if at least one member is on (`any-on`).
- **Brightness** — the average brightness across the members that are currently on.

### Example

Given `GROUP_LIVINGROOM=a8bb50aabbcc,a8bb50ddeeff` and `MQTT_TOPIC=wiz/lights`:

```bash
# Turn the whole group on
mosquitto_pub -h <broker> -t 'wiz/lights/groups/livingroom/set/command' -m ON

# Dim the whole group
mosquitto_pub -h <broker> -t 'wiz/lights/groups/livingroom/set/command' -m 128

# Turn the whole group off
mosquitto_pub -h <broker> -t 'wiz/lights/groups/livingroom/set/command' -m OFF

# Watch the aggregated status
mosquitto_sub -h <broker> -t 'wiz/lights/groups/livingroom/#' -v
```

> **Note:** Commands take effect on the lights immediately, but the published group
> status is recomputed on the next discovery cycle (see `DISCOVERY_INTERVAL`), so the
> `state`/`brightness` topics may lag by up to one interval before they reflect a change.
> Members that haven't been discovered yet are skipped for that command.

## Home Assistant Integration

Home Assistant can automatically discover the WiZ lights if you have MQTT discovery enabled. The bridge will publish the necessary discovery messages to make the lights appear in Home Assistant.

## Logging

The bridge uses Python's built-in logging system with the following log levels:

- `DEBUG`: Detailed information, typically of interest only when diagnosing problems
- `INFO`: Confirmation that things are working as expected
- `WARNING`: An indication that something unexpected happened (but the software is still working as expected)
- `ERROR`: Due to a more serious problem, the software has not been able to perform some function
- `CRITICAL`: A serious error, indicating that the program itself may be unable to continue running

Set the `LOG_LEVEL` environment variable to control the verbosity of the logs. For example:

```bash
# For minimal logs (only warnings and errors)
LOG_LEVEL=WARNING

# For detailed debugging information
LOG_LEVEL=DEBUG
```

## Troubleshooting

1. **Lights not being discovered**
   - Ensure your lights are connected to the same network
   - Check that the broadcast address is correct for your network
   - Verify that UDP broadcast traffic is allowed on your network

2. **MQTT connection issues**
   - Verify your MQTT broker is running and accessible
   - Check the MQTT broker logs for connection attempts
   - Ensure the MQTT credentials are correct

3. **Check container logs**
   ```bash
   docker-compose logs -f
   ```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
