# Filtre Akış Tablosu — MBG403 Grup 6

Ortak şema hedefleri: organizma, gen_id, biyotip, gen_uzunlugu, ekzon_sayisi, transkript_sayisi.

| Adım | Filtre / İşlem Adımı | Açıklama (Basit Özet) | Drosophila melanogaster (BDGP6) | Homo sapiens (GRCh38) | Arabidopsis thaliana (TAIR10) | Saccharomyces cerevisiae (R64) | Escherichia coli K-12 (NC_000913.3) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| *1* | Ham dosya / kayıt durumu | Kaynak dosyadan okunan ham satır sayısı veya dosya durumu | Beklemede | 145 MB (Genes-including_alt.gtf.gz, yerel) | Beklemede | 4.3 MB (Genes-including_alt.gtf.gz) | sequence.gff3 / ncbi_dataset.zip |
| *2* | Yorum / üstbilgi satırlarının çıkarılması | # ile başlayan açıklama/başlık satırları atlanır | Beklemede | Çalıştırılacak | Beklemede | Çalıştırılacak | Çalıştırılacak |
| *3* | Gen kayıtlarının seçilmesi | gene özellik satırları (veya ilgili gen kayıtları) ayrılır | Beklemede | Çalıştırılacak | Beklemede | Çalıştırılacak | Çalıştırılacak |
| *4* | Eksik / geçersiz alan temizliği | Boş gen_id, geçersiz koordinat/uzunluk (<= 0) veya eksik biyotip satırları elenir | Beklemede | Çalıştırılacak | Beklemede | Çalıştırılacak | Çalıştırılacak |
| *5* | Ortak şemaya dönüştürme | organizma, gen_id, biyotip, gen_uzunlugu, ekzon_sayisi, transkript_sayisi tablosuna çevrilir | Beklemede | Çalıştırılacak | Beklemede | Çalıştırılacak | Çalıştırılacak |
