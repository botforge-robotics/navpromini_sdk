# System

Identity and health. These two endpoints answer "what is this robot?" and "is it well?" —
the first two questions any integration needs settled.

### <span class="verb get">GET</span> `/system/info`

Identity, software versions, and hardware capabilities.

#### Request
- **Method**: `GET`
- **Path**: `/system/info`
- **Headers**: None required
- **Payload**: None

#### Response
- **Status**: <span class="status ok">200 OK</span>

```json
{
  "robot": { "name": "navpromini", "serial": "46884ab7aa441027", "hostname": "navpromini" },
  "sdk_version": "1.0.0",
  "api_version": "v1",
  "ros_distro": "jazzy",
  "model": "NavProMini",
  "uptime_sec": 812.4,
  "capabilities": {
    "mapping": true,
    "navigation": true,
    "docking": true,
    "docking_method": "apriltag",
    "camera": true,
    "virtual_walls": false,
    "fixed_routes": false,
    "missions": true
  }
}
```

| Field | Type | Description |
|---|---|---|
| `robot.name` | `string` | Configured robot name, shown on the robot's own display |
| `robot.serial` | `string` | CPU serial — unique per unit, stable across reinstalls |
| `robot.hostname` | `string` | Network hostname. Informational — address the robot by IP |
| `sdk_version` | `string` | Version of the SDK server |
| `api_version` | `string` | URL namespace in use (`v1`) |
| `uptime_sec` | `number` | How long the SDK server has been running — **not** robot uptime |
| `capabilities` | `object` | Map of enabled subsystem features and behaviors |

!!! tip "Branch on `capabilities`, not on failures"
    A `501` from a reserved endpoint and a temporarily broken subsystem look similar from
    the outside, and only one is worth retrying. Reading capabilities once at startup
    settles it.

#### Error Codes

| Status | Code | Cause / Resolution |
|---|---|---|
| <span class="status err">401</span> | `unauthorized` | Token authentication enabled on robot and header missing or incorrect |

#### Example (cURL)

```bash
curl -s $ROBOT/system/info
```

---

### <span class="verb get">GET</span> `/system/health`

Per-subsystem freshness and hardware monitoring.

#### Request
- **Method**: `GET`
- **Path**: `/system/health`
- **Headers**: None required
- **Payload**: None

#### Response
- **Status**: <span class="status ok">200 OK</span>

```json
{
  "healthy": true,
  "sources": {
    "odom":            { "ok": true, "age_sec": 0.07, "limit_sec": 2.0 },
    "battery":         { "ok": true, "age_sec": 3.44, "limit_sec": 5.0 },
    "imu":             { "ok": true, "age_sec": 0.07, "limit_sec": 2.0 },
    "lidar":           { "ok": true, "age_sec": 0.12, "limit_sec": 3.0 },
    "cpu_temperature": { "ok": true, "age_sec": 0.90, "limit_sec": 10.0 }
  },
  "cpu_temperature_c": 55.1,
  "disk": { "total_gb": 29.5, "free_gb": 18.2, "used_percent": 35.4 }
}
```

| Field | Type | Description |
|---|---|---|
| `healthy` | `boolean` | `true` if every critical sensor and driver source is publishing within its stale limit |
| `sources` | `object` | Per-sensor breakdown with `ok`, `age_sec`, and maximum allowed `limit_sec` |
| `cpu_temperature_c` | `number` | Host processor temperature in degrees Celsius |
| `disk` | `object` | Storage breakdown with `total_gb`, `free_gb`, and `used_percent` |

Each source reports:
- `age_sec` — seconds since that source last published, or `null` if it never has
- `limit_sec` — how stale it is allowed to get before `ok` goes false
- `ok` — `age_sec` is present and within `limit_sec`

A source with `"age_sec": null` has **never** published in this session — usually a driver that failed to start.

The endpoint always returns <span class="status ok">200</span>, including when the robot is unhealthy: the response body is the report itself.

