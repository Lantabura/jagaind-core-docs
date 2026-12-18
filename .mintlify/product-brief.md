# JagaInd product brief

## Product

JagaInd is a local-first (on-premise) AI video analytics platform for existing CCTV cameras. It runs on an edge server at the customer site (schools, offices, factories, warehouses) without needing internet. Analytics modules observe video, alarm rules decide which observations become incidents, and operators acknowledge incidents with photo evidence.

Source of truth: the application repository `jagaind/core` (README.md, PRODUCT.md, CONTEXT.md, apps/web, apps/core).

## Audiences

- **Operator / petugas jaga**: watches the Pantau screen and acknowledges incidents. Not technical. Does not change configuration.
- **Admin / teknisi**: installs the server, adds cameras, installs modules, draws Tripwires and zones, writes alarm rules, manages users and notifications.
- Developer-level content is limited to what an admin needs to install and operate the server.

## Language

Indonesian, addressing the reader as "Anda". UI language is Indonesian.

## Verified feature set (application version 1.0.0 at time of writing)

- Login with username/password, sessions (7 days max, 12 hours idle), change own password
- Live video, debug, and identity-label streams close when the session is revoked (logout, disabled account, password reset); debug and identity-label streams also close when the permission required by the stream is removed
- Users and roles: built-in Admin/Operator/Viewer, custom roles from 20 permissions
- Device licensing: HTTP/HTTPS activation to Konsol Admin via `JAGAIND_CLOUD_API_URL` with 16-character activation codes and encrypted Edge Bearer Token storage (no MQTT credentials or TTS API keys on Edge), **Lisensi Perangkat** card on **Sistem** (`/system`), and optional full-screen license gate (`JAGAIND_LICENSE_LOCK_ENABLED`)
- Speaker IoT (`/speakers`): permanent hardware-code pairing, 1 speaker linked to one or many cameras (for example a supervisor-room speaker), optional spoken camera name per speaker with editable wording, sound rules for all linked cameras or specific cameras, inline sound-per-event wizard (`SpeakerSoundMatrix` & `SpeakerAlarmWizard`), global silent mode, speaker groups, custom AI TTS clip creation and audio file upload (`Koleksi Suara`), alarm history (`/speakers?tab=history`), camera info speaker summary, and alarm status on incident detail
- Cameras: RTSP (main + sub-stream) and test camera, analysis FPS 1–30, analysis resolution Standar/Tinggi, and quick enable/disable monitoring toggles in the camera list and camera detail page
- **Analitik** landing screen at `/` (`incident.read`) with cross-module overview (`Semua Kejadian`) and single-module drill-down (`Per Modul`), live camera/worker/queue status strip, automated `Insight Utama` cards, 5 KPIs including ack/handle response durations, live operational metric summaries, 24-hour local-timezone peak distribution & trend charts, per-module comparison, hotspots, and adaptive generic/PPE CSV & PDF exports; roles with only `camera.read` redirect automatically to **Pantau** (`/monitor`)
- **Pantau** screen (`/monitor`) with live WebRTC video, geometry overlay, live zone duration timer badge, incident queue, acknowledge, acknowledge all, critical alarm sound and Indonesian browser speech alert for `required_presence`
- Incident history with filters (including module/type and handling status), follow-up handling status/notes (`OPEN`, `IN_PROGRESS`, `RESOLVED`, `FALSE_POSITIVE`), weekly/monthly/custom recap statistics (`GET /api/v1/incidents/recap` with `tz`, severity, and event_type filters, plus CSV and PDF report export), and detail panel; evidence is a JPEG snapshot with geometry highlight plus a short MP4 clip when the camera stream supports it
- Module Hub (`Analitik` default tab for alert modules without custom primary tabs; `Rekapitulasi K3`, `Statistik`, `Laporan & Statistik`, or `Orang Terdaftar`/`Wajah Tak Dikenal` custom tabs kept first where present)
- Modules: Lintas Garis, Berdiam Terlalu Lama, Larangan Parkir, Area kehadiran wajib, Area drop off, Keselamatan Jalur Bahaya, Deteksi APD (K3), Penyusupan Zona, Akses Tanpa Izin (alerts plus in/out statistics), Deteksi Api & Asap, Kepadatan Berlebih, Penghitung Pengunjung (statistics), Penghitung Barang & Produksi (statistics with per-shift report), Perundungan Fisik (optional monitoring zones, two-tier preventive warning vs critical intervention escalation, and asynchronous Stage 2A pose sequence verification with built-in heuristic fallback plus optional `bullying_verifier` ONNX model), Deteksi Jatuh, Pengenalan Wajah
- Ignore Zones, debug mode
- Alarm rules: observation types, severity, cooldown per area, min confidence, active days and hours
- Notifications: Telegram (bot token set from Settings, stored in the database) and WhatsApp (unofficial WhatsApp Web protocol, QR or pairing code)
- Settings: health, notifications, sound, account; System page with CPU/RAM/GPU/disk
- Operational settings from the dashboard without a Core restart: evidence storage thresholds and retention, unknown-face retention, module limit per camera, notification queue max age, and WhatsApp rate limit/device name; deployment-bound values are shown read-only
- Install via Docker Compose (cpu or gpu profile)

## Known gaps (do not document as working)

- No per-severity or per-camera notification routing
- No audit log viewer in the dashboard
- No self-service password reset
- No release notes or changelog published yet
- Fall detection thresholds are not calibrated for every camera type and location yet; prolonged sitting can be read as a fall, and ceiling-mounted (top-down) cameras are not supported
