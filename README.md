<div align="center">

# ⌨️ K617 Family Keyboard Remapper

**Remap every key — including `Fn` — on Redragon K617 and other BYK916 / SH68F90A 60% keyboards.**
No firmware flashing. Edit the vendor's `cfg.ini` by hand, or use the built-in web editor.

[![Live tool](https://img.shields.io/badge/Live%20tool-remapper.fxcore.me-50ba51?style=for-the-badge&logo=googlechrome&logoColor=white)](https://remapper.fxcore.me)

[![License: MIT](https://img.shields.io/github/license/Eric1797/K617-family-keyboard-remapper?style=flat-square&color=blue)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/Eric1797/K617-family-keyboard-remapper?style=flat-square)](https://github.com/Eric1797/K617-family-keyboard-remapper/commits/main)
[![Stars](https://img.shields.io/github/stars/Eric1797/K617-family-keyboard-remapper?style=flat-square&logo=github)](https://github.com/Eric1797/K617-family-keyboard-remapper/stargazers)
[![Issues](https://img.shields.io/github/issues/Eric1797/K617-family-keyboard-remapper?style=flat-square)](https://github.com/Eric1797/K617-family-keyboard-remapper/issues)
![Web tool](https://img.shields.io/badge/web%20tool-single%20HTML%20file-orange?style=flat-square&logo=html5&logoColor=white)
![No install](https://img.shields.io/badge/install-none-success?style=flat-square)
![MCU](https://img.shields.io/badge/MCU-BYK916%20%2F%20SH68F90A-informational?style=flat-square)
![Tested](https://img.shields.io/badge/tested%20on-Redragon%20K617%20Fizz-red?style=flat-square)

[Live tool](https://remapper.fxcore.me) · [Features](#-features) · [Quick start](#-quick-start) · [Compatible keyboards](#-compatible-keyboards) · [Manual method](#%EF%B8%8F-manual-method-edit-cfgini) · [Known issues](#%EF%B8%8F-known-issues) · [Hex codes](#-key-hex-codes)

<img src="docs/screenshot-dark.png" alt="Web remapper, dark theme" width="860">

</div>

---

## ✨ Features

- 🎹 **Remap any key** on both layers: the **main layer** and the **`Fn` layer**
- 🔁 **Move `Fn` anywhere** (e.g. `CapsLock` → `Fn`) and add or change `Fn`-layer shortcuts
- 🖱️ **Visual 61-key editor**: click a key, pick an action, done. Every key shows its `Kxx` number
- 🎨 **Colour-coded layers**: orange = main-layer remap, green = `Fn`-layer remap
- 📚 **Presets** for letters, numbers, media/volume, arrows and navigation, system keys, modifiers and F-keys, or type a **custom hex code**
- ↶ **Undo / redo**, per-key **clear**, and a console log of every change
- 📂 **Load** your own `cfg.ini`, or a ready-made mod file like [`k617_mods.txt`](k617_mods.txt)
- 💾 **Compile & download** a patched `cfg.ini` in one click
- 🔒 **Runs in your browser**: the page makes no upload requests, so your config stays on your machine
- 🌗 **Light and dark theme**
- 📖 Full hex-code reference and a hand-editing guide for everything the UI doesn't cover

<div align="center">
<img src="docs/screenshot-light.png" alt="Web remapper, light theme" width="860">
</div>

## 🚀 Quick start

> [!IMPORTANT]
> **Back up your stock `cfg.ini` first.** It lives in the install folder of your keyboard's OEM software.

1. Open **<https://remapper.fxcore.me>** (or open [`Index.html`](Index.html) locally; no server needed).
2. Click **LOAD FILE** and choose your `cfg.ini`. Optionally load a preset such as [`k617_mods.txt`](k617_mods.txt).
3. Click a key, choose the **target layer** (`Fn` or main), pick a preset or enter a hex code, then **Apply Key**.
4. Click **COMPILE & DOWNLOAD** and replace the `cfg.ini` in the OEM software's folder with the result.
5. Open the OEM software and press **RESTORE**. This is what writes the mapping to the keyboard.

> [!NOTE]
> The OEM software's **APPLY** button does *not* apply `cfg.ini` changes. Use **RESTORE**.

## ⌨️ Compatible keyboards

| Keyboard | Status |
|---|---|
| Redragon K617 Fizz (BYK916 MCU) | ✅ Tested by the author |
| Eyooso Z-11 (K617 clone) | ✅ Same board; `cfg.ini` and software are interchangeable |
| HK Gaming GK61 (optical) | 🟢 Same `cfg.ini` structure (media / volume codes were taken from it) |
| Cosmic Byte Themis | 🟢 Same `cfg.ini` structure |
| Other GK6X / SK6X boards with the same OEM software | 🟡 Probably. Modify, try and test |
| Boards with a different firmware (e.g. Redragon K630) | ❌ Not compatible with this method |

**How to check yours:** open the keyboard software's install folder. If it has a `cfg.ini` with `[FN]` and `[KEY]` sections of `K1=…` to `K61=…` entries (see below), this method should work.

Most of these boards use the **BYK916 / SH68F90A** MCU and ship near-identical OEM software with a different skin. For deeper changes, look at [SMK](https://github.com/carlossless/smk), which flashes custom firmware to BYK916 / BYK901 / SH68F90A boards. Back up the MCU flash first with [sinowealth-kb-tool](https://github.com/carlossless/sinowealth-kb-tool).

## 🗺️ Key map

Each physical key has a number `Kxx`. That number is what you remap in `cfg.ini`.

<div align="center">
<img src="docs/k-map.png" alt="60% keyboard K-map" width="760">
</div>

## 🛠️ Manual method: edit `cfg.ini`

To remap a key you need three things:

1. The key's number `Kxx` (from the map above).
2. The hex code of the action you want (from the [hex reference](#-key-hex-codes)).
3. The `cfg.ini` from the OEM software's install folder. **Make a backup.**

<details>
<summary><b>cfg.ini structure</b></summary>

```ini
[OPT]   ; vendor settings: name, model, firmware, RGB modes... DO NOT MODIFY.
        ; Not cross-compatible between vendors (Eyooso Z-11 and Redragon K617 are).
        ; When building a cfg.ini, always keep the stock [OPT] block.

[FN]                    ; Fn layer
;Esc                    ; comment lines are only labels, they do not affect mapping
K1=0x02,0xC0,0x00       ; {K number}={hex code}
K2=0x02,0x70,0x00       ; keep entries in order: K1, K2, K3 ... K61
...                     ; add or change as many Fn keys as you like

[KEY]                   ; main layer
;Esc
K1=13,14,37,42, 0x02,0x1B,0x00,1,21
;1
K2=49,14,73,42, 0x02,0x31,0x00,7,22
```

In `[KEY]`, only change the **middle hex code**. The four numbers before it and the two after it are vendor/model specific, so leave them alone. Your keyboard already has them for all 61 keys.

</details>

<details>
<summary><b>Example: make CapsLock the Fn key</b></summary>

`CapsLock` is `K29`. The hex code for `Fn` is `0x02,0xFA,0x00`. In the `[KEY]` section:

```ini
;CAPSLOCK_FN
K29=0x02,0xFA,0x00
```

Save, then press **RESTORE** in the OEM software.

</details>

<details>
<summary><b>Which keyboards were checked</b></summary>

Software reviewed so far:

1. Redragon Fizz K617: personally tested, PCB has a `BYK916` MCU
2. Eyooso Z-11: K617 clone, same board, cross-compatible `cfg.ini` and software
3. HK Gaming GK61: same `cfg.ini` structure; media and volume hex codes were imported from its config
4. Cosmic Byte Themis: probably a generic clone board with modified software

All use the same `cfg.ini` structure and mapping format, so the method should work on any GK6X / SK6X keyboard. The only way to find out is to try.

</details>

## ⚠️ Known issues

**`Fn` remapping exception.** You can map `Fn` to any key, but that key must have **no entry in the `[FN]` layer**. If it does, the keyboard cannot switch to `Fn` (see [octenite/redragonKB-remap#3](https://github.com/octenite/redragonKB-remap/issues/3)). Remove its `Fn`-layer mapping.

**Some keys not working.** On the Redragon K617 the `App` key (`K60`) can be dead because of buggy mapping numbers in an older `cfg.ini`. Using the latest OEM software fixed it. The change:

```diff
 ;App
-K60=468,160,501,188, 0x02,0x5D,0x00,65,115
+K60=468,160,501,188, 0x02,0x5D,0x00,77,117
```

**Something went wrong?** A bad or conflicting `cfg.ini` can leave keys with no output. Put the stock `cfg.ini` back and press **RESTORE**. No backup? Reinstall the OEM software; it ships with the stock file. You can also reset the keyboard with its reset combo (`Fn` + `Esc` on the Redragon K617).

## 🔢 Key hex codes

These are close to the Win32 [Virtual-Key Codes](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes). Format: `{action}={hex code}`.

<details>
<summary><b>Show the full table</b></summary>

```text
>0x02 PREFIX HID FUNCTIONS

>0x10------

shift=0x02,0x10,0x00

CTRL=0x02,0x11,0x00

ALT=0x02,0x12,0x00

PAUSE/BREAK=0x02,0x13,0x00

CapsLock=0x02,0x14,0x00

Esc=0x02,0x1B,0x00

>0x20------

Space=0x02,0x20,0x00

PGUP=0x02,0x21,0x00

PGDN=0x02,0x22,0x00

END=0x02,0x23,0x00

HOME=0x02,0x24,0x00

LEFT ARROW=0x02,0x25,0x00

UP ARROW=0x02,0x26,0x00

RIGHT ARROW=0x02,0x27,0x00

DOWN ARROW=0x02,0x28,0x00

PRINTSCREEN=0x02,0x2C,0x00

INSERT=0x02,0x2D,0x00

DELETE=0x02,0x2E,0x00

>0x30------

0=0x02,0x30,0x00

1=0x02,0x31,0x00

2=0x02,0x32,0x00

3=0x02,0x33,0x00

4=0x02,0x34,0x00

5=0x02,0x35,0x00

6=0x02,0x36,0x00

7=0x02,0x37,0x00

8=0x02,0x38,0x00

9=0x02,0x39,0x00

>0x40------

A=0x02,0x41,0x00

B=0x02,0x42,0x00

C=0x02,0x43,0x00

D=0x02,0x44,0x00

E=0x02,0x45,0x00

F=0x02,0x46,0x00

G=0x02,0x47,0x00

H=0x02,0x48,0x00

I=0x02,0x49,0x00

J=0x02,0x4A,0x00

K=0x02,0x4B,0x00

L=0x02,0x4C,0x00

M=0x02,0x4D,0x00

N=0x02,0x4E,0x00

O=0x02,0x4F,0x00

>0x50------

P=0x02,0x50,0x00

Q=0x02,0x51,0x00

R=0x02,0x52,0x00

S=0x02,0x53,0x00

T=0x02,0x54,0x00

U=0x02,0x55,0x00

V=0x02,0x56,0x00

W=0x02,0x57,0x00

X=0x02,0x58,0x00

Y=0x02,0x59,0x00

Z=0x02,0x5A,0x00

LWin=0x02,0x5B,0x00

WIN=0x02,0x5C,0x00

MENU/APP KEY=0x02,0x5D,0x00

>0x60-------

NUM 0 =0x02,0x60,0x00

NUM 1 =0x02,0x61,0x00

NUM 2 =0x02,0x62,0x00

NUM 3 =0x02,0x63,0x00

NUM 4 =0x02,0x64,0x00

NUM 5 =0x02,0x65,0x00

NUM 6 =0x02,0x66,0x00

NUM 7 =0x02,0x67,0x00

NUM 8 =0x02,0x68,0x00

NUM 9 =0x02,0x69,0x00

NUM * =0x02,0x6A,0x00

NUM + =0x02,0x6B,0x00

NUM - =0x02,0x6D,0x00

NUM . =0x02,0x6E,0x00

NUM / =0x02,0x6F,0x00

>0x70------

F1=0x02,0x70,0x00

F2=0x02,0x71,0x00

F3=0x02,0x72,0x00

F4=0x02,0x73,0x00

F5=0x02,0x74,0x00

F6=0x02,0x75,0x00

F7=0x02,0x76,0x00

F8=0x02,0x77,0x00

F9=0x02,0x78,0x00

F0=0x02,0x79,0x00

F11=0x02,0x7A,0x00

F12=0x02,0x7B,0x00

>0x80------

BACKSPACE=0x02,0x8,0x00 / 0x02,0x08,0x00

>0x90------

NUMLOCK = 0x90

SCROLL LOCK =0x91

TAB=0x02,0x9,0x00 / 0x02,0x09,0x00

>0xA0------

LSHIFT = 0x02,0xA0,0x00

RSHIFT = 0x02,0xA1,0x00

RCTRL = 0x02,0xA3,0x00

LCTRL = 0x02,0xA2,0x00

LALT = 0x02,0xA4,0x00

RALT = 0x02,0xA5,0x00

>0xB0------

; = 0x02,0xBA,0x00

= = 0x02,0xBB,0x00

, = 0x02,0xBC,0x00

-= 0x02,0xBD,0x00

. = 0x02,0xBE,0x00

/ = 0x02,0xBF,0x00

>0xC0------

` = 0x02,0xC0,0x00

>0xD0------

ENTER = 0x02,0xD,0x00 / 0x02,0x0D,0x00

[ = 0x02,0xDB,0x00

] = 0x02,0xDD,0x00

\ = 0x02,0xDC,0x00

' = 0x02,0xDE,0x00

>0xE0------

\ = 0x02,0xE2,0x00

>0xF0------

FN=0x02,0xFA,0x00

NUM ENTER = 0x02,0xFD,0x00

>0x04 PREFIX AND OTHER OEM/VENDOR FUNCTIONS----------------------

{Will be mapped to FN layer , but can be mapped to main layer too}

MEDIA = 0x04,0x21,0x00

PAUSE MEDIA = 0x04,0x22,0x00

STOP MEDIA = 0x04,0x23,0x00

PREVIOUS MEDIA = 0x04,0x24,0x00

NEXT MEDIA = 0x04,0x25,0x00

VOLUME UP = 0x04,0x26,0x00

VOLUME DOWN = 0x04,0x27,0x00

MUTE MEDIA = 0x04,0x28,0x00

>0x09 PREFIX OEM/VENDOR SPECIFIC KEYBOARD LOCAL SETTINGS FUNCTIONS

WHITE BACKLIT [CUSTOM FUNCTION of k617] = 0x09,0x00,0x0e000006

LOCK WINDOWS KEY = 0x09,0x00,0x0e000001

RESET KEYBOARD [CUSTOM FUNCTION] = 0x09,0x00,0x0b000300

CHANGE BACKLIT BRIGHTNESS[CUSTOM FUNCTION] = 0x09,0x00,0x0c000300

CHANGE BACKLIT COLOR[CUSTOM FUNCTION] = 0x09,0x00,0x0e000007

CHANGE BACKLIT RGB MODE[CUSTOM FUNCTION] = 0x09,0x00,0x0d000300  
```

</details>

## 📁 Repository contents

| File | What it is |
|---|---|
| [`Index.html`](Index.html) | The web remapper, one self-contained HTML file |
| [`cfg.ini`](cfg.ini) | Redragon K617 config with the example mods applied |
| [`k617_mods.txt`](k617_mods.txt) | Example `Fn`-layer preset: F-keys, arrows, Home/End, PgUp/PgDn, Ins/Del, volume, PrtSc and backlight controls |
| [`docs/`](docs) | README images |

## 🙏 Credits

- [octenite](https://github.com/octenite) for the original [redragonKB-remap](https://github.com/octenite/redragonKB-remap) research
- [den9995](https://github.com/den9995)
- [carlossless/smk](https://github.com/carlossless/smk) and [sinowealth-kb-tool](https://github.com/carlossless/sinowealth-kb-tool) for the custom-firmware route

## 📄 License

[MIT](LICENSE) © 2026 Eric

> Use at your own risk. This is an unofficial tool and is not affiliated with Redragon or any keyboard vendor.
