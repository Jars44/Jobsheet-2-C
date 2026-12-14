# Jobsheet 2 C#

> **Repo Tugas Sekolah**
>
> Repo ini berisi pekerjaan tugas sekolah dan dikelola terutama untuk keperluan coursework/pembelajaran, bukan untuk penggunaan produksi.

## Deskripsi

Proyek ini adalah tugas Jobsheet 2 berbahasa C# dalam bentuk aplikasi konsol
(.NET 8). Program meminta pengguna memasukkan angka secara berulang, lalu
menampilkan apakah angka tersebut genap atau ganjil. Loop berhenti ketika
pengguna mengetik `stop`.

## Isi Proyek

- `Jobsheet 2 C#.sln` — file Visual Studio solution yang memuat project
  `Jobsheet 2 C#`.
- `Jobsheet 2 C#/Jobsheet 2 C#.csproj` — file project C# bertarget
  `net8.0` dengan output type `Exe`.
- `Jobsheet 2 C#/Program.cs` — entry point aplikasi konsol. File ini berisi
  loop input angka sampai pengguna mengetik `stop`, pemeriksaan
  `angka % 2 == 0`, dan pesan hasil genap/ganjil untuk setiap input.
- File governance open-source di root repo: `LICENSE`, `CONTRIBUTING.md`,
  `CODE_OF_CONDUCT.md`, `SECURITY.md`, dan
  `.github/PULL_REQUEST_TEMPLATE.md`.

## Struktur Proyek

```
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

Prasyarat: .NET SDK yang mendukung target `net8.0` (sesuai
`Jobsheet 2 C#.csproj`).

Dari root repo:

```bash
dotnet build
dotnet run --project "Jobsheet 2 C#/Jobsheet 2 C#.csproj"
```

Setelah program berjalan, masukkan sebuah angka untuk melihat hasil
genap/ganjil, atau ketik `stop` untuk keluar.

## Lisensi

Repo ini dilisensikan di bawah [MIT License](LICENSE).
