# Filtre Akış Tablosu — MBG403 Grup 6

Bu tablo, beş organizmanın ham anotasyon dosyalarından (GTF / GFF3) ortak analiz şemasına (organizma, gen_id, biyotip, gen_uzunlugu, ekzon_sayisi, transkript_sayisi) geçişte uygulanacak filtre adımlarını ve mevcut durumu göstermektedir.

| Adım | Filtre / İşlem Adımı | Yapılan İşlem (Kısa Açıklama) | Drosophila melanogaster (BDGP6) | Homo sapiens (GRCh38) | Arabidopsis thaliana (TAIR10) | Saccharomyces cerevisiae (R64) | Escherichia coli K-12 (NC_000913.3) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *1* | Ham veri temini ve envanter | Kaynak veritabanından (Ensembl / NCBI) anotasyon dosyalarının alınması ve boyut/konum kaydı | Dosya kontrolü / indirme aşamasında | 145 MB (Genes-including_alt.gtf.gz, yerel kayıt) | Dosya kontrolü / indirme aşamasında | 4.3 MB (Genes-including_alt.gtf.gz, repoda) | sequence.gff3 / ncbi_dataset.zip (repoda) |
| *2* | Yorum ve başlık satırlarının temizlenmesi | Dosya başındaki # ile başlayan açıklama/üstbilgi satırlarının atlanması | Ayrıştırma adımında uygulanacak | Ayrıştırma adımında uygulanacak | Ayrıştırma adımında uygulanacak | Ayrıştırma adımında uygulanacak | Ayrıştırma adımında uygulanacak |
| *3* | Gen kayıtlarının seçilmesi | gene (veya ilgili gen düzeyindeki) kayıtların diğer özellik satırlarından (exon, CDS, transcript vb.) ayrılması | Ayrıştırma adımında uygulanacak | Ayrıştırma adımında uygulanacak | Ayrıştırma adımında uygulanacak | Ayrıştırma adımında uygulanacak | Ayrıştırma adımında uygulanacak |
| *4* | Eksik veya hatalı kayıtların elenmesi | Boş gen_id, eksik biyotip veya geçersiz koordinat/uzunluk (<= 0) içeren kayıtların çıkarılması | Ayrıştırma adımında uygulanacak | Ayrıştırma adımında uygulanacak | Ayrıştırma adımında uygulanacak | Ayrıştırma adımında uygulanacak | Ayrıştırma adımında uygulanacak |
| *5* | Ortak şemaya dönüştürme ve birleştirme | Kayıtların organizma, gen_id, biyotip, gen_uzunlugu, ekzon_sayisi, transkript_sayisi sütunlarına çevrilmesi | Ortak şemaya aktarılacak | Ortak şemaya aktarılacak | Ortak şemaya aktarılacak | Ortak şemaya aktarılacak | Ortak şemaya aktarılacak |
