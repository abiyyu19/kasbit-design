# Spec 02 · KasbitInput (Base Rules + Kontrak Override Per Field)

Aturan dasar tampilan & validasi seluruh komponen input di **Kasbit** (`04a`–`04e`), dipisahkan menjadi **Layer A (Global)** dan **Layer B (Override Wajib Per Field)**.

- **Figma Board**: `📐 Global Specs & Component Rules` (`174:2`) — `Spec 02` (`178:47`)
- **Komponen Terkait**: `04a · KasbitInput / Text` (`46:150`), `04b · Select` (`46:231`), `04c · AmountHero` (`46:289`), `04d · Currency` (`46:347`), `04e · Search` (`46:387`)

## Layer A · Aturan Dasar (Berlaku untuk Semua Input)
- **State visual seragam**: `Default` (`grey30`), `Focused` (`brand60` 1.5px), `Filled`, `Error` (`red60` + ikon `!`), `Disabled` (`grey10`).
- **No Premature Error**: Dilarang menampilkan border error merah saat form baru pertama dibuka sebelum user berinteraksi.
- **Trim otomatis**: Spasi awal & akhir otomatis di-*trim* saat simpan (kecuali catatan multi-baris).
- **Siklus validasi & haptic**: Validasi teks berjalan *on-blur*, lalu *re-validate* real-time saat mengetik ulang agar error segera hilang. Tombol submit wajib `Disabled` saat ada error; ketuk area disabled memindahkan fokus ke error pertama + `HapticFeedback.lightImpact`.
- **Pesan error**: Wajib spesifik dan memberi solusi (bukan `"Input tidak valid"`).

## Layer B · Kontrak Override Per Field (Wajib di Halaman Fitur)
Min/max karakter, karakter yang diizinkan, dan aturan unik **tidak diseragamkan kaku** karena tiap field berbeda konteks.

### Preset Rekomendasi
| Tipe Field | Batas & Format |
| :--- | :--- |
| `Short Name` (Nama Kantong / Pos) | Wajib, `1–30` kar, trim, unik *case-insensitive* |
| `Short Note` (Catatan Singkat) | Opsional, `0–40` kar, 1 baris, trim, kosong = *Smart Fallback* |
| `Custom Provider` | Wajib, `2–24` kar, ringkas spasi ganda |
| `Initial / Code` | Wajib, `1–2` kar, uppercase `A–Z` / `0–9` |
| `Search Query` | Opsional, `0–40` kar, *debounce* `150ms` |
| `Note / Memo` | Opsional, `0–120` kar, multi-baris |
| `Currency Rp` | Integer `0`–`999.999.999.999` (max `12` digit, tanpa desimal, *Tabular Figures*, via `CalculatorNumpad`) |
| `Select` | Buka Picker Sheet (`Spec 04`); dilarang dropdown native sempit bila opsi > 4 |

### Format Penulisan di `Spec & Perilaku` Fitur
Tulis ringkas: `Ref Global: Spec 02` lalu daftarkan hanya override-nya:
```text
Field: [Wajib/Opsional], [Min–Max], [Aturan Khusus]
```
