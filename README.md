# QR-Queue Lite

A token queue for a campus canteen that runs entirely on one ESP32. The board creates its own WiFi network, so it needs no internet, no cloud server and no app. Students get a token in the browser, staff call the next one, and every screen updates live.

Built for the BCSE308L Computer Networks and IoT Laboratory course at VIT Vellore, to put HTTP, WebSocket and MQTT to work together on one small device.

## How it works

```mermaid
flowchart LR
    S["Student phone<br>/get"] -- "HTTP: get a token" --> E
    P["Staff panel<br>/staff"] -- "HTTP: call next" --> E
    E["ESP32<br>web server + MQTT broker"] -- "WebSocket: current token" --> D["Display board<br>/display"]
    E -- "WebSocket" --> S
    E -- "WebSocket" --> P
```

1. A student opens `/get` and asks for a token. The ESP32 returns the token number and the position in the queue.
2. Staff press **Call next token**. The ESP32 publishes to the MQTT topic `canteen/line/next` on its own broker.
3. Its subscriber moves the counter forward and sends the new number to every connected page over WebSocket.

| Page | Address | Used by |
|---|---|---|
| Get a token | `http://192.168.4.1/get` | Students |
| Live display | `http://192.168.4.1/display` | TV or monitor |
| Staff panel | `http://192.168.4.1/staff` | Canteen staff |

## Measured performance

| Metric | Value |
|---|---|
| Staff click to display update | 50 to 150 ms |
| Token request to response | under 100 ms |
| Devices connected at once | 10 to 15 |
| WiFi range indoors | 30 to 50 m |
| RAM used | 45 KB of 327 KB |
| Program flash used | 1.08 MB of 1.31 MB |
| Average power | about 500 mW |

## What you need

- An ESP32-WROOM-32 development board, a USB data cable and a 5 V supply (about $11 to $18 in total)
- [Arduino IDE](https://www.arduino.cc/en/software) 2.2.1 or newer with the **esp32 by Espressif Systems** board package
- Libraries: **ESPAsyncWebServer** and **AsyncTCP** (both by ESP32Async), **ArduinoJson** 6.x and [PicoMQTT](https://github.com/mlesniew/PicoMQTT)
- The [SPIFFS upload plugin](https://github.com/espx-cz/arduino-spiffs-upload/releases), which copies the web pages to the board

## Setup

1. Clone the repository.

   ```bash
   git clone https://github.com/praventhegenius/QR-Queue-Lite.git
   ```

2. Install the libraries from **Sketch > Include Library > Manage Libraries**. If PicoMQTT is not listed, download it as a ZIP and use **Add .ZIP Library**.
3. Put the plugin's `.vsix` file in `~/.arduinoIDE/plugins/` (on Windows, `C:\Users\<you>\.arduinoIDE\plugins\`) and restart the IDE.
4. Open `QR_Queue_Lite_ESP32/QR_Queue_Lite_ESP32.ino`.
5. Under **Tools**, choose **ESP32 Dev Module**, your port, and the partition scheme **Default 4MB with spiffs**.
6. Close the Serial Monitor. Press Ctrl+Shift+P (Cmd+Shift+P on a Mac) and run **Upload SPIFFS to Pico/ESP8266/ESP32**. This uploads the `data` folder.
7. Click **Upload** to flash the sketch.
8. Open the Serial Monitor at 115200 baud. You should see `=== System Ready ===`.
9. Join the WiFi network `QR-Queue-Canteen` (default password `canteen123`) and open `http://192.168.4.1`.

To let students scan their way in, print a QR code that points to `http://192.168.4.1/get`. Change the network name and password at the top of the sketch before real use.

## API

| Request | What it does | Response |
|---|---|---|
| `POST /api/get_token` | Issues the next token | `token`, `current_token`, `position`, `timestamp` |
| `POST /api/next_token` | Calls the next token | `status`, `message`, `current_token` |
| `GET /api/status` | Reads the queue | `current_token`, `next_token`, `queue_length`, `timestamp` |

The WebSocket at `ws://192.168.4.1/ws` sends this whenever the queue moves, and once when a page connects:

```json
{ "type": "token_update", "current_token": 6, "next_token": 13, "timestamp": 123456789 }
```

`next_token` is the next token to be issued, not the next one to be called.

## Known limits

- **The staff panel has no login.** Anyone on the network can open `/staff` and move the queue.
- **The queue lives in memory.** Restarting the board sets it back to zero.
- The counter can go past the last issued token if staff keep pressing next on an empty queue.
- The **Reset Queue** button is a placeholder. To reset, restart the board.
- One board handles one counter.

The first two are the ones to fix before using this in a real canteen.

## Troubleshooting

| Problem | Try this |
|---|---|
| Board not detected | Use a USB cable that carries data, install the CP2102 or CH340 driver, or hold BOOT while connecting |
| SPIFFS upload fails | Close the Serial Monitor and check the partition scheme |
| `SPIFFS Mount Failed` or blank pages | Upload the `data` folder again, then restart the board |
| WiFi network not visible | Wait about 10 seconds after power-on. The ESP32 only uses 2.4 GHz |

## Files

```
QR_Queue_Lite_ESP32/
├── QR_Queue_Lite_ESP32.ino    # WiFi, web server, MQTT broker, queue logic
└── data/                      # pages stored on the board
    ├── get_token.html
    ├── display.html
    ├── staff.html
    └── style.css
```

## Contact

Pravenraam Shankar · [LinkedIn](https://www.linkedin.com/in/pravenraam/) · [dev.pravenraamshankar@gmail.com](mailto:dev.pravenraamshankar@gmail.com)

Found a bug? [Open an issue](https://github.com/praventhegenius/QR-Queue-Lite/issues).

## License

MIT, see [LICENSE](LICENSE).
