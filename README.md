# P&ID Interactive Reading Lab | مختبر قراءة مخططات P&ID التفاعلي

An interactive, bilingual (Arabic RTL / English LTR) web platform for learning and inspecting industrial **P&ID (Piping & Instrumentation Diagrams)** based on **ISA-5.1** standards.

## Key Features
- **Interactive Built-in Separator & Heat Exchanger Unit (`V-101`)**: 15 clickable symbols (transmitters, DCS controllers, control valves, safety valve `PSV-101`, heat exchanger, separator, pump) with animated process & `4–20mA / HART` / `3–15 PSI` signal flow.
- **Upload Your Own P&ID (`PNG / JPG / WebP / SVG`)**:
  - Automatic client-side **OCR** scanner with graphics isolation (`2x2` overlapping high-res tiles) that detects numbered and unnumbered ISA-5.1 tags and turns them into transparent clickable hit-zones.
  - Optional **Gemini AI Vision Analysis** (Bring Your Own Key — stored locally in browser `localStorage` only) for detecting both labeled and unlabeled valves, tanks, pumps, and transmitters.
  - Manual click-to-pin tagging, zoom controls, reset/upload new diagram, and JSON export.
- **Quick ISA-5.1 Tag Decoder**: Instantly decode any tag (e.g., `PT-204`, `FCV-101`, `PSV-10`, `SDV-201`).
- **Custom Quiz Engine**: Built-in 5-question quiz + add your own questions + import from `TXT / JSON / CSV / PDF`.

## Built By
**Alwan Abdullah Al-Kathiri** — Instrumentation & Process Control Technician | Network Systems Specialist
