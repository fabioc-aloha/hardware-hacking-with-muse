# Hackable-badge buyable devices — like the GitHub Universe badge, but you can actually buy one

**Audience / location:** an individual in the US (Charlotte, NC area), software/data background, not a hardware expert.
**Checked date for every price/stock claim below: Oct 30, 2026** (America/New_York). Flags: **verified live** = opened in the research browser on Oct 30, 2026; **index** = retailer/manufacturer page fetched via the web index on Oct 30, 2026 (recent crawl, not a live checkout check). Where neither worked, price/stock is explicitly **unverified**. No local Charlotte walk-in retailer for any of these was verified — everything below is mail-order.

---

## Summary

- The GitHub Universe badge is **not an ESP32 board**. The best-documented version, **Universe 2025**, is a Pimoroni-built, **RP2350** MicroPython badge with a colour screen — and Pimoroni now sells essentially the same hardware retail as the **Badgeware Tufty 2350**.
- That is the headline buy: **Pimoroni Badgeware Tufty 2350 — $45.00 (sale, was $57), in stock at Pimoroni's US store, verified live Oct 30, 2026**, delivery to the US quoted at 3–5 working days. Its e-paper sibling, **Badgeware Badger 2350, is also $45 and in stock, verified live**.
- The actual 2025 Universe badge was briefly sold by the GitHub Shop for $45 (per a github.com/badger discussion), but **verified live Oct 30, 2026, that product page is a 404** — it is not buyable there today.
- Best value ESP32 route: **M5Stack Cardputer-Adv, $29.90, in stock** at M5Stack's official store (index, Oct 30, 2026) — keyboard, screen, battery, IMU, IR, microSD — but it ships from China, so "in hand this week" is not guaranteed.
- Best long-term toy: **Flipper Zero, $169, in stock** at flipper.net (index/open, Oct 30, 2026), shipped from Los Angeles in 1–3 business days on average.
- Everything else is a trade-off in screen type, radio, or friction — detailed per device below, separated into **Buy now** vs **Waitlist / sold out / conference-only**.

---

## Findings

### 1. What the GitHub Universe hackable badge actually is

There is no single "Universe badge" — there is a lineage, all made for GitHub by **Pimoroni (Sheffield, UK)** and all programmed in **MicroPython**:

| Year | Platform | MCU | Display | Notes |
|---|---|---|---|---|
| 2023 | Custom **Badger 2040** | RP2040 | 2.9″ E Ink, 296×128 | 5 user-configurable buttons, STEMMA QT expansion, USB-C, or 2×AAA / 3.7 V LiPo power. Raspberry Pi's official write-up says, custom PCB aside, it was "electronically identical to the original Badger 2040," so all retail Badger 2040 examples applied. Preloaded e-book reader, to-do list, image viewer. |
| 2024 | **Badger 2350** | RP2350 | E-paper (e-ink) | Announced in attendees' swag Oct 29–30, 2024 as a MicroPython-programmable Pimoroni Badger 2350 with an RP2350 — a board "which isn't listed on the Pimoroni website yet" at the time (Adafruit CircuitPython newsletter, Oct 21, 2024, index). Simon Willison, writing about 2025, confirms "the badge last year had an eInk display." Public spec detail for the 2024 unit specifically is thinner than for 2025 — do not assume it is identical to the retail Badger 2350 that only launched in Jan 2026. |
| **2025 (best documented)** | Custom **Tufty 2350**-class badge | **RP2350** (REPL banner: "GitHub Badger with RP2350"; an Adafruit summary specifies RP2350B) | **Full-colour screen** (the retail Tufty panel is 2.8″ IPS, 320×240 — see §2.1) | See detail below. |
| 2026 (context) | Badger 2350 platform per the current official guide | RP2350 | — | badger.github.io now reads "2026 Field Guide … for the Badger 2350" with "15 apps ship on the Universe 2026 badge" (index/open, Oct 30, 2026). GitHub's Oct 2026 posts add an accelerometer that flips the screen and capacitive gaming controls. Out of scope for the mission except as proof the programme continues. |

