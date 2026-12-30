# Kasbit Design — Agent Guidelines

Dokumen ini **otomatis dimuat** pada setiap sesi baru di workspace `kasbit/design` (`com.bitterbuilt.kasbit`).

## Aturan Wajib Sebelum Mengubah Figma
- Standar umum UI/UX, Component-First, Immersive Top Canvas, Flow-Based Main+Branch, Local-First States, & teknis `use_figma` mengikuti global skill **`figma-mobile-design-system`** (repo: `~/Documents/project/agent-skills/figma-mobile-design-system`).
- Setiap kali diminta membuat, mengaudit, atau memodifikasi komponen maupun layar di Figma **Kasbit** (`moDlz1gQAzIfWD2WTWmFLR`), **WAJIB baca skill `.agents/skills/kasbit-figma-design/SKILL.md` terlebih dahulu** (bersama `figma-use` serta `figma-generate-library` / `figma-generate-design`).

## Guardrail Khusus Kasbit (Non-Negotiable)
1. **Aset & Token Kasbit**: 100% live instances dari `🧩 Components` (`5:2`, pedoman: `01 · KasbitButton`, `50:307`), semua warna/spacing/radius ter-bind ke variabel lokal `Kasbit Colors` & `Kasbit Spacing & Radius`, font `Inter` (*Tabular Figures* untuk `Rp`), Bahasa Indonesia, **0 panah (`→` / `←`)**.
2. **Arah 2 Kasbit**: Gradien Navy (`#163B59 → #24567E → #326E9C`) + `MobileStatusBar (Theme=Immersive)` + borderless `19 · TopAppBar` + **`20 · ImmersiveButton`** (`SolidWhite` + `Glass`) di dalam Hero, Rising Sheet `grey10` (`topRadius: 26dp`), `09 · SegmentedTabs` aktif `brand90` solid, `02 · FilterChip` 1 gaya tanpa centang.
3. **Batas Domain & Satu Pintu Kasbit**:
   - **Wallets** khusus aset pribadi (`Tracked`, `Untracked/Jatah`, `Vault`); **Hutang, Cicilan, & Kewajiban** dipisah ke modul tersendiri.
   - 3 Tag `Tracked` (`Operasional | Utama | Gaji`) diatur **1 pintu** di Wallets; Budgeting hanya membaca.
   - Biaya admin minimalis tanpa label jalur transfer (`"Gratis Rp 0"` / `"Rp X"`).
   - Subtitle `WalletRow` bersumber dari input opsional `Catatan Singkat` (maks. 40 kar) atau *Smart Fallback* resmi tanpa mengulang `"· Tracked"` / `"· Untracked"`.
4. **DRY Specs & Verifikasi Visual**: Referensikan `📐 Global Specs & Component Rules` (`174:2`, `Spec 01–06`) via hyperlink internal dua arah tanpa mengulang aturan global, dan wajib jalankan `get_screenshot` setelah setiap perubahan Figma.
