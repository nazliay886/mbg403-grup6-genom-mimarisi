# Veri Sözlüğü (VERI_SOZLUGU.md)

Bu belge, MBG403 Grup 6 projesinde kullanılan ham ve işlenmiş tabloların sütun tanımlarını, birimlerini ve koordinat sistemlerini içerir.

## 1. Ham Veri Biçimi (GTF / GFF3)
- **Koordinat Sistemi:** 1-tabanlı (1-based), başlangıç ve bitiş dâhil (`[start, end]`).
- **Standart Sütunlar:** `seqname`, `source`, `feature`, `start`, `end`, `score`, `strand`, `frame`, `attribute`.
- **Not:** `bedtools` işlemlerinde 0-tabanlı yarı-açık (`[start, end)`) BED biçimine dönüştürme yapılırken `start - 1` uygulanır.

## 2. Ortak Gen Özet Tablosu (`data/processed/ortak_gen_ozeti.csv`)

| Sütun Adı | Veri Tipi | Birim / Değer | Açıklama |
| :--- | :--- | :--- | :--- |
| `organizma` | Metin (str) | - | Tür adı (`Homo_sapiens`, `Drosophila_melanogaster`, `Arabidopsis_thaliana`, `Saccharomyces_cerevisiae`, `Escherichia_coli`) |
| `gen_id` | Metin (str) | - | Ensembl veya NCBI benzersiz gen kimliği (ör. `FBgn0000008`, `ENSG...`) |
| `biyotip` | Metin (str) | - | Genin biyolojik sınıfı (`protein_coding`, `lncRNA`, `miRNA`, `pseudogene` vb.) |
| `gen_uzunlugu` | Tam sayı (int) | Baz çifti (bp) | Genin genomik koordinat uzunluğu (`end - start + 1`) |
| `ekzon_sayisi` | Tam sayı (int) | Adet | Gen veya seçilen transkript başına ekzon sayısı |
| `transkript_sayisi` | Tam sayı (int) | Adet | İlgili gene ait anotasyonlu toplam transkript (izoform) sayısı |

