# Smart Triggers

## Overview

Automated actions triggered by device signals and geofencing to reduce manual input and enhance the group coordination experience.

## Trigger Types

### Bluetooth Car Connection
- When the user connects to their car's Bluetooth, automatically send an "on my way" status to the group.

### Geofence: Leaving Home
- When the user leaves their home geofence, send "on my way" or "left home" to the group.

### Geofence: Arriving at Event
- When the user enters the event venue geofence, send "arriving" to the group.

### Geofence: Arriving Home
- When the user enters their home geofence after an event, send "arrived home safe" to the group.

### Movement Detection
- Detect movement patterns to infer departure and trigger relevant notifications.

## Configuration

- All smart triggers are **opt-in** and individually configurable.
- Users can:
  - Enable/disable each trigger type.
  - Set which groups receive automated messages.
  - Define custom geofence locations (home, work, etc.).
  - Choose which Bluetooth devices activate triggers.

## Privacy

- Location data used for triggers is processed locally when possible.
- Users have full control over what is shared and with whom.
- Clear disclosure of what data is collected and how it is used.
