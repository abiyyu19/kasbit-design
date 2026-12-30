---
name: kasbit-figma-design
description: "Standar baku desain Figma & Component Library Kasbit (pedoman: KasbitButton). Gunakan setiap kali membuat, mengaudit, atau memodifikasi komponen maupun layar fitur di file Figma Kasbit (moDlz1gQAzIfWD2WTWmFLR)."
---

# Kasbit Figma Design Standard (Project-Specific)

Referensi **aset spesifik Kasbit** (`moDlz1gQAzIfWD2WTWmFLR`, team `Bitterbuilt`). Untuk standar umum UI/UX, anatomi benchmark komponen, Flow-Based Main+Branch, Local-First States, & gotcha teknis `use_figma`, ikuti global skill **`figma-mobile-design-system`** (`~/Documents/project/agent-skills/figma-mobile-design-system`).

## 1. Informasi File & Struktur Halaman

- **File URL**: https://www.figma.com/design/moDlz1gQAzIfWD2WTWmFLR
- **File Key**: `moDlz1gQAzIfWD2WTWmFLR`
- **Akun Resmi Figma**: `mhmdabiyyu19@gmail.com` (Team `Bitterbuilt` — verifikasi via `whoami` jika terjadi error akses)
- **Daftar Halaman**:
  - `🧩 Components` (`5:2`) — Library utama & `Live Instances Preview`
  - `📐 Global Specs & Component Rules` (`174:2`) — **6/6 Global Specs aktif** (Board `174:3`, 79 live instances: `Spec 01–06`) & companion docs di `figma/specs/`
  - `📱 01 · Dashboard & Siklus` (`1:213`)
  - `📱 02 · Wallets & Kantong` (`52:110`) — *Overview & Index `122:788` + **7 Figma Section (Main + Branch disatukan, Grid 2 Kolom)** · 21 Baris Alur · 69 layar · 20 Spec Card + 1 Matriks 6 Arah + 1 Module Spec Banner `178:8463` · 85 hyperlink internal*
  - `📱 03 · Quick Add Transaksi` (`52:111`)
  - `📱 04 · Budgeting & Distribusi` (`68:83`) — *Componentized* (showcase `79:2078`)

---

## 2. Benchmark & `SPEC_MAP` Hyperlinks Kasbit

- **Pedoman `COMPONENT_SET`**: `01 · KasbitButton` (`6:4` / `50:307`) di `🧩 Components` (`5:2`), mengikuti anatomi section standar di global skill **`figma-mobile-design-system`**.
- **Peta Hyperlink `📐 Global Specs & Component Rules` (`174:2`)**:
  - `Board=174:3`, `Spec 01=174:23`, `Spec 02=178:47`, `Spec 03=178:140`, `Spec 04=178:406`, `Spec 05=178:491`, `Spec 06=178:554`
  - Gunakan `setRangeHyperlink(start, end, { type: 'NODE', value: id })` + `UNDERLINE` dua arah dari board fitur ke `174:2`.

---

## 3. Design Tokens & Cara Binding yang Aman

> **PENTING:** Selalu resolve variabel lokal menggunakan `await figma.variables.getLocalVariablesAsync()` yang di-map berdasarkan **`v.name`** — jangan menulis ID mentah tanpa prefix `VariableID:` (itu menyebabkan `null` → fill hitam & padding hilang).

### Koleksi `Kasbit Colors` (`VariableCollectionId:1:2`)
- **Brand**: `brand10`, `brand20`, `brand30`, `brand40`, `brand50`, `brand60`, `brand70`, `brand80`, `brand90`, `brand100`
- **Green**: `green10`, `green30`, `green60`, `green70`, `green90`
- **Red**: `red10`, `red30`, `red60`, `red70`, `red90`
- **Yellow**: `yellow10`, `yellow30`, `yellow60`, `yellow70`, `yellow90`
- **Blue**: `blue10`, `blue30`, `blue60`, `blue70`, `blue90`
- **Neutral**: `white`, `grey10`, `grey20`, `grey30`, `grey50`, `grey60`, `grey80`, `grey100`

### Koleksi `Kasbit Spacing & Radius` (`VariableCollectionId:4:2`)
- **Spacing**: `spacing/space0` (2), `spacing/space1` (4), `spacing/space2` (8), `spacing/space3` (12), `spacing/space4` (16), `spacing/space6` (24), `spacing/space8` (32), `spacing/space10`, `spacing/space12`
- **Radius**: `radius/none`, `radius/sm`, `radius/md` (8), `radius/ml` (12), `radius/lg` (16), `radius/xl` (32), `radius/full` (9999)

