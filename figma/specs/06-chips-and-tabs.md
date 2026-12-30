# Spec 06 · FilterChip & SegmentedTabs

Satu gaya selection minimalis **tanpa ikon centang** untuk seluruh filter, opsi form, dan tab switcher utama.

- **Figma Board**: `📐 Global Specs & Component Rules` (`174:2`) — `Spec 06` (`178:554`)
- **Komponen Terkait**: `02 · FilterChip` (`45:231`), `09 · SegmentedTabs` (`79:410`)

## 1. Kapan FilterChip vs SegmentedTabs
- **`09 · SegmentedTabs`**: khusus switcher halaman/view utama (`2–4` opsi tetap, full-width, tepat `1` selalu aktif).
- **`02 · FilterChip`**: untuk filter kategori di Picker/list dan pilihan opsi di dalam form (`Tag Kantong`, `Warna`, `Kategori`).

## 2. Gaya Tunggal Minimalis (`02 · FilterChip`)
- Hanya `1` gaya di seluruh Kasbit:
  - `Selected`: solid `brand90` + teks `white` Semi Bold.
  - `Unselected`: `white` + border `grey30` + teks `grey80` Medium.
- Tanpa ikon centang (`Show Leading = false` default) agar bersih dan tidak ramai.

## 3. Perilaku Wrap & State Sesi
- Baris `FilterChip` memakai gap `8px`; bila melebihi `358px`, gunakan scroll horizontal (bar filter) atau `wrap` (opsi form).
- `SegmentedTabs` mengingat tab terakhir selama sesi aktif dan reset ke tab `1` saat aplikasi dibuka ulang.
