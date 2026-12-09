# Two Roots Travel Georgia — Inbound, Outbound & Private Aviation

**Two Roots Travel Georgia** is a multilingual (`EN`, `KA`, `RU`, `AR` with automatic `RTL` support for Arabic) single-file web application (`index.html`) combining **Inbound Tourism (Discover Georgia)**, **Outbound Tourism (Middle East & Africa)**, and **Private Jet Charter & Executive Aviation**.

> **Brand Statement:** *From Georgia to the world — and from the world to Georgia.*  
> **საქართველოდან მსოფლიოსკენ — და მსოფლიოდან საქართველოსკენ.**

---

## Key Features & Architecture

- **Multilingual Engine (`EN / ქარ / РУС / عربي`):** Instant client-side language switching via the `translations` object, updating page text, form placeholders, feedback messages, and `lang` / `dir` attributes (`ltr` / `rtl`).
- **Sticky Glassmorphic Header & Scroll Progress Bar:** Fixed navigation bar with active scroll progress indicator, mobile drawer menu, language switcher, and link to the **Two Roots Ecosystem**.
- **Hero & Strategic Pillars (`#home`):** Highlights the three core divisions with quick navigation cards:
  1. **01 — Inbound Travel:** Discover Georgia
  2. **02 — Outbound Travel:** Travel Beyond Georgia
  3. **03 — Private Aviation:** Private Jet Charter & Executive Aviation
- **Discover Georgia (`#tours`):**
  - *Day / Short Tours:* Kazbegi & High Caucasus, Kakheti Royal Wine Heritage, Mtskheta & Old Tbilisi.
  - *Signature Multi-Day Programs:* Grand Georgia Heritage (5 Days), Svaneti & Black Sea Expedition (7 Days), Executive & Investment Discovery.
- **Travel Beyond Georgia (`#outbound`):**
  - *Core Pillars:* Bespoke Holidays & Resorts, East African Wildlife & Coast, Executive & Corporate Travel.
  - *Featured Destinations:* Dubai & Abu Dhabi (UAE), Kenya (Maasai Mara & Nairobi), Egypt, Qatar & Zanzibar.
- **Private Jet Charter & Executive Aviation (`#charter`):**
  - *Tagline:* **თქვენი დანიშნულება. თქვენი დრო. თქვენი პირადი ფრენა.** (*Your destination. Your time. Your private flight.*)
  - *01 Business & Executive Flights* — Private flights for business leaders, investors, executives, and delegations.
  - *02 Private & Leisure Charters* — Tailor-made air travel for individuals, families, and leisure groups.
  - *03 Corporate Charters* — Air transport organization for companies, staff, teams, and international delegations.
  - *04 International Private Flights* — Charter routes connecting Georgia, Europe, the Middle East, Africa, and global destinations.
  - *05 VIP & Personalized Travel* — Integrated coordination of private aviation, luxury vehicles, chauffeur service, and ground transfers.
  - *How It Works:* Request intake, flight specification processing, aircraft sourcing and offer comparison with licensed charter operators, route selection, and execution by certified operators holding required permits.
  - *Required Quote Details:* Departure city/airport, destination city/airport, preferred departure date, number of passengers, luggage volume, and additional requirements.
- **Interactive Gallery & Lightbox (`#gallery`):** Responsive photo grid with full-screen modal lightbox preview.
- **Smart Booking & Charter Inquiry Form (`#booking`):**
  - Automatically reveals dedicated **Private Jet Charter** inputs (`Departure City/Airport`, `Destination City/Airport`, `Passengers`, `Luggage Volume`) when `Private Jet Charter & Executive Aviation` is selected or triggered from the Charter CTA.
  - Pre-populates inquiry notes when clicking tour or destination links (`data-tour`).
  - Supports instant submission to **WhatsApp** (`https://wa.me/995591015007`) and **Email** (`mailto:tworootstravel@gmail.com`).

---

## Project Structure & Required Assets

Place the HTML file and all image assets in the same directory:

```text
/
├── index.html
├── 1.jpg
├── 2.jpg
├── 3.jpg
├── 4.jpg
└── file_0000000013508211b295951615f49ad7.png
