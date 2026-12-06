# MBG403 Biyoinformatik — Grup 6 İlerleme Notu
*Proje:* Beş Organizmanın GTF/GFF3 Dosyalarından Genom Mimarisi  
*Tarih:* 06.12.2026  

## 1. Kapsam ve Ortak Şema
Bu çalışmada Drosophila melanogaster (BDGP6), Homo sapiens (GRCh38), Arabidopsis thaliana (TAIR10), Saccharomyces cerevisiae (R64) ve Escherichia coli K-12 MG1655 (NC_000913.3) organizmalarının genom mimarisi özellikleri karşılaştırılmaktadır. Temizlenen kayıtlar organizma, gen_id, biyotip, gen_uzunlugu, ekzon_sayisi ve transkript_sayisi ortak şemasında toplanacaktır.

## 2. Ekip Görev Dağılımı
- *Nazlı Aydemir:* Drosophila melanogaster (BDGP6, Ensembl GTF), ortak ayrıştırma (parsing) fonksiyonu ve depo koordinasyonu.
- *Deniz Çağrı Uyanık:* Homo sapiens (GRCh38, Ensembl GTF) ve bellek dostu okuma yaklaşımı.
- *Yasemin Yıldırım:* Arabidopsis thaliana (TAIR10) ve intron türetme analizi.
- *Hazal Sert:* Saccharomyces cerevisiae (R64, Ensembl GTF) ve genom bileşimi analizi.
- *Kadir Köse:* Escherichia coli K-12 MG1655 (NC_000913.3, NCBI GFF3), birleştirme ve özet/karşılaştırma tabloları.

## 3. Mevcut Durum ve Yapılanlar
- mbg403-grup6-genom-mimarisi deposu oluşturuldu; klasör yapısı ve README.md, VERI_ENVANTERI.md, VERI_SOZLUGU.md, YZ_GUNLUGU.md dosyaları eklendi.
- Saccharomyces cerevisiae (4.3 MB Genes-including_alt.gtf.gz) ve Escherichia coli (sequence.gff3, ncbi_dataset.zip) dosyaları/kayıtları işlendi; Homo sapiens (145 MB Genes-including_alt.gtf.gz) için GitHub'ın 25 MB web yükleme sınırı nedeniyle yerel saklama ve meta veri kaydı yöntemi uygulandı. Arabidopsis thaliana ve Drosophila melanogaster için veri indirme ve envanter kayıtları tamamlanmaktadır.

## 4. Sonraki Adımlar
1. Arabidopsis thaliana ve Drosophila melanogaster envanter kayıtlarının tamamlanması.
2. Filtre akış tablosu ve ilk grafiklerin oluşturulması.
3. Ortak ayrıştırma fonksiyonu ile temiz verilerin üretilip karşılaştırma analizine geçilmesi.
