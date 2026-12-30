# Kasbit — UI/UX Design & Prototypes

Repositori desain **Kasbit** (`com.bitterbuilt.kasbit`) yang menyimpan **prototipe Hi-Fi HTML** serta dokumentasi acuan **Figma Design System** sebelum implementasi di Flutter.

## Tautan & Acuan Utama

| Sumber | Lokasi |
| :--- | :--- |
| **Figma Design System** | [Kasbit — UI/UX Design](https://www.figma.com/design/moDlz1gQAzIfWD2WTWmFLR) (Team `Bitterbuilt`) |
| **Design Tokens Flutter** | `../mobile/lib/app/style/` (`ColorPalette`, `AppSpacing`, `AppCornerRadius`, `AppFontSize`) |
| **Sprint & Status Layar** | Notion (`Kasbit — Product & Engineering Hub` → `UI/UX Screens & Flows`) |
| **Aturan Agent (Auto-Load)** | [AGENTS.md](./AGENTS.md) |
| **Standar Detail Figma (Skill)** | [SKILL.md](./.agents/skills/kasbit-figma-design/SKILL.md) |

## Prinsip Visual Kasbit (Ringkasan)

Aturan lengkap & guardrail teknis hidup di [AGENTS.md](./AGENTS.md), [SKILL.md](./.agents/skills/kasbit-figma-design/SKILL.md), dan [figma/specs/README.md](./figma/specs/README.md).

- **Material 3 + Component-First**: Grid 4px, font `Inter`, 100% live `INSTANCE` & variable bindings (pedoman: `01 · KasbitButton`).
- **Arah 2 (Immersive Top Canvas)**: Gradien Navy di Hero + `20 · ImmersiveButton`, **Rising Content Sheet** `grey10`, `09 · SegmentedTabs` aktif `brand90`.
- **Minimalis & Satu Pintu**: `0` panah (`→`/`←`), `CalculatorNumpad` tanpa stepper, `FilterChip` 1 gaya tanpa centang, tag diatur 1 pintu di modul pemiliknya.
- **Flow-Based + Local-First States**: Main + Branch + Empty/Validasi/Confirm/Toast/Arsip + DRY Spec hyperlinks.

## Struktur Halaman Figma

| Halaman | Status | Cakupan |
| :--- | :--- | :--- |
| `🧩 Components` | Aktif | 31 `COMPONENT_SET` (`01 · KasbitButton` – `26 · PickerOptionRow`) |
| `📐 Global Specs & Component Rules` | Aktif (6/6) | Aturan perilaku global per komponen/pola (`Spec 01–06` — lihat [figma/specs/README.md](./figma/specs/README.md)) |
| `📱 01 · Dashboard & Siklus` | Pending Audit | Dashboard siklus gajian & ringkasan cashflow |
| `📱 02 · Wallets & Kantong` | 7 Section (Main + Branch) | Overview & Index + 7 Section Grid 2 Kolom · 20 Baris Alur · 64 layar + DRY Ref ke `Spec 01–06` |
| `📱 03 · Quick Add Transaksi` | Pending Audit | Bottom sheet tambah transaksi cepat |
| `📱 04 · Budgeting & Distribusi` | Componentized | Alokasi, Checklist Hari Gajian, Pantau, Kalkulator Nominal |

## Struktur Folder

- `figma/` — Dokumentasi & Global Specs Figma (`figma/specs/01–06`).
- `web/` — Prototipe Hi-Fi HTML/CSS & konfigurasi nginx (`web/01_dashboard.html`, `web/02_wallets.html`, `web/03_quick_add.html`).
- `AGENTS.md` & `.agents/` — Guardrail & skill khusus Kasbit (di root agar auto-load).

## Daftar Prototipe HTML (`web/`)

1. `web/01_dashboard.html` — Dashboard Siklus Gajian
2. `web/02_wallets.html` — Wallets & Sub-Kantong
3. `web/03_quick_add.html` — Quick Add Transaksi (Bottom Sheet)

*(Prototipe lanjutan seperti Budgeting, Hutang/Cicilan, dan Rencana dirancang langsung di Figma.)*
