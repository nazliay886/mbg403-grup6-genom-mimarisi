### Filtre Akış Tablosu: MBG403 Grup 6

| Adım | Filtre / İşlem              | Yapılan İşlem                                                           | D. melanogaster (BDGP6)                                  | H. sapiens (GRCh38)                            | A. thaliana (TAIR10)                            | S. cerevisiae (R64-1-1)                    | E. coli K-12 (NC_000913.3)                 |
| ---- | --------------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------- | ---------------------------------------------- | ----------------------------------------------- | ------------------------------------------ | ------------------------------------------ |
| 1    | Ham veri temini             | Referans anotasyon dosyalarının belirlenmesi                            | FlyBase / Ensembl                                        | Ensembl / GENCODE                              | TAIR / Araport11                                | SGD / Ensembl                              | NCBI RefSeq                                |
| 2    | Referans genom              | Kullanılan genom sürümünün belirlenmesi                                 | BDGP6.54                                                 | GRCh38.p14                                     | TAIR10                                          | R64-1-1                                    | NC_000913.3                                |
| 3    | Dosya formatı               | Anotasyon dosyasının formatının belirlenmesi                            | GTF                                                      | GTF                                            | GFF3                                            | GTF/GFF3                                   | GFF3                                       |
| 4    | Dosya boyutu                | İndirilen dosyanın boyutunun kaydedilmesi                               | Henüz ölçülmedi                                          | 145 MB                                         | Henüz ölçülmedi                                 | 4.3 MB                                     | ZIP / GFF3                                 |
| 5    | Başlık temizleme            | # ile başlayan açıklama satırlarının atlanması                          | Uygulanacak                                              | Uygulanacak                                    | Uygulanacak                                    | Uygulanacak                                | Uygulanacak                                |
| 6    | Gen kayıtlarının seçilmesi  | Yalnızca gen düzeyindeki kayıtların ayrılması                           | gene                                                     | gene                                           | gene                                            | gene                                       | gene                                       |
| 7    | Gen kimliği kontrolü        | Her genin benzersiz ID bilgisinin alınması                              | FlyBase ID                                               | Ensembl ID                                     | TAIR ID                                         | SGD ID                                     | Locus tag                                  |
| 8    | Biyotip filtreleme          | Protein kodlayan ve kodlamayan genlerin sınıflandırılması               | 13.986 protein kodlayan, 4.032 küçük kodlamayan RNA geni | 19.878 protein kodlayan, 42.155 kodlamayan gen | 27.562 toplam gen (TAIR10 referans istatistiği) | 6.600 protein kodlayan, 424 kodlamayan gen | 4.290 protein kodlayan, 215 kodlamayan gen |
| 9    | Psödogen kontrolü           | İşlevsel protein kodlamayan psödogenlerin belirlenmesi                  | 340                                                      | 15.205                                         | Ayrı hesaplanacak                               | 12                                         | 145                                        |
| 10   | Eksik kayıtların elenmesi   | Boş gen ID, eksik biyotip ve geçersiz koordinatların çıkarılması        | Uygulanacak                                              | Uygulanacak                                    | Uygulanacak                                    | Uygulanacak                                | Uygulanacak                                |
| 11   | Gen uzunluğu hesaplama      | Bitiş koordinatından başlangıç koordinatının çıkarılması ve 1 eklenmesi | Dosyadan hesaplanacak                                    | Dosyadan hesaplanacak                          | Dosyadan hesaplanacak                           | Dosyadan hesaplanacak                      | Dosyadan hesaplanacak                      |
| 12   | Ekzon sayısı hesaplama      | Her gene ait benzersiz ekzonların sayılması                             | Dosyadan hesaplanacak                                    | Dosyadan hesaplanacak                          | Dosyadan hesaplanacak                           | Dosyadan hesaplanacak                      | Dosyadan hesaplanacak                      |
| 13   | Transkript sayısı hesaplama | Her gene bağlı benzersiz transkriptlerin belirlenmesi                   | 41.600                                                   | 646.577                                        | 48.265                                          | 7.127                                      | Dosyadan hesaplanacak                      |
| 14   | Ortak şemaya dönüştürme     | Verilerin ortak sütunlara aktarılması                                   | Uygulanacak                                              | Uygulanacak                                    | Uygulanacak                                    | Uygulanacak                                | Uygulanacak                                |
| 15   | Son kontrol ve birleştirme  | Beş organizmanın verilerinin tek tabloda birleştirilmesi                | Uygulanacak                                              | Uygulanacak                                    | Uygulanacak                                    | Uygulanacak                                | Uygulanacak                                |

### Kaynaklar

- [Ensembl: Drosophila melanogaster](https://jun2026-metazoa.ensembl.org/Drosophila_melanogaster/Info/Annotation/)
- [Ensembl: Homo sapiens](https://asia.ensembl.org/Homo_sapiens/Info/Annotation)
- [AraBase: Arabidopsis thaliana](https://arabidopsis.heng.ac.cn/)
- [Ensembl: Saccharomyces cerevisiae](https://jun2026-fungi.ensembl.org/Saccharomyces_cerevisiae/Info/Annotation)
- [Escherichia coli K-12 MG1655 anotasyon istatistikleri](https://proteiniq.io/guides/e-coli-statistics)
- [NCBI RefSeq: NC_000913.3](https://www.ncbi.nlm.nih.gov/nuccore/NC_000913.3?from=4150447&report=genbank&strand=true&to=4153098)

### Ortak Analiz Şeması

Beş organizmanın sonunda oluşturulması gereken ortak veri tablosu:

| Sütun             | Açıklama                           |
| ----------------- | ---------------------------------- |
| organizma         | Organizmanın bilimsel adı          |
| gen_id            | Genin benzersiz kimlik numarası    |
| biyotip           | Genin biyolojik sınıfı             |
| gen_uzunlugu      | Genin baz çifti cinsinden uzunluğu |
| ekzon_sayisi      | Gene ait ekzon sayısı              |
| transkript_sayisi | Gene ait transkript sayısı         |

### Analiz Açısından Önemli Notlar

- Yukarıdaki gen ve transkript sayıları kaynak anotasyonların referans istatistikleridir; ham dosyadan filtreleme sonrası elde edilecek gerçek sonuçlar olarak sunulmamalıdır.
- İnsan için Ensembl referans istatistiği, alternatif lokuslardan ayrı birincil genom verilerini ifade eder; 145 MB dosyanın kapsamı farklı olabilir.
- E. coli prokaryot olduğu için ekzon ve alternatif transkript yapısı ökaryotlarla aynı şekilde değerlendirilmemelidir; tek ekzonlu gen varsayımını bütün kayıtlar için zorunlu filtre yapmayın.
-