### Tipografi (`Inter`)
- **Style name terverifikasi**: `'Regular'`, `'Medium'`, **`'Semi Bold'` (pakai spasi!)**, `'Bold'`.
- **Local Text Styles**:
  - `Money / Hero Amount` (`S:e10e89a0452a1566c0ad59828f147af61a87b246,`)
  - `Heading / Page Title` (`S:3829fe932a1335af92cb6fbe1f13f0bca01228bc,`)
  - `Heading / Section Title` (`S:a50b1360407b2f3284d387d19818d137e9c96f09,`)
  - `Body / SemiBold` (`S:d87f31f107633871d6970ad1a2a50555896fd0cb,`)
  - `Body / Regular` (`S:635b8c8ee60f0315c7e44d1d864f4361a43493b1,`)
  - `Label / Medium` (`S:356aab3b793b931922c96ac82cd809b6e7d46986,`)
  - `Label / Caption` (`S:3151ed5ae379707c62edfd818b0f20ae3f345a8a,`)

---

## 4. Inventaris Component Set (`🧩 Components`, Page `5:2`)

| # | Nama Component Set | Node ID | Varian & Property Kunci |
| :--- | :--- | :--- | :--- |
| 01 | `KasbitButton` *(Benchmark)* | `50:307` | 45 varian (`Style`, `State`, `Size`) · `Label#50:0`, `Show Prefix Icon#50:46`, `Show Suffix Icon#50:92` |
| 02 | `FilterChip` | `45:231` | 8 varian (`Size`, `State`) · `Label#45:0`, `Show Leading#45:9` (default `false`), `Show Trailing#45:18` (**satu gaya tunggal minimalis tanpa ikon centang**: `Selected` = solid `brand90` + teks putih, `Unselected` = `white` + border `grey30`) |
| 03 | `StatusBadge` | `45:276` | 10 varian (`Status`, `Size`) · `Show Icon#45:27` |
| 04a | `KasbitInput / Text` | `46:150` | 10 varian · `Label#46:0`, `Value#46:11`, `Supporting Text#46:22`, `Show Supporting#46:33` |
| 04b | `KasbitInput / Select` | `46:231` | 5 varian · `Label#46:44`, `Value#46:50`, `Meta#46:56`, `Show Dot#46:62`, `Show Meta#46:68` |
| 04c | `KasbitInput / AmountHero` | `46:289` | 5 varian · `Label#46:74`, `Amount#46:80` |
| 04d | `KasbitInput / Currency` | `46:347` | 5 varian · `Label#46:86`, `Amount#46:92` |
| 04e | `KasbitInput / Search` | `46:387` | 4 varian · `Query#46:98`, `Show Clear#46:103` |
| 05 | `TransactionRow` | `46:470` | 4 varian (M3 72dp two-line list item) |
| 06 | `BudgetProgressRow` | `46:496` | 3 varian (`Health`: `Safe`/`Warning`/`OverBudget`) · `Category#46:133`, `Percent#46:137`, `Supporting#46:141` |
| 07 | `BottomNavBar` | `52:109` | 3 varian (`ActiveTab`: `Home`/`Wallets`/`Budget`) |
| 08 | `MobileStatusBar` | `54:89` | 3 varian (`Theme`: `Light`/`Dark`/`Immersive` transparan) · `Time#54:0` |
| 09 | `SegmentedTabs` | `79:410` | 9 varian (`Tabs=2/3/4`, `Active`) · `Tab 1#79:0`, `Tab 2#79:6`, `Tab 3#79:12`, `Tab 4#95:6` (track `grey20` + border `grey30` + divider + pill aktif **`brand90` solid + teks putih**) |
| 10 | `BottomSheetHeader` | `79:461` | 2 varian (`HasSubtitle`) · `Subtitle#79:18`, `Title#79:21` (embed `KasbitButton` `"Tutup"`) |
| 11 | `WalletRow` | `79:529` | 3 varian (`Role`: `Tracked`/`TrackedTalangan`/`Untracked`) · `Initials#79:24`, `Name#79:28`, `Badge#79:32`, `Show Badge#79:36`, `Subtitle#79:40`, `Amount#79:44`, `Action Label#79:48`, `Show Action#79:52` |
| 12 | `VaultGoalCard` | `79:632` | 6 varian (`Layout`, `Tone`) · `Title#79:56`, `Note#239:0`, `Show Note#239:7`, `Amount#79:63`, `Percent#79:70`, `Target#79:77` |
| 13 | `RoleSelectCard` | `79:717` | 6 varian (`Role`, `State`) · `Title#79:84`, `Tag#79:91`, `Description#79:98` |
| 14 | `RadioOptionCard` | `79:759` | 2 varian (`State`) · `Title#79:105`, `Subtitle#79:108`, `Show Subtitle#79:111` |
| 15 | `BudgetAllocationRow` | `79:884` | 3 varian (`Role`) · `Name#79:114`, `Destination#79:118`, `Amount#79:122`, `Percent#79:126` |
| 16 | `DistributionCard` | `79:950` | 2 varian (`State`) · `Step#79:130`, `Title#79:133`, `Breakdown#79:136`, `Impact#79:139`, `Amount#79:142` |
| 17 | `CalculatorKey` | `79:999` | 5 varian (`Tone`) · `Label#79:145` |
| 18 | `CalculatorNumpad` | `79:1167` | 2 varian (`Mode`) · `Expression#79:151`, `Result#79:154` |
| 19 | `TopAppBar` | `107:429` | 6 varian (`HasSubtitle`, `Trailing=None/Chip/Action`) · `Title#107:0`, `Subtitle#107:7`, `Trailing Label#112:9`, `Show Back#212:0` (borderless transparan, teks putih, chevron vector) |
| 20 | `ImmersiveButton` | `112:778` | 4 varian (`Style=SolidWhite/Glass`, `Size=Medium/Small`) · `Label#112:16` (`radius/full` pill, khusus Immersive Top Canvas) |
| 21 | `InfoBanner` | `120:417` | 3 varian (`Tone=Info/Warning/Success`) · `Title#120:0`, `Body#120:4` (`radius/lg` 16dp) |
| 22 | `EmptyState` | `132:454` | 4 varian (`Size=Full/Compact`, `Tone=Neutral/Error`) · `Title#132:0`, `Description#132:5`, `Action Label#132:10`, `Show Action#132:15` |
| 23 | `SkeletonCard` | `132:509` | 4 varian (`Type=WalletRow/VaultWide/VaultCompact/TransactionRow`) |
| 24 | `ToastBanner` | `132:552` | 3 varian (`Tone=Success/Error/Info`) · `Message#132:20`, `Action Label#132:24`, `Show Action#132:28` |
| 25 | `ConfirmDialog` | `132:602` | 2 varian (`Tone=Destructive/Primary`) · `Title#132:32`, `Description#132:35`, `Cancel Label#132:38`, `Confirm Label#132:41` |
| 26 | `PickerOptionRow` | `152:540` | 4 varian (`State=Default/Selected`, `Kind=Provider/Wallet`) · `Initials#152:0`, `Title#152:5`, `Subtitle#152:10`, `Show Subtitle#152:15`, `Badge#152:20`, `Show Badge#152:25`, `Trailing#152:30`, `Show Trailing#152:35` |

