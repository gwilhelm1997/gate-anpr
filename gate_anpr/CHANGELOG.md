# Changelog


## 2.8.6

- No-plate reads and near misses (low confidence, insufficient frames, inconsistent) are deleted after 2 days; everything else keeps the normal retention.

## 2.8.5

- History entries can be deleted by reason (POST api/events/delete), with their images.

## 2.8.4

- After a motion-only read finds no plate, motion alone is ignored for 30 s (wind-blown foliage at night caused a read every 6 s). The vehicle sensor always reads.
- A re-read started by motion is no longer logged as a vehicle read when it finds nothing.

## 2.8.3

- On approved-list lanes a single read at 95% or higher now opens the gate (allow-all lanes still need 99%).

## 2.8.2

- A single read at 99% or higher with no other plate in view now opens the gate, instead of waiting for a second frame that often never came.
## 2.8.1

- The keyframe is handed out as soon as it is decoded, before the stream catches up to the newest frame.

## 2.8.0

- Video stream stays connected (cameras with a stream only; battery cameras still use snapshots). While idle it only keeps the packets since the last keyframe, undecoded, so it costs almost no CPU; a read gets a current frame at once instead of waiting about 2 s to reconnect.
- Only the frames that are actually read are converted, and a video frame is cut to the detection area before it goes to the recognition process.
- Character vote: frames that each doubt a different character (NBR594 / NBR591 / VBR594) are combined. Every character still needs the minimum confidence in the required number of frames and must not be contradicted, so no character is ever guessed.
- After an opening, the same plate at the same gate is ignored for 30 s (no repeat pulses or log entries); other cars still open at once.
- Per-lane reading time limit (2-15 s), so a slow battery camera gives up and is ready again sooner.

## 2.7.2

- "Camera + detection area" opens the gate editor on the camera picture, ready to drag the area and save.

## 2.7.1

- The detection-area picture is downscaled like the other camera previews, so it loads through remote access.
- Server errors show as a short message instead of a full HTML page.

## 2.7.0

- The direction check is removed on every gate: plates are read whichever way the vehicle moves. The passing-vehicle, width, confidence and matching-frame checks stay.
- The gate editor can show a camera picture and let you drag the detection area on it; the region fields fill in automatically.

## 2.6.0

- Approved registrations open whichever way the vehicle is moving; the direction check now applies only to Allow all vehicles gates. Plate width, confidence, matching frames and the passing-vehicle check are unchanged.

## 2.5.0

- Faster opening: each lane can name a camera motion sensor. Reading starts on motion, which the camera reports 1-6 s before its AI vehicle detection; the video stream also connects earlier. The same plate, confidence and direction rules decide, and motion with no plate read is not logged.
- A vehicle detected while an unsuccessful read is still running gets a fresh read instead of being ignored.
- Events record when each frame was taken and when the OPEN command was sent (seconds after the trigger).

## 2.4.3

- Opening cooldown can be 0 to 900 s in 1 s steps (was 10 s minimum).

## 2.4.2

- Matching frames required can be 1, for slow battery cameras that only deliver one useful frame (direction cannot be checked then).

## 2.4.1

- Housekeeping also deletes snapshot files no event refers to and anything older than the retention period, and compacts the database.

## 2.4.0

- Exclusion zones per gate: rectangles (e.g. parking spots, the road) where plates are always ignored;
  drawn in red on the gate's "Show camera + region" snapshot.
- Parked-vehicle filter: a plate seen at the same spot and size at least N minutes earlier
  (default 2, per gate) is treated as parked and ignored. A parked car can no longer open the gate,
  nor hide an arriving vehicle. Ignored plates are listed in each event's details.

## 2.3.0

- Video stream is now on demand: it connects only when a vehicle is detected (snapshots start at the
  same moment; the stream takes over as soon as frames flow) and disconnects 30 s after the last
  vehicle. No traffic or decoding while no vehicle is present.

## 2.2.1

- Dashboard: "All gates" overview tab with every gate's live camera, switches and last result.

## 2.2.0

- Live video recognition: give a gate its camera's RTSP stream and frames come straight from the
  video (no ~1.2 s snapshot per frame). While idle only keyframes are decoded, so CPU stays low; on a
  vehicle trigger full decoding starts at the next keyframe. Falls back to snapshots automatically
  if the stream is down. The stream address (with its password) is never shown again or logged.

## 2.1.0

- Faster decisions: camera snapshots are fetched in parallel and overlap with recognition instead of
  waiting for each other (new option "Parallel snapshots", default 2; frame interval now 0.4 s).

## 2.0.3

- Gate editor: built-in entity search list (works in the Home Assistant app and on phones). Every typed word is matched against name and entity ID; likely entities are listed first.

## 2.0.2

- Gate OPEN control search no longer offers CLOSE, STOP or toggle inputs, or Gate ANPR's own switches.

## 2.0.1

- Gate editor: entity fields are searchable (type any part of the name or entity ID).

## 2.0.0

- Multiple gates: add any number of gates (lanes) in the Gate ANPR panel, each with its own camera,
  vehicle sensor, gate OPEN control, optional position sensor, direction (vehicles approach towards or
  away from the camera), detection region, rules, Recognition and Automatic opening switches.
- Per-gate access mode: "Approved vehicles only" or "Allow all vehicles" (still needs a consistent,
  approaching plate read; every opening is logged).
- Approved registrations apply to all gates, or only to the gates you tick.
- One Home Assistant device and dashboard view per gate. Gates sharing a gate controller share its cooldown.
- The existing single-gate setup is migrated to the first gate, "Outside gate". Its entity IDs change to
  `..._gate_anpr_outside_gate_...`. The dashboard is rebuilt unless you edited it.
- Reason `departing` is now `wrong_direction`.

## 0.1.1

- "+ Approve" button on every plate in the access history: add passing vehicles to the approved list in one click.

## 0.1.0

- First release: FastALPR recognition in an isolated low-priority process, multi-frame consensus,
  approach check, detection region, exact NZ registration matching, explicit OPEN command with
  cooldown and confirmation, MQTT entities, auto-created dashboard, Ingress panel, log-only default.
