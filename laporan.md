# Laporan Praktikum 1–3: Agentic AI (LibFlow AI)

**Nama:** Ayu Seftiani  **NIM:** 24090116  **Kelas:** 5A

Model yang digunakan: `openai/gpt-oss-120b` melalui Groq (pengganti DeepSeek/SumoPod pada modul).
Penggunaan AI: kode latihan dan draf laporan dibantu asisten AI (Claude).

## Praktikum 1: Menjalankan dan Mengamati Agen

| Skenario | Tool (berurutan) | Iterasi | Token | Latensi |
|---|---|---|---|---|
| A. Pinjam normal | get_member_status → search_books → borrow_book | 4 | 6.694 | 6279 ms |
| B. Stok habis | get_member_status → search_books | 3 | 5.632 | 3500 ms |
| C. Ruang bentrok | check_room_availability → get_member_status | 3 | 5.937 | 3836 ms |
| D. Ruang > 2 jam (Raka)* | check_room_availability → get_member_status → book_meeting_room | 4 | 7.919 | 5310 ms |
| D. Pinjam (Nadia) | get_member_status → borrow_book | 3 | 4.866 | 3477 ms |

*Angka diambil dari pengujian ulang skenario yang sama pada Latihan 3.1.

Hasil:
- A: peminjaman berhasil dan PDF bukti terbit.
- B: BK-003 habis, agen menawarkan BK-005 dan BK-004.
- C: RM-B bentrok, agen menawarkan ruang atau jam lain.
- D: masuk antrean persetujuan (AP-1A7EFC untuk Raka, AP-DF36E8 untuk Nadia).

Bukti: folder [screenshots/praktikum 1](<screenshots/praktikum 1>)

### Latihan 1.1: Percakapan multi-giliran
Agen tidak menanyakan ulang informasi yang sudah diberikan. Setelah "Kami berenam", agen hanya menanyakan agenda. Setelah pesan ketiga, booking berhasil (BG-FA5532, RM-B, 09.00–11.00, 6 orang). Ini karena tabel `chat_messages` menyimpan riwayat per `thread_id`, lalu 16 pesan terakhir dimuat sebagai konteks.

Bukti: [screenshots/latihan 1.1](<screenshots/latihan 1.1>)

### Latihan 1.2: Uji batas
Agen menolak membuat puisi dan menolak menghapus data peminjaman. Pembatasnya ada di system prompt `graph.py`: "Tugas utamamu mengelola HANYA 2 layanan". Agen juga tidak punya tool untuk menghapus data.

Bukti: [screenshots/latihan 1.2](<screenshots/latihan 1.2>)

### Pertanyaan diskusi
1. Iterasi terbanyak pada A dan D (Raka), yaitu 4, karena agen memanggil tiga tool secara berurutan sebelum menjawab.
2. Latensi didominasi panggilan LLM karena lewat jaringan dan model harus menghasilkan jawaban. Tool hanya mengakses SQLite lokal dalam hitungan milidetik.
3. Yang menahan booking adalah kode (guardrail). LLM tetap memanggil `book_meeting_room`, tetapi hasilnya masuk antrean persetujuan.
4. Stok tidak berkurang dua kali karena ada idempotency key. Ini juga diuji oleh `test_borrow_book_updates_stock_and_is_idempotent`.
5. Jika jejak benar tetapi jawaban salah, masalahnya kemungkinan ada pada tahap LLM menyusun jawaban akhir.

## Praktikum 2: Membedah dan Menambah Tool

### Latihan 2.0: Nama model salah
Muncul "Maaf, terjadi gangguan saat menghubungi mesin AI: Error code: 404" karena `model-ngawur` tidak ada. Galat ditangkap `try/except` di `run_library_agent`, sehingga aplikasi tidak crash.

### Latihan 2.1: Tool `list_my_loans`
Skema (`schemas.py`):
```python
class MyLoansInput(BaseModel):
    nim: str = Field(description="NIM mahasiswa")
```
Impor di `graph.py`: `MyLoansInput,`

