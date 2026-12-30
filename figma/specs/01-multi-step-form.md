# Spec 01 · Multi-Step Form (Bottom Sheet Wizard > 1 Langkah)

Pedoman resmi untuk semua form bertahap di **Kasbit** (contoh: Tambah Kantong 2 Langkah, Setup Siklus, Wizard Budgeting).

- **Figma Board**: `📐 Global Specs & Component Rules` (`174:2`) — `Spec 01` (`174:23`)
- **Komponen Terkait**: `10 · BottomSheetHeader` (`79:461`), `01 · KasbitButton` (`50:307`), `25 · ConfirmDialog` (`132:602`), `24 · ToastBanner` (`132:552`)
- **Dipakai di**: `📱 02 · Wallets & Kantong` (Flow 02), `📱 04 · Budgeting & Distribusi`, Onboarding

## 1. Struktur & Indikator Langkah
- Wajib menampilkan subtitle progres **`Langkah X dari N`** di `10 · BottomSheetHeader` (di atas judul).
- Batas ideal **2–3 langkah**; jika > 3 langkah, pecah menjadi layar penuh atau kelompokkan field.
- Transisi antar langkah berlangsung di *container* sheet yang sama (slide horizontal `220ms`, tanpa tutup-buka scrim).
- Judul setiap langkah wajib spesifik menyebut aksi langkah tersebut (mis. `"Pilih Peran Kantong"`, lalu `"Detail Kantong Tracked"`).

## 2. Navigasi: Lanjut, Kembali & Hardware Back
- **Langkah 1**: hanya **1 tombol full-width `Lanjut`** (`Primary Large`); dilarang menampilkan tombol `Kembali`.
- **Langkah 2..N**: **2 tombol sejajar** — `Outline` **`Kembali`** (`HUG`) di kiri + `Primary` **`Lanjut` / `Simpan`** (`FILL`) di kanan.
- **Android Back di Langkah 1**: sama dengan `Tutup` (langsung tutup jika *clean*, tampilkan `ConfirmDialog` buang draft jika *dirty*).
- **Android Back di Langkah 2..N**: **mundur ke Langkah `X-1`** (bukan langsung menutup seluruh wizard).
- **Ketuk `Tutup` / Tap Scrim / Swipe Down**: menutup seluruh wizard dengan konfirmasi bila ada minimal 1 field *dirty*.

## 3. Persistensi Draft & Reset Cabang
- Saat mundur via `Kembali` (Langkah 2 ke 1), nilai field Langkah 2 tetap tersimpan di memori sementara selama pilihan cabang Langkah 1 tidak berubah.
- Jika pilihan cabang di Langkah 1 diubah (mis. `Tracked` ke `Vault`), field khusus cabang lama **wajib direset** agar tidak ada data yatim.
- Saat wizard ditutup penuh (berhasil simpan atau klik `Buang`), seluruh state wizard wajib dibersihkan total.

## 4. Validasi Per Langkah & Tombol Disabled
- Validasi bersifat **step-gated**: tombol `Lanjut` / `Simpan` wajib `State=Disabled` sampai seluruh field wajib di langkah aktif valid.
- Validasi teks berjalan *on-blur* dan *re-validate* real-time saat diketik ulang agar error merah segera hilang.
- Jika user mengetuk area tombol disabled: tetap di langkah aktif, tandai field error (border `red60` + ikon `!` + pesan), scroll ke error pertama + `HapticFeedback.lightImpact`.

## 5. Sub-Sheet di Dalam Wizard
- Picker (`Bank / Penyedia`, `Pilih Kantong`) dan `18 · CalculatorNumpad` membuka sub-sheet di atas wizard tanpa menutup atau mereset langkah aktif.
- Hardware Back atau `Tutup` di sub-sheet hanya menutup sub-sheet dan mengembalikan fokus ke langkah wizard asal.
- Memilih opsi atau menekan `Simpan` di Kalkulator langsung mengisi field & mengevaluasi ulang status tombol CTA.

## 6. Submit Atomik & Outcome
- Hanya langkah terakhir yang menulis ke DB lokal (SQLite/Drift) dalam satu transaksi atomik; langkah sebelumnya murni di memori.
- Kunci tombol submit selama transaksi DB berlangsung (anti *double-tap* / duplikasi record).
- Setelah sukses: tutup seluruh sheet otomatis, arahkan ke tab tujuan bila relevan, tampilkan `24 · ToastBanner` (`Success`) selama `4 detik`. Tombol Back tidak boleh membuka ulang wizard.
