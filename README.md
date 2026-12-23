<div align="center">

# LANDrop

**Share files between laptops and phones on the same Wi-Fi. No cloud, no cables.**

![Python](https://img.shields.io/badge/Python-3-blue) ![Transfer](https://img.shields.io/badge/Transfer-TCP%20sockets-orange) ![Discovery](https://img.shields.io/badge/Discovery-UDP%20broadcast-green) ![License](https://img.shields.io/badge/License-MIT-lightgrey)

Computer Networks project (PBL), National University of Technology (NUTECH)

![Send screen](screenshot-send.png)

</div>

## Features

- **Automatic discovery:** nearby computers appear on a radar.
- **Accept or Decline:** by default, a transfer waits for the receiver.
- **Phone support:** phones use a web page, with nothing to install.
- **Integrity check:** transfers between computers are verified with SHA-256.
- **No overwriting:** a duplicate becomes `photo (1).jpg`.
- **History:** see what was sent and received.

## Screenshots

### Computer

| Incoming request | Transfer history |
| :---: | :---: |
| ![Accept or Decline](screenshot-accept.png) | ![History](screenshot-history.png) |

### Phone

| Choose a device | Accept files |
| :---: | :---: |
| <img src="screenshot-phone.png" width="300" alt="Phone radar"> | <img src="screenshot-phone-accept.png" width="300" alt="Phone popup"> |

## Getting started

1. Install [Python 3](https://www.python.org/downloads/) and tick **Add python.exe to PATH**.
2. Download this repository (**Code → Download ZIP**) and extract it.
3. Double-click `START_LANDROP.bat`, or run `py landrop.py`. The app opens at `http://localhost:8080`.
4. Allow Python through Windows Firewall on **Private networks**.

**Computer to computer:** run LANDrop on both, choose your files, then click the other device on the radar.

**Phone:** open `http://<laptop-IP>:8000` in the phone's browser.

If a computer does not appear, type its IP address in the box under the radar.

## How it works

| Step | Method |
| --- | --- |
| Discovery | Each computer broadcasts its name every 2 seconds over UDP |
| Offer | The sender sends file names and sizes over TCP |
| Decision | The receiver replies ACCEPT or DECLINE |
| Transfer | Files are sent in 64 KB chunks |
| Verification | A SHA-256 mismatch rejects the file |
| Concurrency | One thread per incoming connection |

| Port | Protocol | Use |
| --- | --- | --- |
| 5001 | TCP | File transfer |
| 5002 | UDP | Device discovery |
| 8080 | HTTP | Computer interface (this computer only) |
| 8000 | HTTP | Phone page |

## Project structure

| File | Purpose |
| --- | --- |
| `landrop.py` | Main program: discovery, transfer and local server |
| `ui/index.html` | Computer interface |
| `web_server.py` | Phone server |
| `web/index.html` | Phone interface |
| `fileshare_core.py` | Helper functions |
| `test_landrop.py` | Automated tests |
| `START_LANDROP.bat` | Windows launcher |

## Testing

```
py test_landrop.py
```

The tests cover accept, decline, checksum errors, unsafe file names and interface access rules.

## Limitations

- Transfers are not encrypted.
- The phone page has no password. Anyone on the same network can open it and download or delete files in `Downloads/LANDrop`. Use it only on a trusted network.

## Team

Shaban Faqar · Hashir Shahzad · Syed Ruidar Ali Shah · Muhammad Anus Manan Raja · Muhammad Azfar

## License

[MIT](LICENSE)