---

## 5. Aturan Visual & Domain Khusus Kasbit

*(Aturan umum Material 3, Component-First, Flow-Based Main+Branch, Local-First States, & gotcha teknis `use_figma` berada di global skill **`figma-mobile-design-system`**.)*

- **Tema & Bahasa**: Font `Inter` (`Regular`, `Medium`, **`Semi Bold`**, `Bold`), gradien Hero Navy (`#163B59 → #24567E → #326E9C`), Bahasa Indonesia, `0` panah (`→`/`←`).
- **Batas Domain Modul**: **Wallets** khusus aset pribadi (`Tracked`, `Untracked/Jatah`, `Vault`); **Hutang, Cicilan, & Kewajiban** dipisah ke modul sendiri.
- **Tag 1 Pintu & Subtitle Wallets**: 3 Tag `Tracked` (`Operasional | Utama | Gaji`) diatur 1 pintu di Wallets (Budgeting hanya membaca tag `Gaji`); badge semua `Untracked` seragam **`Jatah`**; `Catatan Singkat` (opsional, maks. 40 kar) seragam untuk **semua 3 peran** (`Tracked`, `Jatah`, `Vault`) — tampil sebagai subtitle `WalletRow` / `VaultGoalCard` / `TopAppBar` Detail atau *Smart Fallback* resmi tanpa mengulang `"· Tracked"` / `"· Untracked"`.
- **Saldo Endapan & Biaya Admin**: `Saldo Endapan` opsional khusus `Tracked` (`Saldo Tersedia = max(0, Saldo - Endapan)`); Biaya Admin minimalis tanpa label jalur transfer (`"Gratis Rp 0"` / `"Rp X"`) + split record kategori `Biaya Admin` via `transfer_id` untuk Undo atomik.
- **Pedoman Flow Page**: `📱 02 · Wallets & Kantong` (`52:110`, Overview & Index `122:788` + 7 Section Grid 2 Kolom, 21 baris alur · 69 layar · 85 hyperlink internal).
