# LANDrop - peer-to-peer LAN file sharing (Computer Networks PBL)

Like LocalSend: every computer runs the SAME program and can both SEND and RECEIVE.

## Run (Windows)
1. Install Python 3 (tick "Add python.exe to PATH").
2. Double-click `START_LANDROP.bat` (or run `py landrop.py`). The app opens at http://localhost:8080
3. Allow Python through Windows Firewall on **Private networks** (needs TCP 5001, UDP 5002, TCP 8000).
4. Do the same on the other laptop (same Wi-Fi). Each laptop appears in the other's **Send** tab.
- Send: choose files -> choose device -> the receiver taps Accept.
- Receive: files are saved in `Downloads\LANDrop`. Turn "Ask before accepting" off to auto-receive.
- Device not listed (Wi-Fi blocks broadcast)? Type its IP in "Add device".
- Phones: open `http://<laptop-IP>:8000` in the phone browser (send/receive through the browser page).

## How it works (viva notes)
| Step | Protocol | Where in code |
|---|---|---|
| Discovery: every 2 s each node broadcasts its name and TCP port | UDP broadcast, port 5002 | `_announce_loop`, `_discover_loop` |
| Each node listens for senders | TCP socket `bind` + `listen` + `accept`, port 5001 | `Node.start`, `_accept_loop` |
| One thread per sender | `threading.Thread` | `_accept_loop` |
| OFFER (names, sizes) -> receiver decides -> ACCEPT or DECLINE | JSON line over TCP | `_receive`, `_send_worker` |
| Each file: header, raw bytes in 64 KB chunks, SHA-256 trailer | TCP stream (size sent first because TCP has no message boundaries) | `_receive`, `_send_worker` |
| Corrupted file rejected, partial `.part` file deleted | SHA-256 compare | `_receive` |
| Safe names (`../` removed), no overwrite (`photo (1).jpg`) | | `safe_name`, `unique_path` |
| Front end is HTML/CSS/JS in `ui/index.html`, served on 127.0.0.1 only; POST needs a custom header and Host check (blocks other websites from controlling the app) | HTTP | `make_ui_handler` |

## Files
- `landrop.py` main program (backend) · `ui/index.html` front end
- `web_server.py` + `web/index.html` phone page (browser based)
- `fileshare_core.py` helpers (and the older raw-TCP client/server) · `app.py` older Tkinter version
- `test_landrop.py` automatic test: two nodes, accept/decline, checksum, traversal, UI security
