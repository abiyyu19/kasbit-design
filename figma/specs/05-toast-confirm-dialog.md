# Spec 05 · ToastBanner & ConfirmDialog

Aturan baku notifikasi mengambang (`auto-dismiss 4 detik` + *Undo atomik*) dan dialog konfirmasi aksi destruktif / form *dirty*.

- **Figma Board**: `📐 Global Specs & Component Rules` (`174:2`) — `Spec 05` (`178:491`)
- **Komponen Terkait**: `24 · ToastBanner` (`132:552`), `25 · ConfirmDialog` (`132:602`)

## 1. ToastBanner · Durasi & Posisi
- Tampil mengambang `12px` di atas `BottomNavBar` (margin horizontal `16px`), tidak menutupi tab navigasi.
- Durasi default **`4 detik`** (*auto-dismiss*), dapat digeser turun (*swipe-down*) kapan saja.
- Hanya `1` Toast tampil sekaligus (Toast baru menggantikan yang lama).

## 2. Aksi Urungkan (Undo Atomik)
- Dipakai untuk mutasi & arsip yang reversibel.
- Menekan **`Urungkan`** dalam jendela `4 detik` membatalkan transaksi DB lokal secara atomik dan mengembalikan UI ke kondisi semula.

## 3. ConfirmDialog · Wajib & Back
- Wajib dipakai untuk semua aksi destruktif (`Arsipkan`, `Hapus`) dan keluar dari form *dirty* (`"Buang perubahan?"`).
- Hardware Back dan tap scrim luar sama dengan menekan **`Batal`** (tidak pernah mengeksekusi aksi destruktif).
