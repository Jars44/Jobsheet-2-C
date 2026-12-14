# Jobsheet 2 C#

> **Repo Tugas Sekolah**
>
> Repo ini dibuat untuk keperluan tugas sekolah dan dikelola terutama untuk coursework/pembelajaran, bukan untuk penggunaan produksi.

## Deskripsi

Repo ini berisi tugas Jobsheet 2 berbahasa C# yang dibuat sebagai aplikasi konsol untuk .NET 8, untuk latihan dasar membaca input pengguna, mengubah teks menjadi angka, memeriksa genap atau ganjil, dan mengulang proses itu dengan perulangan. Siswa menjalankan program di terminal, memasukkan satu angka pada setiap prompt, lalu membaca pesan hasil untuk angka tersebut. Program terus meminta angka baru sampai pengguna mengetik `stop`, dan ia berhenti pada ketikan itu karena kondisi perulangannya memeriksa nilai yang sama.

## Isi Proyek

- `Jobsheet 2 C#.sln`: file solution Visual Studio (format versi 12) untuk project `Jobsheet 2 C#`, dengan rujukan ke berkas project di dalam folder `Jobsheet 2 C#`.
- `Jobsheet 2 C#/Jobsheet 2 C#.csproj`: file project C# yang memakai `Microsoft.NET.Sdk`, bertarget `net8.0`, dengan output type `Exe`, root namespace `Jobsheet_2_C_`, serta `ImplicitUsings` dan `Nullable` yang aktif.
- `Jobsheet 2 C#/Program.cs`: titik masuk aplikasi konsol yang menampilkan prompt `Masukkan sebuah angka (atau ketik 'stop'): `, membaca satu baris input dengan `Console.ReadLine()`, lalu melewatkan input `stop` persis huruf kecil ke pemeriksaan `angka % 2 == 0` setelah teks itu diubah memakai `int.Parse(input)`, dan mencetak `Angkamu adalah genap, silahkan coba lagi` atau `Angkamu adalah ganjil, silahkan coba lagi` sesuai hasil pemeriksaan itu di dalam perulangan `do-while` yang berhenti ketika input sama dengan `stop`. Berkas yang sama juga menyimpan versi satu kali pemeriksaan dalam bentuk komentar di bagian bawah, memakai `Console.Write` dan pesan genap/ganjil tanpa perulangan.
- `LICENSE`: berkas lisensi MIT proyek ini.
- `CONTRIBUTING.md`: panduan kontribusi untuk repo ini.
- `CODE_OF_CONDUCT.md`: kode etik interaksi di repo ini.
- `SECURITY.md`: kebijakan keamanan repo ini.
- `.github/PULL_REQUEST_TEMPLATE.md`: templat checklist untuk pull request.

## Struktur Proyek

```text
.
├── .github/  templat pull request
│   └── PULL_REQUEST_TEMPLATE.md
├── Jobsheet 2 C#/  folder project C#
│   ├── Jobsheet 2 C#.csproj  konfigurasi project .NET 8
│   └── Program.cs  kode utama aplikasi konsol
├── Jobsheet 2 C#.sln  solution Visual Studio
├── .gitattributes
├── .gitignore
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── SECURITY.md
```

## Cara Menjalankan

Prasyarat: .NET SDK 8, sesuai target `net8.0` pada `Jobsheet 2 C#/Jobsheet 2 C#.csproj`.

Jalankan perintah berikut dari root repo:

```bash
dotnet build
dotnet run --project "Jobsheet 2 C#/Jobsheet 2 C#.csproj"
```

Setelah program berjalan, masukkan satu angka untuk melihat hasil genap/ganjil, atau ketik `stop` untuk keluar. Perhatian untuk inputnya: program hanya membandingkan input dengan teks `stop` huruf kecil dan langsung mengubah input lain memakai `int.Parse(input)`, sehingga ketikan seperti kata bukan angka atau `Stop` dengan huruf besar akan membuat program berhenti dengan exception karena tidak ada penanganan error untuk kasus itu.

Contoh satu sesi singkat saat program berjalan:

```text
Masukkan sebuah angka (atau ketik 'stop'):
4
Angkamu adalah genap, silahkan coba lagi
Masukkan sebuah angka (atau ketik 'stop'):
7
Angkamu adalah ganjil, silahkan coba lagi
Masukkan sebuah angka (atau ketik 'stop'):
stop
```

## Lisensi

Lisensi proyek ini adalah MIT. Baca berkas [LICENSE](LICENSE) untuk isi lengkapnya.
