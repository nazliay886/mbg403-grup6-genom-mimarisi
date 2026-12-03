# MBG403 Biyoinformatik – Grup 6 İlk Toplantı Notu

- **Tarih:** 03.12.2026
- **Ders:** MBG403 Biyoinformatik (2026–2027 Güz Dönemi)
- **Proje:** Genlomlar Sayılarla: Beş Organzmanın Gen Mimarisi GTF/GFF3 Dosyalarından

## Katılımcılar ve Rol Dağılımı
- **Nazlı Aydemir:** *Drosophila melanogaster* (BDGP6, Ensembl GTF) + ortak ayrıştırma fonksiyonu
- **Deniz Çağrı Uyanık:** *Homo sapiens* (GRCh38, Ensembl GTF – bellek dostu okuma)
- **Yasemin Yıldırım:** *Arabidopsis thaliana* (TAIR10, Ensembl Plants GTF) + intron türetme
- **Hazal Sert:** *Saccharomyces cerevisiae* (R64, Ensembl GTF) + genom bileşimi
- **Kadir Köse:** *Escherichia coli* K-12 MG1655 (NC_000913.3, NCBI GFF3) + birleştirme ve özet/karşılaştırma tabloları

## Ortak Tablo Şeması
Her üye kendi organizmasının çıktısını aşağıdaki ortak sütunlarla hazırlayacak:
`organizma`, `gen_id`, `biyotip`, `gen_uzunlugu`, `ekzon_sayisi`, `transkript_sayisi`

## Kararlar ve Sonraki Adımlar
- Ortak GitHub deposu açıldı ve klasör/dosya iskeleti oluşturuldu.
- Tüm üyeler kendi GitHub kullanıcı adlarını paylaşacak ve depoya davet edilecek.
- Tüm Ensembl dosyaları **aynı sürümden** indirilecek; sürüm numarası, indirme tarihi, dosya boyutu ve satır sayısı kaydedilecek.
- Ham dosyalar `data/raw/` içine (100 MB üzeri dosyalar bağlantıyla/betikle) alınacak, temizlenmiş çıktılar `data/processed/` altına yazılacak.
- 06.12.2026 ara kontrolü için veri envanteri, filtre akış tablosu, `VERI_SOZLUGU.md`, ilk grafikler ve 1 sayfalık ilerleme notu hazırlanacak.