**2025 badge in detail** (Simon Willison's firsthand account, Oct 28, 2025 — index/open, Oct 30, 2026: https://simonwillison.net/2025/Oct/28/github-universe-badge/):

- Battery-powered, **colour screen, WiFi and Bluetooth**, **five buttons** (Up, Down, A, B, C), and an **IR sensor** (used for a venue scavenger-hunt app).
- **Everything is written in MicroPython.** Plug it into a laptop with **USB-C** and it mounts as a drive; edit files (including `secrets.py` with `WIFI_SSID`, `WIFI_PASSWORD`, `GITHUB_USERNAME`) directly on the device.
- Six preloaded apps: opening animation, Flappy Bird clone, Tamagotchi-style pet, Etch-A-Sketch drawing app, IR scavenger hunt, gallery — plus the Badge app, which pulls your **GitHub avatar and stats** (followers, contributions, repos) over WiFi once you set your username.
- One attendee blog reported it "held a charge for about 10 h" (princessleia.com, index).
- Official docs were at **badger.github.io** (now overwritten by the 2026 guide, fetched Oct 30, 2026: https://badger.github.io/), with community discussion/code under **github.com/badger** (e.g. a Doom port discussion, index: https://github.com/badger/home/discussions/88).

**Open source?** Partly, and this is where precision matters:
- The **apps/firmware layer is open and hackable by design** — attendees copied the MicroPython code off the device, the docs are public, and the retail Badgeware firmware/examples live in Pimoroni's GitHub repos (referenced from Pimoroni's own product pages/forums, index).
- I **could not verify published schematics for the Universe-specific custom PCB**. Treat "schematics open source" as **unverified** for the conference board itself. (For the 2023 badge, openness effectively came from identity with the retail Badger 2040.)

**Conference-only / not retail?** Mostly true, with one exception:
- Willison, Oct 2025: *"There isn't yet a way to get hold of this hardware outside of GitHub Universe — I know they had some supply chain challenges just getting enough badges for the conference attendees!"* — and he correctly predicted the retail version would be the "Pimoroni Tufty 2350."
- The GitHub Shop **did** later list a "2025 Hackable Badge" at **$45** (per the github.com/badger discussion, index). **Verified live Oct 30, 2026: https://thegithubshop.com/products/2025-hackable-badge returns a 404.** So today it is back to conference-only / second-hand only. Don't chase it — buy the Tufty.

Sources for this section: Raspberry Pi official, 2023 badge (index): https://www.raspberrypi.com/news/github-universe-attendees-treated-to-custom-rp2040-badgers/ · Adafruit newsletter, 2024 Badger 2350 (index): https://adafruit.github.io/circuitpython-weekly-newsletter/drafts/2024-10-21-draft.html · Willison 2025 (index/open): https://simonwillison.net/2025/Oct/28/github-universe-badge/ · GitHub blog, Universe 2025 Makerspace — "Every in-person ticket includes a hackable badge" (index, via search): https://github.blog/

---

### 2. Category 1 — Conference-style hackable badges sold retail

#### 2.1 ⭐ Pimoroni Badgeware Tufty 2350 — the direct retail descendant of the 2025 Universe badge — **BUY NOW**
- **Maker / retailer:** Pimoroni; buy from Pimoroni's US store (better price/stock than Adafruit — see gotcha).
- **Price / stock: $45.00 (sale, was $57.00), In stock — verified live Oct 30, 2026.** Badge + STEM Kit variant $62.00 sale. Page quotes US delivery in 3–5 working days, duties pre-paid. URL: https://shop.pimoroni.com/en-us/products/tufty-2350
- **Specs:** RP2350B (dual Arm Cortex-M33 @ 250 MHz, 520 KB SRAM), 16 MB QSPI flash, 8 MB PSRAM; **2.8″ full-colour TFT IPS LCD, 320×240**, adjustable backlight; Raspberry Pi RM2 module (CYW43439) — **WiFi 802.11 b/g/n + Bluetooth**; **1000 mAh LiPo** built in, USB-C charging (MCP73831); PCF85063A RTC; phototransistor light sensor; **five front user buttons** + Reset/Sleep + Home/Boot; 4-zone rear case lighting; polycarbonate case + lanyard, 84×76×20 mm, fully assembled, **no soldering**.
- **Expandability:** Qwiic/STEMMA QT (Qw/ST) I2C connector, SWD debug. No raw GPIO header, no microSD — expansion is I2C breakouts only (a real limitation noted in Pimoroni reviews).
- **Programming:** **MicroPython** — Badgeware/BadgeOS launcher, USB mass-storage editing, docs at https://badgewa.re/ (linked from the product page), firmware/examples via Pimoroni's GitHub (product page links "MicroPython firmware and examples"). Alpha CircuitPython builds also exist for the family.
- **Openness:** Open-source firmware/apps and preloaded apps (Liliputing, index: https://liliputing.com/pimoroni-launches-badgeware-line-of-wearable-programmable-displays/); hardware schematics not claimed here.
- **Like / unlike Universe 2025:** This *is* the Universe 2025 concept commercialised — same maker, chip family, screen class, buttons, MicroPython app model. Unlike: no Octocat/GitHub-profile factory apps (you write the GitHub-stats app yourself — an evening project, below), no IR sensor listed, different case/branding.
- **First evening experiments:** (1) Edit the preloaded Badge app in Python to show *your* name/avatar/QR code; (2) fetch a JSON API over WiFi (weather, ISS position, GitHub API for your own stats — `api.github.com/users/<you>`) and render a dashboard; (3) write a tiny button-driven game or Pomodoro timer and add it to the launcher with a 24×24-style icon.
- **Gotchas:** You need your own USB-C cable. At Adafruit the badge-only Tufty is **$69.00 and OutOfStock** (index, Oct 30, 2026: https://www.adafruit.com/product/6462) while the STEM kit is $94.50 in stock — Pimoroni direct is $24 cheaper at the sale price. Sale pricing may end.

#### 2.2 Pimoroni Badgeware Badger 2350 — e-paper sibling — **BUY NOW** (also §4 pick)
- **Price / stock: $45.00 (sale, was $57.00), In stock — verified live Oct 30, 2026.** STEM Kit $62.00. https://shop.pimoroni.com/en-us/products/badger-2350
- **Specs:** Same Badgeware platform but **RP2350A** and a **2.7″ four-level greyscale e-paper display, 264×176**; 1000 mAh LiPo, WiFi + Bluetooth, RTC, Qw/ST, five buttons, USB-C, MicroPython, case + lanyard.
- **Like / unlike:** The modern heir to the 2023/2024 e-ink Universe badges, with the battery, case and wireless the old Badger 2040 lacked. Unlike Tufty: no colour, e-paper refresh is slow/partial — wrong for games/animation.
- **Experiments:** (1) Name badge with QR code to your site/GitHub that survives power-off; (2) WiFi commute/weather board that wakes on the RTC, fetches an API, updates, sleeps; (3) rotating quote / CI-status display ("is my GitHub Actions build green?").
- **Gotchas:** CircuitPython exists only as an alpha for this board and, per circuitpython.org, mainline CircuitPython lacks RP2350 low-power support and "the LiPo will be drained fast" — stay on Pimoroni MicroPython (index: https://circuitpython.org/board/pimoroni_badger2350/).

#### 2.3 Adafruit PyBadge — credit-card CircuitPython game/badge board — **BUY NOW**
- **Maker / retailer:** Adafruit, adafruit.com.
- **Price / stock: $34.95, InStock — index/open Oct 30, 2026:** https://www.adafruit.com/product/4200 (category page showed single-digit stock, ~6 — order promptly, don't treat as deep stock).
- **Specs:** ATSAMD51J19 @ 120 MHz, 512 KB flash + 192 KB RAM + 2 MB QSPI; **1.8″ colour TFT 160×128**; **8 silicone buttons** (d-pad + menu + action), 5 NeoPixels, **3-axis accelerometer, light sensor**, buzzer + speaker driver; Feather-compatible headers on the back, 3× STEMMA connectors; LiPoly port with charging; **Micro-USB** (not USB-C).
- **Programming:** **CircuitPython** (edit `code.py` on the CIRCUITPY drive), **MakeCode Arcade** (drag-and-drop blocks, UF2 drag-drop), Arduino (Adafruit Arcada library, linked from the product page).
- **Openness:** Adafruit open-hardware/CircuitPython ecosystem.
- **Like / unlike:** Same credit-card badge form, Python, buttons and sensors for games — but **no WiFi/Bluetooth at all**, older/slower MCU, no built-in battery. It cannot do the Universe badge's signature "fetch my GitHub profile over WiFi" trick without a FeatherWing add-on.
- **Experiments:** (1) MakeCode Arcade mini-game in the browser, drag the UF2 over; (2) CircuitPython name badge that shakes (accelerometer) to cycle slides; (3) NeoPixel + buzzer "pomodoro / standup reminder" with light-sensor auto-dimming.
- **Gotchas:** **Battery is not included** — Adafruit suggests a separate 400 mAh LiPoly. No radio. Micro-USB cable required.

#### 2.4 HackerBoxes — not a badge, the conference-hacker-kit subscription — **BUY NOW (subscription)**
- **Price / stock: $44/month subscription, Available — index Oct 30, 2026:** https://hackerboxes.com/collections/subscriptions/products/hackerbox-monthly-subscription — free US domestic shipping on subscriptions; subscriptions started in Oct 2026 begin with HackerBox 0132 (while supplies last); past boxes sell one-off at $59.
- **What it is:** A monthly surprise electronics/cybersecurity project kit with an online guide. Content varies (ESP/Arduino/RF/soldering projects) — there is no fixed MCU/display spec to quote, and that is the point and the risk.
- **Like / unlike:** Captures the *BadgeLife / hacker-conference learning* vibe better than any single board, but you don't get a wearable badge, a screen, or a predictable platform.
- **Experiments:** Whatever the month's box is; past boxes are documented on Instructables.
- **Gotchas:** **Soldering iron and basic tools are generally needed** (per HackerBoxes' own guides) — this is the highest-friction option here for a non-hardware person. Auto-renews on the 1st.

#### 2.5 Tindie / SAO / DEF CON-style badges — **mostly WAITLIST / sold out, with one cheap buy-now accessory**
- **SAO Totem v1.69bis (BadgePirates, Tindie): $10.99, in stock — index Oct 30, 2026:** https://www.tindie.com/products/badgepirates/sao-totem-version-169bis/ — a lanyard board that powers/displays up to 4 SAOs (2×3 SAO 1.69bis headers: 3.3 V, I2C SDA/SCL, 2 GPIO, per the badge.team standard, index: https://badge.team/docs/standards/sao/), CR2032 included. It is a *host/display*, not a computer.
- **CircuitPython Badge (RandomBytes, Tindie, via Hackster): $50, stock unverified:** SAMD51, 128×64 OLED, accelerometer, piezo, SAO connector, 3×AA power, open-source code (index: https://www.hackster.io/news/this-circuitpython-badge-brings-tamagotchi-back-67921a93361e).
- Everything else in this niche that I checked (older DEF CON SAOs, EFF Privacy Badger, DC27/DC31 items) was **out of stock, a kit requiring soldering, or a pre-order**. Treat Tindie badges as: check the listing the day you buy, expect small-batch sell-outs, expect soldering on kits, and never assume a conference badge (DEF CON, BSides, Queercon) is retail — they are normally conference-only, exactly like the Universe badge.

#### 2.6 Legacy: Pimoroni Badger 2040 / Badger 2040 W — **WAITLIST / avoid as a first buy**
- Badger 2040 W (Pico W aboard, RP2040 + WiFi): **$44.95, OutOfStock** at PiShop US (index: https://www.pishop.us/product/badger-2040-w-pico-w-aboard/). Original Badger 2040 (RP2040, no radio): DigiKey lists PIM607 at $22.02 with **In-Stock: 0** (index: https://www.digikey.com/en/products/detail/pimoroni-ltd/PIM607/16716832).
- Specs (Tom's Hardware / Pimoroni, index): 2.9″ B/W e-paper 296×128, Qw/ST, USB-C or JST-PH battery (2×AAA or LiPo), **no onboard LiPo charging**. It is the closest *hardware* relative of the 2023 Universe badge, but the Badgeware Badger 2350 (§2.2) supersedes it in every way for the same money — only buy 2040 stock if you find it cheap and in hand.

---

### 3. Category 2 — ESP32 / ESP32-S3 dev badges and wearables (screen + buttons + battery)

#### 3.1 ⭐ M5Stack Cardputer-Adv — **BUY NOW**
- **Maker / retailer:** M5Stack official store, shop.m5stack.com.
- **Price / stock: $29.90, InStock — index/open Oct 30, 2026:** https://shop.m5stack.com/products/m5stack-cardputer-adv-version-esp32-s3
- **Specs:** **ESP32-S3FN8** (dual-core Xtensa LX7 @ 240 MHz), 8 MB flash; **1.14″ LCD 240×135** (ST7789V2); **56-key keyboard**; **1500 mAh Li-ion built in**; **BMI270 6-axis IMU**, **IR emitter**, ES8311 codec + MEMS microphone + 1 W speaker + 3.5 mm headphone jack; **microSD slot**; Grove (HY2.0-4P) + EXT 2.54-14P expansion; magnetic base, LEGO holes, lanyard hole; 84×54×19.6 mm — literally card-sized. WiFi/BLE are ESP32-S3 platform features (the product page emphasises USB-C OTG/CDC flashing).
- **Programming:** Arduino, **UiFlow2** (M5Stack's block/MicroPython-based environment), ESP-IDF, PlatformIO — all listed on the product page; docs at docs.m5stack.com (linked from the page); open libraries e.g. M5Unified on GitHub.
- **Openness:** Firmware/libraries substantially open on GitHub; the board itself is not a fully open-hardware design.
- **Like / unlike:** Closest ESP32 analogue to the Universe badge *as a pocket computer* — screen, battery, input, sensors, expandability — plus a real keyboard the badge lacks. Unlike: it's a "cardputer," not a lanyard badge with a launcher of cute apps; the screen is much smaller; no polished MicroPython badge OS out of the box.
- **Experiments:** (1) UiFlow2/MicroPython weather + GitHub-API dashboard typed/edited with the on-device keyboard in mind; (2) IR remote learner/sender for your own TV using the built-in emitter + a cheap IR receiver on Grove; (3) microSD data-logger: IMU shake/step data to CSV, pull the card, plot it in pandas — a natural software/data-person project.
- **Gotchas:** **Ships from China** from the official store — allow extra days and watch for tariff/shipping costs at checkout; US marketplace resellers exist but their price/stock were **unverified** here. USB-C cable not listed as included. The original Cardputer v1 is EOL — make sure you order the **-Adv**.

#### 3.2 M5Stack CoreS3 — the sensor-stuffed ESP32-S3 brick — **BUY NOW**
- **Price / stock: $59.90, InStock — index Oct 30, 2026:** https://shop.m5stack.com/products/m5stack-cores3-esp32s3-iotdevelopment-kit
- **Specs:** ESP32-S3, 16 MB flash / 8 MB PSRAM, WiFi; **2.0″ capacitive-touch IPS, 320×240**; **0.3 MP camera**, proximity sensor, **BMI270 IMU + BMM150 magnetometer**, dual microphones, 1 W speaker, RTC, microSD; 500 mAh battery in the included DinBase; stackable M-Bus + Grove/Unit ecosystem.
- **Programming:** Arduino / UiFlow (per retailer specs), ESP-IDF, M5Unified library.
- **Like / unlike:** Same screen resolution class as Tufty and far more sensors (camera + touch + mics), but it's a chunky dev kit, not a wearable badge — no lanyard story.
- **Experiments:** (1) Touch dashboard for a home API (weather/calendar/to-do); (2) camera + IMU "shake to snap and timestamp" logger to microSD; (3) voice-level / sound-reactive display with the dual mics.
- **Gotchas:** Same China-shipping caveat as Cardputer; the rich sensor set makes the official examples heavier — expect to live in M5Unified docs for an evening or two.

#### 3.3 LilyGO T-Display-S3 — the cheap bare-board route — **SOLD OUT at official store on Oct 30, 2026**
- **Price / stock: Sold out at LilyGO's official store — index/open Oct 30, 2026:** https://lilygo.cc/products/t-display-s3 — the page's $9.04 metadata price is a variant artefact and is **not** quoted here as the board price; Amazon US / AliExpress reseller price and stock are **unverified**.
- **Specs:** ESP32-S3R8, 16 MB flash / 8 MB PSRAM, **WiFi + BLE 5**, **1.9″ ST7789V LCD 170×320** (touch version exists), two programmable buttons, STEMMA QT/Qwiic connector, JST battery connector.
- **Programming:** Arduino IDE, MicroPython (listed on the official page); official repo: https://github.com/Xinyuan-LilyGO/T-Display-S3
- **Like / unlike:** All the radios and a bigger screen than Cardputer for (usually) very little money, but it's a **bare board**: no case, no lanyard, and **battery is separate** (the shell + built-in 700 mAh battery variants were listed Unavailable). You are building the badge yourself.
- **Experiments (once sourced):** (1) MicroPython WiFi clock/API ticker; (2) BLE scanner that graphs nearby devices; (3) add a LiPo + printed case and wear it as a DIY name badge.
- **Gotchas:** Variant chaos (soldered/unsoldered pins, touch/non-touch, shell/no-shell, China/Germany/US warehouse) — read the variant picker twice. LilyGO support is GitHub-issues-grade, not Adafruit-grade.

*Also in this family:* LilyGO T-Watch / T-Watch S3 and Unexpected Maker / Squarofumi-class ESP32-S3 boards exist, but I could not verify a clean US in-stock retail listing for them on Oct 30, 2026, so they are not recommended as buy-now picks here — see "Could not verify."

---

### 4. Category 3 — E-ink / e-paper programmable name badges

Ranked within the category (details for the first two are in §2.2 / §2.6):

1. **Pimoroni Badgeware Badger 2350 — $45, in stock, verified live** (§2.2). The only e-paper badge here with battery, case, WiFi, buttons and a Python launcher in the box. **Best e-ink name badge, full stop.**
2. **Waveshare ESP32-S3-ePaper-1.54 (V2) — price unverified, variants matter.** Official page fetched Oct 30, 2026 (index/open) showed full specs but no price in the fetched text, so **price/stock: unverified**: https://www.waveshare.com/esp32-s3-epaper-1.54.htm
   - Specs: ESP32-S3-PICO-1-N8R8 @ 240 MHz, 8 MB flash / 8 MB PSRAM, **WiFi + Bluetooth 5 LE**, **1.54″ e-paper 200×200 B/W**, **SHTC3 temp/humidity sensor**, PCF85063 RTC, TF/microSD slot, ES8311 audio + mic + speaker, USB-C, GPIO header; touch version available.
   - Programming: **ESP-IDF and Arduino IDE only** on the official page — **no MicroPython/CircuitPython listed**, which is a real friction jump for a Python person.
   - Gotchas: Buy the variant **with** the 3.7 V lithium battery if you want to wear it — the "-EN" variants ship **without** battery. Tiny 1.54″ screen suits a price-tag/widget, not a readable conference name badge. Ships from China (Waveshare direct) unless a US reseller has stock (unverified).
   - Experiments: (1) Arduino desk name-plate that pulls a calendar/weather API a few times a day; (2) temp/humidity logger that e-paper-graphs its own sensor history; (3) QR-code badge that rotates between personal/work QR codes.
3. **LilyGO T-Deck Pro** (e-paper + QWERTY + LoRa, ESP32-S3) — listed from **$92.35** in LilyGO's collections (index, Oct 30, 2026: https://lilygo.cc/en-us/collections/lcd-oled); detailed stock by variant **unverified**. Interesting as an e-paper *communicator*, overkill and harder to source as a name badge.
4. **Legacy Badger 2040 W** (§2.6) — out of stock; superseded.

**Python note for this category:** if programming in Python is non-negotiable, the answer is Pimoroni (MicroPython). Waveshare/LilyGO e-paper boards are primarily Arduino/ESP-IDF experiences.

---

### 5. Category 4 — Adjacent hackable platforms people compare to badges

#### 5.1 ⭐ Flipper Zero — **BUY NOW**
- **Maker / retailer:** Flipper Devices, flipper.net (official store).
- **Price / stock: $169.00, InStock — index/open Oct 30, 2026:** https://flipper.net/products/flipper-zero — "Delivered from Los Angeles within 1–3 business days on average," free shipping on Flipper orders.
- **Specs:** STM32WB55RG (Arm Cortex-M4), BLE 5.4; **2100 mAh battery (~28 days claimed)**; **monochrome LCD 128×64**; **Sub-GHz radio (315–915 MHz), NFC 13.56 MHz, RFID 125 kHz, Infrared transceiver, iButton/1-Wire**, GPIO header; microSD up to 256 GB.
- **Programming / openness:** **Fully open-source firmware** (their words; code on GitHub), desktop/mobile apps for updates, on-device apps and GPIO/hardware experimentation — development is mostly C for apps, far less "edit a Python file" than a badge.
- **Like / unlike:** The "hackable Tamagotchi for hackers" energy is the closest *cultural* match to the Universe badge, and it does the NFC/RFID/IR things the badge only gestures at (the 2025 badge had IR receive for a scavenger hunt; Flipper reads/writes/emulates). Unlike: no WiFi, no colour, no Python-first workflow, not wearable as a name badge, and it's a security tool — people will react to it differently at an office.
- **Experiments:** (1) Clone **your own** TV/AC IR remotes into one device and build a universal-remote menu; (2) read your own NFC tags/cards, write a tag that opens your site, and log what your own badges emit; (3) Sub-GHz "Read RAW" a signal from **your own** 433/915 MHz sensor/remote and graph it.
- **Gotchas / legality:** **A microSD card is required and not included.** Official FAQ (same page): use "for educational and legitimate purposes and within the permitted radio frequencies is generally legal" — it is illegal to access systems/property you don't own or lack permission to test. Keep it to your own devices; some workplaces/airports are jumpy about it. Buy only from flipper.net or authorised resellers — clones/fakes are common.

#### 5.2 LilyGO T-Deck Plus (Meshtastic) + Seeed SenseCAP T1000-E — LoRa mesh, the "badge network" rabbit hole
**T-Deck Plus — official store SOLD OUT; US reseller in stock (index).**
- LilyGO official: **$77.16, Sold out — index/open Oct 30, 2026:** https://lilygo.cc/products/t-deck-plus-meshtastic
- Rokland (Florida, US; Meshtastic backer, duty included): **T-Deck listing from $67.97, InStock — index Oct 30, 2026:** https://store.rokland.com/products/lilygo-t-deck-portable-microcontroller-programmer-lora-915-mhz-h642 — variants include the LilyGO-assembled Plus; **confirm the Plus variant and price at checkout**, base T-Deck ≠ Plus. Atlavox (US, pre-flashed) was $99.97 and Sold out (index).
- Specs: ESP32-S3FN16R8, 16 MB / 8 MB PSRAM, WiFi + BT 5, **2.8″ LCD 320×240, QWERTY keyboard + trackball**, **SX1262 LoRa (choose 915 MHz for the US)**, **GPS**, mic/speaker, TF slot, **2000 mAh built-in battery**; Arduino / PlatformIO / MicroPython for your own code; Meshtastic firmware via the Meshtastic **web flasher** (Chrome).
- Experiments: (1) Flash Meshtastic, join the local mesh, send your first off-grid text; (2) GPS position-sharing walk around Charlotte with a second node; (3) write an Arduino/MicroPython app that uses the LoRa radio outside Meshtastic (your own two-node ping).
- Gotchas: **One node alone is a lonely radio** — budget for two nodes, or confirm there is an active mesh near you first. Pick the 915 MHz US variant. Tariffs/China-shipping affect LilyGO-direct pricing in 2026 (noted by Meshtastic community guides, index).

**SenseCAP Card Tracker T1000-E (Seeed) — BUY NOW, but it's a tracker, not a badge.**
- **$39.90** at Seeed (datasheet updated Oct 28, 2026, index: https://files.seeedstudio.com/Bazaar/product_pdf/114993369.pdf); **$29.90 (reg. $44.90), In stock** at GigaParts US (index: https://www.gigaparts.com/seeed-studio-sensecap-card-tracker-t1000-e-for-meshtastic.html); Electromaker showed $39.90 with 168 in stock (index).
- Specs: credit-card sized, **IP65**, Nordic **nRF52840** + Semtech **LR1110 LoRa** + Mediatek AG3335 **GNSS**, temp/light/motion sensors, **Meshtastic preloaded**, **no screen and no keyboard** — you use the phone app.
- Experiments: (1) Meshtastic node in a pocket for a hike/drive, review the track; (2) pair it with a T-Deck Plus as node #2; (3) sensor/telemetry node for a mailbox/bike (your own property).
- Gotchas: Not hackable in the "write Python on it tonight" sense — it's a finished Meshtastic appliance. Magnetic/proprietary charging cable care applies (check the box contents).

*M5Stack alternative in this sub-category:* **Cardputer Mesh Kit for Meshtastic — $48.00, InStock** (index, Oct 30, 2026: https://shop.m5stack.com/products/cardputer-mesh-kit-for-meshtastic-esp32-s3) = Cardputer-Adv + LoRa-1262 + GPS cap, Meshtastic preinstalled. If you were buying a Cardputer anyway (§3.1), this is the mesh-flavoured bundle.

#### 5.3 HackRF One / PortaPack / HackRF Pro — **specialist; buy the Pro or don't**
- **HackRF One is effectively retired at US retail:** Adafruit lists the Great Scott Gadgets HackRF One at $339.95 as **Discontinued** (index: https://www.adafruit.com/product/3583); SparkFun's HackRF One page now points to its successor.
- **HackRF Pro (Great Scott Gadgets) at SparkFun: $400 — price verified, stock unverified in the fetched page, Oct 30, 2026:** https://www.sparkfun.com/hackrf-pro.html — open-source SDR, **100 kHz–6 GHz** TX/RX (half-duplex), built-in TCXO, USB-C, works with GNU Radio / SDR#; it is a **USB peripheral** (no badge-style screen/battery/launcher; PortaPack-style standalone use is a separate add-on ecosystem).
- **PortaPack H2 warning:** assembled PortaPack + "HackRF One" bundles at $130–$300 on marketplaces are overwhelmingly **third-party/clone hardware** running the open-source Mayhem firmware. Quality, RF performance and support vary wildly; they are not the Great Scott Gadgets product.
- Experiments (receive-first, legal): (1) GNU Radio spectrum waterfall — find your own WiFi/BLE/Sub-GHz devices in the RF landscape; (2) decode NOAA/weather or ADS-B-adjacent signals with community tools (receive only); (3) record and analyse **your own** remote's protocol.
- Gotchas / legality: Antenna is **not included** with HackRF One-class products; SparkFun/Adafruit both warn the device "has not been tested for compliance with regulations governing the transmission of radio signals. You are responsible for using your HackRF One legally." Transmitting is where the law bites — start receive-only. This is a $400 data/SDR project, not a badge substitute.

#### 5.4 NFC/RFID experiment kits (brief)
Flipper Zero (§5.1) *is* the buyable NFC/RFID kit for most people — reader, writer (rewritable tags), emulator, in one box. A DIY path (Adafruit PN532 breakout + a Feather/STEMMA host) exists in the Adafruit ecosystem, but I did not verify a bundled kit price/stock on Oct 30, 2026, so no price is quoted for it.

---

### 6. Buy-now vs waitlist — at a glance (all checked Oct 30, 2026)

| Device | Price (USD) | Status | Flag |
|---|---|---|---|
| Pimoroni Badgeware Tufty 2350 | $45.00 sale (STEM $62) | In stock, Pimoroni US | verified live |
| Pimoroni Badgeware Badger 2350 | $45.00 sale (STEM $62) | In stock, Pimoroni US | verified live |
| Adafruit PyBadge | $34.95 | In stock (low, single digits), Adafruit | index/open |
| M5Stack Cardputer-Adv | $29.90 | In stock, M5Stack (ships from China) | index/open |
| M5Stack CoreS3 | $59.90 | In stock, M5Stack | index |
| M5Stack Cardputer Mesh Kit | $48.00 | In stock, M5Stack | index |
| Flipper Zero | $169.00 | In stock, ships from Los Angeles | index/open |
| Seeed SenseCAP T1000-E | $29.90–$39.90 | In stock, GigaParts US / Seeed | index |
| LilyGO T-Deck (Plus variant) | from $67.97 | In stock, Rokland US (check variant) | index |
| HackerBoxes subscription | $44/mo | Available (starts with Box 0132) | index |
| SAO Totem 1.69bis (Tindie) | $10.99 | In stock | index |
| SparkFun HackRF Pro | $400.00 | Price verified; stock unverified | index/open |
| **GitHub Shop 2025 Hackable Badge** | was $45 | **404 — not buyable** | **verified live** |
| LilyGO T-Deck Plus Meshtastic (LilyGO direct) | $77.16 | Sold out | index/open |
| LilyGO T-Display-S3 (LilyGO direct) | unverified | Sold out | index/open |
| Pimoroni Badger 2040 W | $44.95 | Out of stock, PiShop US | index |
| Adafruit Tufty 2350 badge-only | $69.00 | Out of stock (STEM kit $94.50 in stock) | index |
| Waveshare ESP32-S3-ePaper-1.54 | unverified | Unverified (no price in fetched page) | index/open |
| DEF CON / BSides / Tindie conference badges generally | varies | Mostly sold out / waitlist / kits | index |

---

### 7. Ranked shortlist

- **Best direct badge clone experience: Pimoroni Badgeware Tufty 2350 — $45, in stock, verified live.** Same maker, same RP2350/MicroPython DNA, same colour-screen + 5-button + WiFi formula as the Universe 2025 badge. Nothing else is close, because nothing else *is* the same product line.
- **Best value to start hacking this week: M5Stack Cardputer-Adv — $29.90, in stock (index).** The most computer per dollar (keyboard, IMU, IR, mic/speaker, microSD, 1500 mAh). Caveat: it ships from China, so if "this week" means *physically in hand in Charlotte*, the US-stock fallback is the **Adafruit PyBadge ($34.95)** — or the Tufty above, quoted at 3–5 working days to the US.
- **Best e-ink name badge: Pimoroni Badgeware Badger 2350 — $45, in stock, verified live.** Battery, case, WiFi and MicroPython included; the image persists with power off, which is what a name badge is for.
- **Most powerful / most fun long-term toy: Flipper Zero — $169, in stock, ships from Los Angeles.** NFC + RFID + Sub-GHz + IR + GPIO + a huge open-source community will outlast any single badge project. (Runner-up for the RF-curious with a bigger budget: HackRF Pro, $400 — a lab instrument, not a toy-badge.)
- **Lowest friction for a Python programmer: Badgeware Tufty 2350 (again).** MicroPython, plug in USB-C, edit files on the mounted drive, no toolchain, no soldering, no flashing ritual — identical workflow to the Universe badge itself. CircuitPython fans should pick the **PyBadge** instead and accept the lack of WiFi.

**One-line buying advice:** Order the Tufty 2350 from Pimoroni today ($45 sale, verified live). Add the Badger 2350 if e-ink appeals, or the Cardputer-Adv if you want an ESP32 keyboard computer as a second toy. Skip the GitHub Shop listing (404), skip Badger 2040 stock-hunting, and don't buy a PortaPack clone expecting Great Scott Gadgets quality.

---

## Could not verify

- **Schematics for the Universe-specific badge PCBs** (any year) — firmware/apps/docs are public; board schematics were not confirmed from a primary source. Do not cite the Universe badge as "open hardware" without qualification.
- **2024 badge full spec sheet** — MCU (RP2350), maker (Pimoroni), e-paper display and MicroPython are sourced (Adafruit newsletter + Willison), but display size, battery and sensor list *for the 2024 unit specifically* were not found in a primary document; the retail Badger 2350 (Jan 2026) must not be assumed identical.
- **Waveshare ESP32-S3-ePaper-1.54 price/stock** — the official product page fetched on Oct 30, 2026 contained specs but no price in its text.
- **HackRF Pro stock at SparkFun** — $400 price was on the fetched page; availability was not shown in the fetched text.
- **LilyGO T-Display-S3 / T-Watch / T-Deck Pro US-reseller price and stock, and Unexpected Maker / Squarofumi-class boards** — official LilyGO store showed sold-out for T-Display-S3 and T-Deck Plus Meshtastic; no clean, primary US in-stock listing was verified for the others, so no prices are quoted for them.
- **Adafruit PN532-based NFC kit bundle** price/stock — not verified as a bundle; Flipper Zero is the verified NFC recommendation.
- **Exact stock counts** except where retailers displayed them (e.g. PyBadge single-digit stock on Adafruit's category page, index) — "in stock" means the retailer page said so on Oct 30, 2026, nothing more.
- No Charlotte-area walk-in stock was checked or claimed for any device.

## Sources

All accessed Oct 30, 2026. Flag key: **verified live** = research-browser visit; **index/open** = web-index fetch of the page that day.

1. GitHub Universe 2025 badge, firsthand — Simon Willison — https://simonwillison.net/2025/Oct/28/github-universe-badge/ (index/open)
2. GitHub Universe 2023 badge (Badger 2040) — Raspberry Pi — https://www.raspberrypi.com/news/github-universe-attendees-treated-to-custom-rp2040-badgers/ (index)
3. Universe 2024 Badger 2350 — Adafruit CircuitPython newsletter draft, 2024-10-21 — https://adafruit.github.io/circuitpython-weekly-newsletter/drafts/2024-10-21-draft.html (index)
4. Official badge docs (now 2026 Field Guide, Badger 2350) — https://badger.github.io/ (index/open)
5. 2025 badge discussion incl. GitHub Shop $45 listing and Doom port — https://github.com/badger/home/discussions/88 (index)
6. GitHub Shop 2025 Hackable Badge product page — https://thegithubshop.com/products/2025-hackable-badge (**verified live: 404 on Oct 30, 2026**)
7. Badgeware Tufty 2350 — Pimoroni US store — https://shop.pimoroni.com/en-us/products/tufty-2350 (**verified live: $45.00 sale, in stock**)
8. Badgeware Badger 2350 — Pimoroni US store — https://shop.pimoroni.com/en-us/products/badger-2350 (**verified live: $45.00 sale, in stock**)
9. Badgeware family / STEM kit sensors — https://badgewa.re/ (index, via search result)
10. Badgeware launch / open-source firmware — Liliputing — https://liliputing.com/pimoroni-launches-badgeware-line-of-wearable-programmable-displays/ (index)
11. Badger 2350 CircuitPython caveats — https://circuitpython.org/board/pimoroni_badger2350/ (index)
12. Badger 2040 W stock — PiShop US — https://www.pishop.us/product/badger-2040-w-pico-w-aboard/ (index: $44.95, out of stock)
13. Badger 2040 stock — DigiKey PIM607 — https://www.digikey.com/en/products/detail/pimoroni-ltd/PIM607/16716832 (index: 0 in stock)
14. Adafruit PyBadge — https://www.adafruit.com/product/4200 (index/open: $34.95, in stock)
15. Adafruit Badgeware listings — https://www.adafruit.com/product/6462 and https://www.adafruit.com/product/6464 (index: Tufty badge-only $69 out of stock; Badger $69 in stock)
16. M5Stack Cardputer-Adv — https://shop.m5stack.com/products/m5stack-cardputer-adv-version-esp32-s3 (index/open: $29.90, in stock)
17. M5Stack CoreS3 — https://shop.m5stack.com/products/m5stack-cores3-esp32s3-iotdevelopment-kit (index: $59.90, in stock)
18. M5Stack Cardputer Mesh Kit — https://shop.m5stack.com/products/cardputer-mesh-kit-for-meshtastic-esp32-s3 (index: $48.00, in stock)
19. LilyGO T-Display-S3 — https://lilygo.cc/products/t-display-s3 (index/open: sold out) and repo https://github.com/Xinyuan-LilyGO/T-Display-S3
20. LilyGO T-Deck Plus Meshtastic — https://lilygo.cc/products/t-deck-plus-meshtastic (index/open: $77.16, sold out)
21. Rokland T-Deck (US) — https://store.rokland.com/products/lilygo-t-deck-portable-microcontroller-programmer-lora-915-mhz-h642 (index: from $67.97, in stock)
22. Waveshare ESP32-S3-ePaper-1.54 — https://www.waveshare.com/esp32-s3-epaper-1.54.htm (index/open: specs only, price unverified)
23. Seeed SenseCAP T1000-E datasheet — https://files.seeedstudio.com/Bazaar/product_pdf/114993369.pdf (index: $39.90, updated 2026-10-28); GigaParts US — https://www.gigaparts.com/seeed-studio-sensecap-card-tracker-t1000-e-for-meshtastic.html (index: $29.90, in stock)
24. Flipper Zero — https://flipper.net/products/flipper-zero (index/open: $169.00, in stock, ships from Los Angeles)
25. HackRF Pro — SparkFun — https://www.sparkfun.com/hackrf-pro.html (index/open: $400, stock unverified); HackRF One discontinued — https://www.adafruit.com/product/3583 (index: $339.95, Discontinued)
26. HackerBoxes subscription — https://hackerboxes.com/collections/subscriptions/products/hackerbox-monthly-subscription (index: $44/mo, available)
27. SAO Totem — Tindie — https://www.tindie.com/products/badgepirates/sao-totem-version-169bis/ (index: $10.99, in stock); SAO standard — https://badge.team/docs/standards/sao/ (index)
28. CircuitPython Badge (Tindie, $50, stock unverified) — Hackster — https://www.hackster.io/news/this-circuitpython-badge-brings-tamagotchi-back-67921a93361e (index)
