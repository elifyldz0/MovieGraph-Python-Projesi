# MovieGraph-Python-Projesi
Neo4j ve Python kullanılarak geliştirilmiş, film arama ve graf verisi (JSON) oluşturma sistemidir.

Diyagramlar
Use-Case Diagram:Bu diyagram, kullanıcının sistemle etkileşimini ve sistemin sunduğu
temel işlevleri göstermektedir. Kullanıcı; film arama, film detayı görüntüleme ve
seçili film için graph.json oluşturma işlemlerini sistem üzerinden
gerçekleştirebilmektedir.
<img width="773" height="309" alt="Ekran Resmi 2026-01-15 21 40 35" src="https://github.com/user-attachments/assets/a21bd4cf-10f8-4aa4-b7c5-8270bd5a13e0" />

Class Diagram: Bu diyagram, uygulamanın nesne yönelimli yapısını ve sınıflar arasındaki
ilişkileri göstermektedir.
MovieApp sınıfı, Neo4j veritabanına bağlanarak film arama, film detaylarını görüntüleme
ve seçilen film için graph.jsondosyasını üretme işlemlerini yönetir.
Uygulama, Neo4j veritabanını harici bir sistem olarak kullanır ve üretilen JSON verisini
dosya sistemi üzerinde exports/graph.json konumuna yazar
<img width="773" height="384" alt="Ekran Resmi 2026-01-15 21 42 34" src="https://github.com/user-attachments/assets/22f6ce67-7638-407c-9a08-9fad5243eac0" />

MovieGraph Py —VERİ AKIŞ DİYAGRAMI
Bu diyagramda sistemin iç süreçlerine ait detaylı veri akışı gösterilmektedir. Kullanıcı etkileşimleri
menü yönetimi süreci tarafından alınmakta, film arama (film_ara) ve film detay gösterme
(film_detay) işlemleri Neo4j veritabanı üzerinden gerçekleştirilmektedir. Seçili film için grafik veri
üretimi (graph_json_olustur) süreci çalıştırılarak film ve kişi düğümleri ile ilişkiler elde edilmekte
ve bu veriler graph.json dosyası olarak dosya sistemine yazılmaktadır.
<img width="773" height="634" alt="Ekran Resmi 2026-01-15 21 43 39" src="https://github.com/user-attachments/assets/fb302bcb-5c0c-43e3-891a-06e89f48e73e" />
