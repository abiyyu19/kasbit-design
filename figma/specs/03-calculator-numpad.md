# Spec 03 · CalculatorNumpad (`+ − × ÷`)

Pengganti keyboard angka & tombol stepper (`−`/`+`) untuk seluruh input nominal `Rp` di **Kasbit**.

- **Figma Board**: `📐 Global Specs & Component Rules` (`174:2`) — `Spec 03` (`178:140`)
- **Komponen Terkait**: `18 · CalculatorNumpad` (`79:1167`), `17 · CalculatorKey` (`79:999`)

## 1. Mode
- **`Mode=Simple`**: Untuk input 1 angka langsung (mis. Saldo Awal, Biaya Admin).
- **`Mode=Expression`**: Untuk hitung langsung (mis. pecahan Cash Dompet, target Vault 12 bulan, split budget).

## 2. Batas Angka & Operator
- Bilangan bulat `0` sampai `999.999.999.999` (max `12` digit, tanpa desimal).
- Shortcut `+50rb`, `+100rb`, `+500rb`, `+1jt` langsung menjumlah ke nilai aktif.
- Operator beruntun (mis. `+` lalu `×`) mengganti operator terakhir; tekan `=` mengevaluasi tanpa menutup kalkulator.

## 3. Edge Case & Perhitungan
- Pembagian `÷ 0` ditolak dengan pesan inline `"Tidak bisa bagi 0"` (nilai sebelumnya tetap aman).
- Hasil negatif otomatis dibulatkan ke `Rp 0`.
- Hasil pecahan (mis. `100.000 ÷ 3`) dibulatkan ke bilangan bulat terdekat (*round half up*).

## 4. Navigasi Simpan, Tutup & Back
- Ketuk **`Simpan`**: evaluasi ekspresi terakhir (jika ada), terapkan ke field induk, lalu tutup kalkulator.
- Ketuk **`Tutup` / Hardware Back / Tap Scrim**: batalkan input & kembalikan nilai field sebelumnya tanpa konfirmasi.
