# GridSense — Smart Energy Audit & Protection

GridSense is a low-cost smart energy audit and protection system for hostels, laboratories, faculty blocks and small businesses. Clip-on current sensors measure each circuit; an ESP32 controller streams readings to a dashboard that shows energy cost in naira per hour, and on overload automatically isolates only the affected line before it damages equipment.

Built in Owerri, Imo State, Nigeria by GridSense Ltd (RC 9893619).

## How it works

- Split-core current transformers clip onto existing sub-circuits, with no rewiring.
- A PZEM-004T sensor measures voltage, current, power and energy.
- An ESP32 controller reads the sensor, applies threshold logic, drives a 4-channel relay board for remote switching and automatic load shedding, and sends data over Wi-Fi.
- An OLED display and buzzer give local readings and overload warnings; a microSD card logs data offline and backfills later.
- The cloud dashboard shows naira per hour per circuit and provides remote on/off.
- Unit bill of materials: about ₦60,900; unit price about ₦61,000 today, moving toward ₦45,000 at volume.

## Status

- Working prototype (Gen 02), installed and running on live circuits at FUTO (Federal University of Technology, Owerri).
- Readings validated against the utility meter and a clamp meter; overload and offline logging tested.
- Top 10 national finalist, USPF Changemaker Challenge 2026 (2,937 applications); incubation programme from January 2027.
- Next: custom PCB, tooled enclosure, 25-unit FUTO pilot.

## Team

- **Angel Chinemerem Ezeahurukwe** — Founder & CEO. Strategy, partnerships, system integration.
- **Awele Ugbah** — Co-founder, Hardware & Firmware. Sensing, relay logic, telemetry.
- **Praise Amaefule** — Co-founder, Systems Design. Cloud dashboard, analytics.
- **Bright Amobi** — Co-founder, CAD/CAM & Research. Enclosure design, manufacturability.

## Founder profile

**Angel Chinemerem Ezeahurukwe** is a Mechatronics Engineering undergraduate at the Federal University of Technology, Owerri (FUTO), graduating in 2027. She is Founder and CEO of GridSense Ltd, where she leads strategy, partnerships, system integration and hardware assembly. She has served as Vice Chair of IEEE Women in Engineering, FUTO Student Branch (since October 2024) and has volunteered with Hack4Futo. Her interests are in mechatronics, AI/robotics, renewable energy and hardware for development. Contact: angelce0303@gmail.com | gridsense01@gmail.com | +234 903 845 9292.

## Demo and documents

- Demo video (45 seconds): https://youtu.be/gpyV91jaDiU
- Pitch deck (PDF): https://gofile.io/d/iihDgnOY
- Technical overview and bill of materials (PDF): https://gofile.io/d/Zcxuo3Oj
- Supporting evidence: prototype photos, validation and system documentation (PDF): https://gofile.io/d/nxm6pOMx

## Contact

GridSense Ltd, Owerri, Imo State, Nigeria  
angelce0303@gmail.com | gridsense01@gmail.com | +234 903 845 9292