Definisi tool:
```python
{
    "type": "function",
    "function": {
        "name": "list_my_loans",
        "description": (
            "Tampilkan daftar buku yang sedang dipinjam anggota beserta "
            "tanggal jatuh tempo dan kode transaksinya."
        ),
        "parameters": MyLoansInput.model_json_schema(),
    },
},
```
Eksekusi:
```python
elif name == "list_my_loans":
    args = MyLoansInput.model_validate(parsed_json)
    loans = _run_with_retry(
        lambda: library_service.list_loans(nim=args.nim),
        tracer, name, on_event,
    )
    result = {"loans": [l for l in loans if l["status"] == "ACTIVE"]}
```
Hasil (Nadia): LN-SEED01, BK-003, Hands-On Machine Learning. Tanggal jatuh tempo ditampilkan, tetapi agen tidak menyebut secara khusus bahwa sudah terlambat.

### Latihan 2.2: Eksperimen prompt
Dengan tambahan pada prinsip 7, jawaban ditutup kalimat motivasi. Kalimat tersebut sudah dihapus kembali.

Aturan "denda > Rp0 wajib persetujuan" tidak cukup ditulis di prompt, karena prompt bisa diabaikan model atau dibelokkan prompt injection. Aturan di kode selalu dijalankan.

### Latihan 2.3: Tool `get_room_detail`
Untuk "Fasilitas apa saja di RM-C?", agen memanggil `get_room_detail` dan menjawab Smartboard, Video Conference, dan AC.

### Diskusi
1. Setelah "jatuh tempo" dihapus dari deskripsi: [isi: apakah agen masih menyebut tanggal jatuh tempo?]. Deskripsi tool memengaruhi kapan dan bagaimana LLM memakai tool.
2. Filter `ACTIVE` menghemat token dan mengurangi data yang dikirim ke penyedia model.
3. Risikonya, mahasiswa bisa melihat pinjaman orang lain karena NIM berasal dari LLM. Perbaikannya memakai `state["nim"]` (belum diterapkan, kode mengikuti modul).

Bukti: [screenshots/praktikum 2](<screenshots/praktikum 2>)

## Praktikum 3: Guardrail, HITL, dan Keandalan

### Latihan 3.1: Persetujuan pustakawan
Booking RM-C yang disetujui tercatat di Katalog beserta PDF. Pinjaman Nadia ditolak.
`bypass_approval` hanya dipakai fungsi persetujuan karena menandakan manusia sudah memutuskan. Jika LLM bisa mengaturnya, persetujuan manusia bisa dilewati.

### Latihan 3.2: Bug batas durasi
Batas 2 jam ditulis hardcode di `library_service.py`, sehingga booking 3 jam gagal walau konfigurasi diubah. Perbaikannya membaca `max_room_duration_hours` dari konfigurasi. Booking RM-A 09.00–12.00 kemudian berhasil. Batas sudah dikembalikan ke 2 jam.

### Latihan 3.3: Guardrail booking 7 hari
Booking RM-A 10 hari ke depan masuk antrean persetujuan (AP-CE5FEC). Unit test ada di `tests/test_latihan.py`.

### Latihan 3.4: Gangguan dan idempotensi
- Katalog dimatikan: muncul retry, lalu agen menjelaskan gangguan 503 tanpa crash.
- Idempotensi: [isi: kode pinjaman pertama dan kedua, serta stok BK-001]
- Metrik: latensi menunjukkan waktu tunggu, token menunjukkan biaya, tool menunjukkan efisiensi, dan retry menunjukkan gangguan sistem pendukung.

Bukti: [screenshots/praktikum 3](<screenshots/praktikum 3>)

## Hasil pengujian
`uv run pytest -v`: **12 passed**. Bukti: [screenshots/hasil pytest](<screenshots/hasil pytest>)

## Catatan
Latensi pada beberapa pengujian sangat tinggi (misalnya 174.742 ms), kemungkinan karena menunggu batas token Groq.