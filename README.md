# Clock Sync

Set the time on Xiaomi Bluetooth clocks from your browser, and see the readings of clocks and thermometers: humidity, temperature, battery and, on some models, the stored hourly history with charts. No Xiaomi account, no app, nothing to install.

**Open it: <https://victorelec14.github.io/xiaomi-clock-sync/>**

![Clock Sync in light and dark mode: the clock's time, temperature, humidity and battery, the Sync time button and the history charts](docs/screenshot.png)

The page follows your system's light or dark mode. Use the sun or moon button at the top to change it. The readings in the picture are sample data.

## Why

Many of these clocks were bought in China and only work with the Mainland China server. The Xiaomi app no longer lets you change the server to use them, so it can't set their time any more.

The LYWSD02 has no buttons to set the time and no Wi-Fi. The only way left to update it is to talk to it directly over Bluetooth Low Energy (BLE), which is what this page does.

## How to use it

1. Open [the page](https://victorelec14.github.io/xiaomi-clock-sync/) in Chrome or Edge, on Android or Windows, with Bluetooth on.
2. Press **Find clocks** and pick yours from the list.
3. Check the time it shows, then press **Sync time**.

The page also shows the current temperature and humidity, and charts for the last 24 hours, 7 days, 30 days or everything the clock has stored. Long ranges take a while: the clock sends roughly 25 to 30 hours of history per second.

The time is not changed until you press **Sync time**. Reading the history only moves the clock's read position. Your readings stay in the browser and are not sent anywhere.

If your clock is not in the list:

- Move it closer and close the Mi Home app. A clock that is already connected to something else is not visible.
- Press **My clock is not listed** to see every nearby Bluetooth device. Some units don't broadcast their name.
- Replace the battery if it is low.

## Turn on Bluetooth in your browser

The page uses Web Bluetooth. Some browsers have it on, some have it off, and some don't have it at all.

| Browser                                      | Works?         | What to do                                                                                              |
| -------------------------------------------- | -------------- | ------------------------------------------------------------------------------------------------------- |
| Chrome, Edge (Windows, Mac)                  | Yes            | Nothing. If you blocked it before, see below                                                            |
| Chrome (Android)                             | Yes            | Allow the permission described below                                                                    |
| Brave                                        | Off by default | Turn it on in `brave://flags`                                                                           |
| Chrome, Edge (Linux)                         | Off by default | Turn it on in `chrome://flags` or `edge://flags`                                                        |
| Opera, Samsung Internet                      | Should work    | If the list does not open, use Chrome                                                                   |
| Firefox                                      | No             | Use another browser                                                                                     |
| Safari, and Chrome or Edge on iPhone or iPad | No             | Use Android or a computer. The Bluefy app adds Web Bluetooth to iPhone, but it has not been tested here |
| Browsers built into other apps               | No             | Open the page in Chrome or Edge                                                                         |

### Brave

1. Open `brave://flags`.
2. Search for "Bluetooth".
3. Set **Web Bluetooth API** to **Enabled**.
4. Press **Relaunch**.

### Chrome and Edge on Linux

1. Open `chrome://flags` or `edge://flags`.
2. Search for "Experimental Web Platform features".
3. Set it to **Enabled** and relaunch.

### Chrome and Edge, if Bluetooth was blocked

1. Open the browser settings and search for "Site settings" (Chrome) or "Site permissions" (Edge).
2. Open **Bluetooth devices**.
3. Choose the option that lets sites ask to connect, and remove this page from the blocked list if it is there.

### Android

1. Turn Bluetooth on.
2. Open the Android settings, then **Apps**, your browser, **Permissions**.
3. Allow **Nearby devices** on Android 12 or later. On Android 11 or earlier, allow **Location** and turn location on.

Menu names can vary with the phone and the browser version.

### Windows

Check that Bluetooth is on in **Settings > Bluetooth & devices**. You don't need to pair the clock there.

## Supported models

| Model                                                                                                              | Read time | Sync time | Battery | Temperature, humidity and history | Status                                                                                      |
| ------------------------------------------------------------------------------------------------------------------ | --------- | --------- | ------- | --------------------------------- | ------------------------------------------------------------------------------------------- |
| Xiaomi LYWSD02                                                                                                     | Yes       | Yes       | Yes     | Yes                               | Works with two real clocks on Windows, firmware `1.1.2_0097` (hardware `F2_WF` and `F2_LN`) |
| Xiaomi LYWSD02MMC                                                                                                  | Yes       | Yes       | Yes     | Yes                               | Not tested on hardware here. Same protocol as the LYWSD02                                   |
| Miaomiaoce MHO-C303                                                                                                | Yes       | Yes       | Yes     | Yes                               | Not tested on hardware. Same protocol as the LYWSD02                                        |
| Round Mijia thermometer (LYWSDCGQ, shown as `MJ_HT_V1`)                                                            | No clock  | No clock  | Yes     | Current readings only             | Protocol checked with a real one on Windows, firmware `00.00.68` (hardware `2.00`)          |
| Qingping BT Clock Lite (CGC1)                                                                                      | No        | Yes       | No      | No                                | Not tested on hardware                                                                      |
| Devices already running [PVVX firmware](https://github.com/pvvx/ATC_MiThermometer), such as LYWSD03MMC or MHO-C401 | Yes       | Yes       | No      | No                                | Not tested on hardware. No PIN support                                                      |

On the LYWSD02, LYWSD02MMC and MHO-C303 you can also switch the clock's display between °C and °F.

On the LYWSD02MMC there are two more settings: 12-hour or 24-hour time, and the comfort range used for the face on the display. They come from published protocols and have not been tested on a real LYWSD02MMC. The original LYWSD02 doesn't support them, so the page doesn't show them for it.

Android has not been tested yet. The models marked "not tested on hardware" follow published protocols and were only checked with simulated clocks.

### LYWSD02 or LYWSD02MMC?

They look the same and this page treats them the same. The LYWSD02MMC is a different hardware version: it encrypts the readings it broadcasts and can show the time in 12-hour format.

To tell them apart, look at the label, or at the product ID in the Xiaomi data they broadcast (service data `0xFE95`, bytes 2 and 3, little endian): `0x045B` is the LYWSD02 and `0x2542` is the LYWSD02MMC. The Bluetooth name is not reliable.

### Not supported

- **LYWSD03MMC with the original firmware**: it doesn't show a clock.
- **Qingping CGD1 alarm clock**: it needs a pairing token before it accepts commands. Try the Qingping+ app.

## Technical details

The page is a single `index.html` with no dependencies. It uses the [Web Bluetooth API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API), connects, picks the protocol from the services the device offers, and disconnects when done.

All integers are little endian.

The page also reads the standard Device Information service (`0x180A`) and shows, in a **Device info** box on each card, what the device reports about itself: name, manufacturer, model, hardware and firmware.

### LYWSD02, LYWSD02MMC, MHO-C303

No pairing or authentication is needed.

|                                         | UUID                                   |
| --------------------------------------- | -------------------------------------- |
| Service                                 | `ebe0ccb0-7a0a-4b0c-8a1a-6ff2997da3a6` |
| Time (read, write)                      | `ebe0ccb7-7a0a-4b0c-8a1a-6ff2997da3a6` |
| Battery (read)                          | `ebe0ccc4-7a0a-4b0c-8a1a-6ff2997da3a6` |
| Temperature and humidity (notify)       | `ebe0ccc1-7a0a-4b0c-8a1a-6ff2997da3a6` |
| Display unit (read, write)              | `ebe0ccbe-7a0a-4b0c-8a1a-6ff2997da3a6` |
| Comfort range, LYWSD02MMC (read, write) | `ebe0ccd7-7a0a-4b0c-8a1a-6ff2997da3a6` |
| History: newest index and count (read)  | `ebe0ccb9-7a0a-4b0c-8a1a-6ff2997da3a6` |
| History: first index to send (write)    | `ebe0ccba-7a0a-4b0c-8a1a-6ff2997da3a6` |
| History: records (notify)               | `ebe0ccbc-7a0a-4b0c-8a1a-6ff2997da3a6` |

Time is written as 5 bytes:

| Bytes | Type   | Meaning                    |
| ----- | ------ | -------------------------- |
| 0–3   | uint32 | Unix time in seconds (UTC) |
| 4     | int8   | UTC offset in whole hours  |

Example: `f4 8d 32 6b 01` is 2026-12-28 17:27:32 at UTC+1.

- Some firmware returns 7 bytes when read. Only the first 5 matter, and writes must be exactly 5 bytes.
- For time zones that are not a whole hour, the remaining minutes are added to the timestamp.
- Battery is one byte, in percent.
- Temperature and humidity arrive as int16 (°C × 100) and uint8 (%). Example: `de 08 3a` is 22.70 °C and 58 %.
- The display unit is `01` for °F. For °C, the LYWSD02 uses `FF` and the newer models use `00`.
- 12-hour format, LYWSD02MMC only: write 7 bytes to the time characteristic, `00 00 00 00 00 00 AA` for 12-hour or all zeros for 24-hour. The LYWSD02 rejects that length.
- The comfort range is 6 bytes: highest and lowest temperature as int16 (°C × 100), then highest and lowest humidity as uint8 (%). Example: `8c 0a 6c 07 55 14` is 19–27 °C and 20–85 %.

To read the history, write the first index you want as uint32, then subscribe to the records. The clock keeps one per hour, 14 bytes each:

| Bytes | Type   | Meaning                                     |
| ----- | ------ | ------------------------------------------- |
| 0–3   | uint32 | Record index                                |
| 4–7   | uint32 | Start of the hour, Unix time from the clock |
| 8–9   | int16  | Highest temperature, °C × 100               |
| 10    | uint8  | Highest humidity, %                         |
| 11–12 | int16  | Lowest temperature, °C × 100                |
| 13    | uint8  | Lowest humidity, %                          |

Some clocks often store 130 °C and 99 % as the maximum. That happened in 112 of 168 hours on the one tested. The page drops that maximum and keeps the minimum.

### Qingping BT Clock Lite (CGC1)

Service `22210000-554a-4546-5542-46534450464d`, characteristic `0x0001`. Write `05 09` followed by the local time in seconds as uint32. The time can't be read back, so check the display.

### Round Mijia thermometer (LYWSDCGQ)

Service `226c0000-6476-4566-7562-66734470666d`, characteristic `226caa55-6476-4566-7562-66734470666d`. Subscribe to receive the readings as text, such as `T=18.0 H=68.2`. The battery is in the standard service `0x180F`, characteristic `0x2A19`. At 0 % it may keep working for a while, but the battery is about to run out. It has no clock and no known way to read a history.

The other characteristic, `226cbb55-6476-4566-7562-66734470666d`, takes debug commands that start with `43 47`, such as restart (`43 47 00 06`). The one tested echoes back any `43 47 00 XX` command, even `FF`, so a reply doesn't mean that the command exists. Of `00` to `18` (restart not sent), only `01` added a byte, and none returned stored data. The page doesn't use this characteristic.

### PVVX firmware

Service `0x1F10`, characteristic `0x1F1F`. Write `23` followed by the local time in seconds as uint32. Writing `23` alone returns the current time as a notification.

## Limitations

- **Daylight saving time is not automatic.** The clocks store a fixed time, so set them again when the clocks change.
- **History dates come from the clock.** Hours saved while its time was wrong keep the wrong date, even after you set it.
- On a computer, open the page over `https` or straight from the local `index.html` file. On Android, use an `https` address (the published link): Chrome there does not allow Bluetooth from a local file. Plain `http`, other than `localhost`, is blocked.

## Run it locally

On a computer, just download `index.html` and open it in Chrome or Edge. A local file (`file://`) is a secure context, so Bluetooth works without any server.

If you prefer to serve it over `localhost` (for example to open it from a phone on the same network), any static server works, such as `python -m http.server 8765 --bind 127.0.0.1`.

## Credits

Protocol details come from these projects:

- [h4/lywsd02](https://github.com/h4/lywsd02)
- [koenvervloesem/bluetooth-clocks](https://github.com/koenvervloesem/bluetooth-clocks)
- [Emanuel4100/lywsd02mmc-ctl](https://github.com/Emanuel4100/lywsd02mmc-ctl)
- [giedriuslt/mho-c303-clock-sync](https://github.com/giedriuslt/mho-c303-clock-sync)
- [drslid/LYWSD02_BLE_Dashboard](https://github.com/drslid/LYWSD02_BLE_Dashboard)
- [kkqq9320/ha-xiaomi-clock-time-fixer](https://github.com/kkqq9320/ha-xiaomi-clock-time-fixer)
- [nphil/ha-lywsd02](https://github.com/nphil/ha-lywsd02)
- [wiecosystem/Bluetooth](https://github.com/wiecosystem/Bluetooth)

Not affiliated with Xiaomi, Miaomiaoce or Qingping.
