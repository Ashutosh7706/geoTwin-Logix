# Edge Telemetry, Autonomous Dispatch, RBAC and ULIP/FOIS Integration Spec

Status: **design specification for the GeoTwin-Logix concept**. The simulator in `index.html` demonstrates the *behaviour* described here. Items marked **[simulated]** are modelled in the sim; items marked **[proposed]** are design intent that the sim does not implement as a wire protocol.

---

## 1. Store-and-forward edge telemetry

### 1.1 Behaviour [simulated]

- Each truck carries an edge node that samples telemetry continuously.
- While the truck is inside the RF dead zone (deep benches), packets are **buffered locally**. The simulator generates one packet every 2 seconds and counts about 0.5 KB per packet.
- When the truck leaves the dead zone (pit exit ramp) or reaches the weighbridge / LoRaWAN checkpoint, the buffer is **burst-synced** to the central twin and cleared to `0 pk`.
- A truck must never show "link online" while it still holds buffered packets; the UI shows `SYNCING EDGE BUFFER` in that state.
- Conventional GPS (Baseline) has no buffer: packets generated in the dead zone are dropped and the twin sees the truck as "position lost".

### 1.2 Packet format [proposed]

Compact JSON shown for readability; production should use CBOR or protobuf over LoRaWAN / 5.8 GHz.

```json
{
  "v": 1,
  "node": "EDGE-T03",
  "seq": 48211,
  "ts": "2026-12-15T09:42:18Z",
  "pos": { "x": 231.4, "y": 254.9, "z_m": -43.8 },
  "kin": { "speed_kmh": 11.8, "heading_deg": 47.0, "grade_pct": 7.6 },
  "can": { "rpm": 1510, "load_pct": 58, "fuel_lph": 118, "payload_t": 100 },
  "state": "HAUL_LOADED",
  "dispatch": { "rule_id": "R-2041", "target": "HOPPER", "speed_adv_kmh": 11.5 },
  "flags": ["DEADZONE"],
  "sig": "base64(hmac-sha256(node_key, canonical_payload))"
}
```

| Field | Meaning |
|-------|---------|
| `seq` | Monotonic per-node counter; lets the twin detect gaps and replay order |
| `ts` | Edge timestamp (kept even when delivered late) |
| `pos` | Site coordinates and elevation |
| `kin` / `can` | Kinematics and CAN-bus summary |
| `state` | `QUEUE_SHOVEL`, `LOADING`, `HAUL_LOADED`, `QUEUE_WB`, `WEIGH`, `DUMP`, `RETURN_EMPTY`, `STUCK` |
| `dispatch` | Last accepted dispatch rule and speed advisory |
| `flags` | `DEADZONE`, `BUFFERED`, `OVERSPEED`, `GEOFENCE` and similar |
| `sig` | Integrity tag for tamper evidence |

A burst frame is an array of packets plus a batch header:

```json
{ "batch": "B-9f31", "node": "EDGE-T03", "count": 126, "first_seq": 48086, "last_seq": 48211, "packets": [ ] }
```

### 1.3 Buffer and sync rules [proposed]

- Ring buffer sized for at least 2 hours of dead-zone time; oldest low-priority samples are down-sampled first, safety events are never dropped.
- Sync trigger: link restored **or** weighbridge checkpoint reached.
- The central twin ACKs by `last_seq`; the edge deletes only acknowledged packets.
- Packets are idempotent by `(node, seq)` so retries are safe.

---

## 2. Dead-zone autonomous dispatch rules

While offline the edge node keeps operating on the **last-known dispatch rule set** pushed before the truck entered the dead zone. [simulated as "edge autonomous mode"]

| Rule | Behaviour [proposed] |
|------|----------------------|
| Cached assignment | Keep the assigned shovel and sink; do not wait for cloud confirmation |
| Speed advisory | Continue the DLP speed target; clamp to the physics-safe maximum for current grade and load |
| Queue handling | Follow local queue order using short-range peer beacons; never overtake in a single lane |
| Blockage / breakdown | If a cached `HOLD` or bypass rule exists, apply it; otherwise slow and hold in the nearest safe bay |
| Both shovels offline | Display and execute `HOLD AT SAFE BAY - SHOVELS OFFLINE` |
| Safety overrides | Geofence, overspeed and proximity alerts always run locally |
| On reconnect | Burst-sync telemetry, receive a fresh rule set, send an ACK for the new rules |

---

## 3. RBAC data-masking matrix

Three roles are implemented in the UI as a **security-by-design demonstration**. Masking happens in the presentation layer of the demo; a production system must enforce it server-side.

| Data element | Mine Manager | Contractor Fleet | Railway Siding |
|--------------|:-----------:|:----------------:|:--------------:|
| Idle queue %, cycle time, fleet telemetry | Yes | Yes | Yes |
| Diesel L/tonne and diesel cost | Yes | Yes | **Masked** |
| Contractor SLA billing | Yes | Yes | **Masked** |
| Demurrage (accrued / avoided) | Yes | **Masked** | Yes |
| Rakes dispatched, off-grade rakes | Yes | **Masked** | Yes |
| ULIP/FOIS feed, e-RR, rake wagon status | Yes | **Masked** | Yes |
| Grade blending (HG/LG ratio, live % Fe) | Yes | **Masked** | Yes |
| Cumulative cost chart | Diesel + demurrage | Diesel only | Demurrage only |
| Tamper-evident event log | Yes | Yes | Yes |

Event log entries carry a chained hash (FNV-based in the demo) to illustrate tamper evidence. [simulated] A production build should use SHA-256 hash chaining with signed checkpoints. [proposed]

---

## 4. ULIP / FOIS integration workflow

Only a **mock** feed is implemented. The real ULIP and FOIS APIs, authentication and schemas must be taken from the official provider documentation; the payload below is illustrative.

### 4.1 Workflow

```
 FOIS rake advisory ──► ULIP gateway ──► GeoTwin ingest
        │                                    │
        │  rake id, ETA, grade, load (t)     ▼
        │                          Hopper pre-staging plan
        │                          (start when ETA <= 60 min)
        │                                    │
        │                                    ▼
        │                          DLP-style dispatch raises hopper-bound trips,
        │                          picks HG/LG shovels to hold 62.0% Fe +/- 0.7
        │                                    │
        ▼                                    ▼
 Rake placed at siding ◄──────────── Wagons fill one by one (30 wagons, 2,000 t)
        │
        ▼
 30/30 loaded ─► e-RR generated ─► rake departs ─► hopper resets to 0 / 2000 t
        │
        └─► demurrage clock stays in the free window; next rake advisory arrives
```

### 4.2 Steps

1. **Ingest advisory:** rake id, ETA (minutes), required grade (`62.0% Fe +/- 0.7`), target load (2,000 t), siding and hopper id.
2. **Pre-stage:** from ETA <= 60 min the dispatcher raises the share of trucks sent to the hopper; if the hopper is full before the rake arrives, loaded trucks are diverted to HG/LG stockpiles.
3. **Blend control:** the tonnage-weighted hopper grade is computed live; shovel choice steers it into the band.
4. **Rake arrival:** the free-time clock starts at placement. Demurrage accrues only after the free time expires.
5. **Completion:** at 30/30 wagons (2,000 t) the `e-RR` is generated, the rake departs, the hopper resets and the next advisory is accepted.
6. **Audit:** every transition is written to the hash-chained event log.

### 4.3 Sample payload

See [`../data/sample_fois_payload.json`](../data/sample_fois_payload.json).