#### Error Codes

| Status | Code | Cause / Resolution |
|---|---|---|
| <span class="status err">401</span> | `unauthorized` | Token authentication enabled on robot and header missing or incorrect |

#### Example (cURL)

```bash
curl -s $ROBOT/system/health
```

---

### <span class="verb get">GET</span> `/system/wifi/status`

Returns Wi-Fi, wired Ethernet (`eth0`), and setup hotspot connectivity state.

```bash
curl -s $ROBOT/system/wifi/status
```

```json
{
  "connected": true,
  "ssid": "SiteWiFi",
  "ip": "192.168.0.127",
  "interface": "wlan0",
  "wifi_connected": true,
  "wifi_ip": "192.168.0.127",
  "ethernet_connected": true,
  "ethernet_ip": "10.42.1.1",
  "hotspot_active": false,
  "hotspot_ssid": "NavPro-Setup-C2CFE7",
  "hotspot_ip": "10.42.0.1"
}
```

### <span class="verb get">GET</span> `/system/wifi/scan` &amp; <span class="verb post">POST</span> `/system/wifi/connect`

Scan nearby Wi-Fi networks or join a site Wi-Fi network (for example, while connected over wired Ethernet `10.42.1.1`).

```bash
curl -s $ROBOT/system/wifi/scan
curl -s -X POST $ROBOT/system/wifi/connect \
     -H 'Content-Type: application/json' \
     -d '{"ssid":"SiteWiFi","password":"secret"}'
```

---

### IMU &amp; Compass Calibration

- **<span class="verb get">GET</span> `/imu/calibrate`** — Poll active calibration stage, progress percentage, sample count, and residual error.
- **<span class="verb post">POST</span> `/imu/calibrate`** — Start standardized 3-step closed-loop BNO055 calibration (gyro bias, accelerometer level, magnetometer 360° ellipsoid auto-rotation).
- **<span class="verb post">POST</span> `/imu/calibrate/cancel`** — Cancel active calibration and stop robot rotation immediately.

```bash
curl -s -X POST $ROBOT/imu/calibrate
curl -s $ROBOT/imu/calibrate
```

---

### 15-Day Error &amp; Fault Logs

- **<span class="verb get">GET</span> `/logs?days=15&amp;severity=all&amp;limit=50&amp;page=1`** — Query persistent critical/warning logs (`logs`, `total`, `page`, `total_pages`, `has_more`, `retention_days`), including localization dislocation and sensor watchdogs.
- **<span class="verb delete">DELETE</span> `/logs`** / **<span class="verb post">POST</span> `/logs/clean`** — Clear all stored fault logs or prune records older than `older_than_days`.

```bash
curl -s "$ROBOT/logs?page=1&limit=25"
curl -s -X POST $ROBOT/logs/clean -H 'Content-Type: application/json' -d '{"older_than_days":7}'
```

---

### Fleet Cloning &amp; Backup

Export and clean-replace maps, waypoints, Dock Zone / keepout zones, road networks, missions, schedules, and motion speeds across robots (excluding per-robot IPs, hardware calibration, and logs):

- **<span class="verb get">GET</span> `/fleet/export`** — Download a SHA-256 verified `.zip` fleet bundle.
- **<span class="verb post">POST</span> `/fleet/import`** — Import raw `.zip` bytes or `{"zip_b64": "..."}` with atomic rollback on failure.
- **<span class="verb post">POST</span> `/fleet/master/start`**, **<span class="verb get">GET</span> `/fleet/master/status`**, **<span class="verb post">POST</span> `/fleet/master/stop`** — Start/monitor/stop a 10-minute 4-digit PIN Master cloning session.
- **<span class="verb post">POST</span> `/fleet/clone/apply`** — Pull bundle from an active Master (`{"code": "1234", "master_ip": "<optional>"}`).

```bash
curl -s $ROBOT/fleet/export -o navpro_fleet.zip
curl -s -X POST $ROBOT/fleet/master/start
```
