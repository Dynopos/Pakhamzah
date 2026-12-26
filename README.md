# Pak Hamzah Cafe (PHC)

Laman menu dan order online. Pelanggan pilih menu, kemudian pesanan dibuka dalam WhatsApp.

## Fail
- `index.html`: keseluruhan laman
- `gambar/`: logo dan foto menu

## Cara ubah
Buka `index.html` dan cari **UBAH DI SINI SAHAJA**.

| Perkara | Tempat |
|---|---|
| Nombor WhatsApp | `whatsapp:'60123456789'` |
| Alamat dan Google Maps | `alamat`, `peta` |
| Waktu buka (24 jam) | `buka:18.5, tutup:23.5` (18.5 = 6.30 petang) |
| Hari tutup | `hariTutup:[3,4]` (0 Ahad ... 6 Sabtu) |
| Tarikh akhir cabutan bertuah | `cabutanTamat` |
| Grill cuti | `cuti:['grill']` |
| Seluruh kafe cuti | `cuti:['semua']` |
| Harga menu | `h:12.9` (`h:null` = "Tanya harga") |
| Tukar gambar | letak fail dalam `gambar/`, ubah `foto` |

## Menu
Harga dan gambar diambil daripada PDF MENU PHC (Ogos 2026). Kod kategori untuk `cuti`: grill, asam, ckt, sushi, jepun, satay, bakso, roti, cemilan, manis, minum, chiller.

## Belum ada harga
Teppanyaki Udang dan Mee Kari Telur Puyuh (`h:null`).
