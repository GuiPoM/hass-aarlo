# Arlo V3 Migration — Debug & Troubleshooting Notes

## Context

Arlo forced a V3 API migration on some accounts. In V3:
- Modes are managed at the **location** level, not the base station
- Custom modes (true customs + migrated V2 modes) have UUIDs or fixed keys (`armed`, `disarmed`)
- The base station no longer has its own mode management

## Fixes applied

### pyaarlo (merged in 0.8.0.20) — see https://github.com/twrecked/pyaarlo/pull/196
- `location.py`: parse `customModes.properties` from `/hmsweb/automation/v3`, mode setter via V3 PUT, case-insensitive fallback
- `base.py`: delegate mode changes to location in V3, handle `feedNotification` to update `MODE_KEY`
- `__init__.py`: call `location.update_modes()` at startup
- `constant.py`: new URL constants for V3 endpoints

### hass-aarlo (merged in v0.8.1.20) — see https://github.com/twrecked/hass-aarlo/pull/1139
- `alarm_control_panel.py`: pass mode name without lowercasing to preserve case for pyaarlo's case-insensitive lookup

## How to debug

### Enable debug logging
In HA Developer Tools → Actions:
```yaml
action: logger.set_level
data:
  pyaarlo: debug
  custom_components.aarlo: debug
```

### Key log markers
- `<=CM=>` — custom modes successfully parsed (e.g. `custom mode: <deviceId> <uuid><=CM=>Surveillance`)
- `<=M=>` — standard modes parsed (standby, armHome, armAway)
- `V3: delegating mode=` — base station delegating to location
- `feedNotification: activeMode=` — base station MODE_KEY being updated
- `failed to set mode` — PUT to activeMode endpoint failed

### Inspect the pyaarlo cache
```bash
docker exec homeassistant python3 -c "
import pickle
with open('/config/.aarlo/aarlo.pickle', 'rb') as f:
    d = pickle.load(f)
keys = [k for k in d.keys() if 'customModeUuid' in k or 'activeMode' in k]
for k in sorted(keys):
    print(k, '->', d[k])
"
```

### Check which pyaarlo version is loaded
```bash
docker exec homeassistant python3 -c "import pyaarlo; print(pyaarlo.__version__, pyaarlo.__file__)"
```

## Persistence gotchas

- **Do not patch `site-packages`** — not persistent across container restarts
- To force a fork: edit `manifest.json` requirement to `pyaarlo @ git+https://github.com/GuiPoM/pyaarlo@fix/v3-custom-modes`
- Once official version is released, update via HACS

## V3 API endpoints

| Purpose | Method | URL |
|---------|--------|-----|
| Get modes + custom modes | GET | `/hmsweb/automation/v3?locationId={locationId}&revisions=false` |
| Get active mode | GET | `/hmsweb/automation/v3/activeMode?locationId={locationId}` |
| Set active mode | PUT | `/hmsweb/automation/v3/activeMode?locationId={locationId}&revision={revision}` |

### PUT body examples
```json
// Standard mode
{"mode": "standby"}
{"mode": "armAway"}
{"mode": "armHome"}

// Custom mode (UUID)
{"mode": "custom", "custom": {"<deviceId>": "<uuid>"}}

// Migrated V2 mode (fixed key)
{"mode": "custom", "custom": {"<deviceId>": "armed"}}
{"mode": "custom", "custom": {"<deviceId>": "disarmed"}}
```
