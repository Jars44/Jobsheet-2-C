# Jobsheet 2 C#

> **Repo Tugas Sekolah**
>
> Repo ini dibuat untuk keperluan tugas sekolah dan dikelola terutama untuk coursework/pembelajaran, bukan untuk penggunaan produksi.

## Deskripsi

Repo ini berisi tugas Jobsheet 2 berbahasa C# yang dibuat sebagai aplikasi konsol untuk .NET 8. Isinya mencakup file solution, file project, dan program yang memeriksa bilangan genap atau ganjil dari input pengguna sampai pengguna mengetik `stop`.

## Isi Proyek

- `Jobsheet 2 C#.sln`: file solution Visual Studio untuk project `Jobsheet 2 C#`.
- `Jobsheet 2 C#/Jobsheet 2 C#.csproj`: file project C# bertarget `net8.0` dengan output type `Exe`.
- `Jobsheet 2 C#/Program.cs`: titik masuk aplikasi konsol berisi perulangan input angka sampai pengguna mengetik `stop`, pemeriksaan `angka % 2 == 0`, dan pesan hasil genap/ganjil untuk setiap angka yang dimasukkan.
- `LICENSE`: berkas lisensi MIT proyek ini.
- `CONTRIBUTING.md`: panduan kontribusi untuk repo ini.
- `CODE_OF_CONDUCT.md`: kode etik interaksi di repo ini.
- `SECURITY.md`: kebijakan keamanan repo ini.
- `.github/PULL_REQUEST_TEMPLATE.md`: templat checklist untuk pull request.

## Struktur Proyek

```text
.
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md
├── Jobsheet 2 C#/
│   ├── Jobsheet 2 C#.csproj
│   └── Program.cs
├── Jobsheet 2 C#.sln
├── .gitattributes
├── .gitignore
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── SECURITY.md
```

## Cara Menjalankan

Prasyarat: .NET SDK dengan dukungan target `net8.0`, sesuai isi `Jobsheet 2 C#.csproj`.

Jalankan perintah berikut dari root repo:

```bash
dotnet build
dotnet run --project "Jobsheet 2 C#/Jobsheet 2 C#.csproj"
```

Setelah program berjalan, masukkan satu angka untuk melihat hasil genap/ganjil, atau ketik `stop` untuk keluar.

## Lisensi

Lisensi proyek ini adalah MIT. Baca berkas [LICENSE](LICENSE) untuk isi lengkapnya.
