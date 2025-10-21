# j
## 🏛️ Struktur Pemerintahan Negara Fiktif “Republika Nusantara”

```mermaid
graph TD
    P[👑 Presiden Republik Nusantara]

    %% Kementerian Koordinator Politik, Hukum, HAM, dan Keamanan
    A[Kementerian Koordinator Politik, Hukum, HAM, dan Keamanan]
    A1[Kementerian Pertahanan]
    A2[Kementerian Luar Negeri]
    A3[Kementerian Dalam Negeri]
    A4[Kementerian Hukum dan Imigrasi]
    A --> A1
    A --> A2
    A --> A3
    A --> A4

    %% Kementerian Koordinator Ekonomi, Pembangunan, dan Pemberdayaan Masyarakat
    B[Kementerian Koordinator Ekonomi, Pembangunan, dan Pemberdayaan Masyarakat]
    B1[Kementerian Pekerjaan Umum, Perhubungan, Perumahan, dan Infrastruktur]
    B2[Kementerian Kelautan, Perikanan, dan Nautika]
    B3[Kementerian Pengembangan Masyarakat]
    B4[Kementerian Tenaga Kerja, Perdagangan, dan Industri]
    B5[Kementerian Pertanian]
    B --> B1
    B --> B2
    B --> B3
    B --> B4
    B --> B5

    %% Kementerian Koordinator Pengembangan Wilayah, Kemasyarakatan, dan Kebudayaan
    C[Kementerian Koordinator Pengembangan Wilayah, Kemasyarakatan, dan Kebudayaan]
    C1[Kementerian Pendidikan, Kebudayaan, Riset, dan Teknologi]
    C2[Kementerian Kesehatan]
    C3[Kementerian Sosial]
    C4[Kementerian Agama]
    C5[Kementerian Pemuda, Olahraga, dan Pariwisata]
    C6[Kementerian Komunikasi, Informasi, dan Teknologi Digital]
    C --> C1
    C --> C2
    C --> C3
    C --> C4
    C --> C5
    C --> C6

    %% Kementerian Koordinator Lingkungan Hidup, Agraria, dan Energi
    D[Kementerian Koordinator Lingkungan Hidup, Agraria, dan Energi]
    D1[Kementerian Hayati]
    D2[Kementerian Agraria dan Tata Ruang]
    D3[Kementerian Sumber Daya Mineral dan Energi Hijau]
    D --> D1
    D --> D2
    D --> D3

    %% Hubungan Presiden -> Kemenko
    P --> A
    P --> B
    P --> C
    P --> D
