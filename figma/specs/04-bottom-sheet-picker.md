# Spec 04 · Bottom Sheet, Picker & Scrim

Aturan hierarki layer, backdrop scrim, gesture swipe, serta pola Picker preset lokal + tambah custom.

- **Figma Board**: `📐 Global Specs & Component Rules` (`174:2`) — `Spec 04` (`178:406`)
- **Komponen Terkait**: `10 · BottomSheetHeader` (`79:461`), `26 · PickerOptionRow` (`152:540`), `22 · EmptyState` (`132:454`)

## 1. Hierarki Layer & Hardware Back
- Urutan tutup dari paling atas: **`ConfirmDialog`** → **Sub-Sheet (`Picker` / `Kalkulator`)** → **`Bottom Sheet`** → **Root Tab**.
- Setiap Bottom Sheet wajib menampilkan backdrop layar riil + scrim hitam `50%` dengan jarak atas minimal `72px` dari atas layar.

## 2. Pola Picker Preset + Custom
- Daftar preset disimpan lokal (100% *offline-first*). Gunakan `Search` + `FilterChip` kategori bila opsi > 6.
- Jika pencarian tidak ketemu, tampilkan `22 · EmptyState (Compact)` dengan CTA **`+ Gunakan <Query>`** ke form Custom lokal.

## 3. Gesture Swipe, Scrim & Scroll
- Drag handle atas mendukung *swipe-down* untuk menutup; saat isi sheet bisa di-scroll, scroll list diprioritaskan lebih dulu.
- Form *clean* langsung tutup; form *dirty* wajib memicu `ConfirmDialog` (`Spec 05`).
