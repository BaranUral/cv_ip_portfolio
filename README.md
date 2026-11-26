# Computer Vision, Image Processing & Software Engineering Portfolio

**Baran Ural Çavdar** — Software Engineer  
[LinkedIn](https://linkedin.com/in/baran-uralcavdar) | baranuralcavdar@gmail.com

Savunma sanayii stajlarım (**ASELSAN**, **Meteksan Savunma**), sanayi odaklı bitirme projem (**TUSAŞ LIFT-UP**) kapsamında; termal/elektro-optik görüntü işleme, gerçek zamanlı nesne tespiti ve takibi (detection & tracking), düşük gecikmeli görüntü yakalama mimarileri ve yapay zeka uygulamaları üzerine yürüttüğüm mühendislik çalışmalarının teknik özeti.

> **Gizlilik Notu (NDA):** Savunma sanayii staj ve sanayi iş birliği projelerine ait kaynak kodlar, sistem log kayıtları ve veri setleri kurumsal gizlilik politikaları gereği paylaşılamamakta olup; aşağıda uygulanan sistem mimarileri, algoritmik yaklaşımlar ve mühendislik katkıları özetlenmiştir.

---

## 1. Gerçek Zamanlı Nesne Tespiti ve Takip Mimarileri (ASELSAN — GİBGTM)
*Haziran 2025 – Temmuz 2025 | Ankara*

### A. Termal Görüntü Ön İşleme ve Sensör Kalibrasyonu
* **NUC (Non-Uniformity Correction):** Termal/kızılötesi (IR) sensörlerde pikseller arası kazanç (gain) ve ofset (offset) farklılıklarından kaynaklanan sabit desen gürültüsü (Fixed-Pattern Noise - FPN) ve sensör bozulmalarının teorik altyapısı incelenmiş; sensör kalibrasyonu ve ham video karelerini iyileştirme yaklaşımları gerçek termal sekanslar üzerinde analiz edilmiştir.

### B. Klasik Görüntü İşleme ve Korelasyon Tabanlı Takip
* **Morfolojik Operasyonlar (Erosion & Dilation):** İkili (binary) ve gri seviye görüntülerde sensör gürültüsünün bastırılması, hedef sınırlarının belirginleştirilmesi ve kopuk hedef bölgelerinin birleştirilmesi amacıyla yapısal element (structuring element) tabanlı aşındırma ve genişletme algoritmaları uygulanmıştır.
* **Connected Component Analysis (Bağlı Bileşen Analizi):** Görüntü üzerindeki ayrık hedef adaylarının etiketlenmesi ve alan/merkez (centroid) çıkarımı için hem **Recursive (Özyinelemeli)** hem de **Sequential (İki Geçişli / Two-Pass)** yöntemler sıfırdan implemente edilerek bellek ve çalışma zamanı (latency) performansları karşılaştırılmıştır.
* **Template Matching (Şablon Eşleştirme):** Farklı benzerlik metrikleri (NCC, SSD, SAD) kullanılarak hedef şablonunun kareler arası aranması ve ölçek/aydınlatma değişimlerine karşı sınırlarının analizi yapılmıştır.
* **MOSSE (Minimum Output Sum of Squared Error) Tracker:** Literatürdeki orijinal makale referans alınarak, frekans alanında (FFT) uyarlanabilir korelasyon filtreleri (Adaptive Correlation Filters) kullanan MOSSE takip algoritması sıfırdan kodlanmış ve yüksek FPS değerlerinde gerçek zamanlı takip testleri gerçekleştirilmiştir.

### C. Derin Öğrenme Tabanlı Tespit, Siamese Takip Mimarileri & Occlusion Çözümü
* **YOLO & OpenCV Tabanlı Gerçek Zamanlı Tespit ve Takip:** Dinamik video akışlarında hareketli nesnelerin gerçek zamanlı tespiti, segmentasyonu ve takibi için **YOLO** ve **OpenCV** tabanlı işleme hatları (pipeline) geliştirilmiştir.
* **SiamRPN, DaSiamRPN ve SiamRPN++:** Tek nesne takibi (Single Object Tracking - SOT) literatüründeki Siamese ağ mimarileri incelenmiş; Bölge Öneri Ağları (RPN), dikkat dağıtıcı nesnelere (distractor-aware) karşı ayırt edicilik (DaSiamRPN) ve derin omurga (ResNet) tabanlı çok katmanlı özellik birleştirme (SiamRPN++) yaklaşımları gerçek video sekansları üzerinde uygulanıp kıyaslanmıştır.
* **Occlusion (Tıkanma / Örtülme) Problemi Çözümü:** Takip edilen hedefin başka bir nesne arkasına girmesi veya görüş alanından anlık çıkması durumlarında kimlik kaybını (ID switch / drift) önlemek için; güven skoru (confidence score) eşikleme, hareket tahmini tabanlı arama penceresi genişletme ve yeniden tespit (re-detection) mekanizmaları kurgulanmıştır.

> Bu süreçte uygulanan tüm yöntemlerin yalnızca hazır kütüphane kullanımını değil, arkasındaki matematiksel ve algoritmik mantığı kavramak amacıyla; **alanında uzman kıdemli mühendislerin teknik rehberliğinde**, güncel **akademik makaleler (paper)** ve temel **bilgisayarlı görü/görüntü işleme referans kitapları** üzerinden derinlemesine teorik araştırmalar yapılmış, edinilen bilgiler gerçek sensör verileri üzerinde uygulamaya dökülmüştür.

---

## 2. Görüntü Yakalama, Veri Etiketleme (CVAT) ve Log Analizi (Meteksan Savunma)
*Ağustos 2024 | Ankara*

* **GStreamer & Java Tabanlı Görüntü Yakalama Modülleri:** Kamera kaynaklarından gelen gerçek zamanlı görüntü akışlarının düşük gecikmeyle yakalanması ve işlenmesi için **Java** ve **GStreamer** tabanlı modüller geliştirilmiştir.
* **Veri Etiketleme & Ön İşleme (CVAT):** Bilgisayarlı görü modellerinin eğitimi ve doğrulaması için **CVAT** kullanılarak veri etiketleme (data annotation) ve veri ön işleme hatları yönetilmiştir.
* **Log Ayrıştırma ve Veri Görselleştirme:** Metin formatındaki sistem log dosyalarını ayrıştırmak (parse), çalışma zamanı anomalilerini tespit etmek ve performans metriklerini analiz etmek amacıyla **Python** ve **Matplotlib** kullanılarak veri görselleştirme betikleri geliştirilmiştir.

---

## 3. TUSAŞ LIFT-UP Sanayi Odaklı Bitirme Projesi
*Ekim 2025 – Haziran 2026 | Ankara*

* **Proje:** *"Sistem Entegrasyon Laboratuvarında Koşulan Testlerin Otomasyonuna Yönelik Yazılım Geliştirilmesi"*
* **Kapsam:** Helikopter sistemlerine yönelik test süreçlerini otomatize eden, dijitalleşmeyi ve operasyonel verimliliği artıran test otomasyon yazılımı geliştirilmiştir.

---

## 4. Etkileşimli Makine Öğrenmesi Web Platformu (Technarts)
*Aralık 2024 – Nisan 2025*

* **Full-Stack Geliştirme & Konteynerizasyon:** Etkileşimli makine öğrenmesi (ML) eğitimini desteklemek, veri giriş hatlarını (data input pipelines) ve analitik model görselleştirmelerini kolaylaştırmak amacıyla **Django** ve **Docker** kullanılarak full-stack bir web platformu geliştirilmiştir.

---

## 5. Helikopter Sistemleri Test Otomasyonu ve Veri Analizi — TUSAŞ LIFT-UP Bitirme Projesi
*Ekim 2025 – Haziran 2026 | Ankara*

* **Proje:** *"Sistem Entegrasyon Laboratuvarında Koşulan Testlerin Otomasyonuna Yönelik Yazılım Geliştirilmesi"* (TUSAŞ LIFT-UP Sanayi Odaklı Lisans Bitirme Projeleri Programı)
* **Kapsam & Mühendislik Katkısı:**
  * Helikopter alt sistemlerinin Sistem Entegrasyon Laboratuvarı (SEL) ortamında koşulan test süreçlerini otomatikleştiren yazılım altyapısı geliştirilmiştir.
  * Test senaryolarının yürütülmesi sırasında üretilen helikopter sistem verilerinin otomatik toplanması, ayrıştırılması ve beklenen referans kriterlerle karşılaştırılarak doğrulanması (test verification) sağlanmıştır.

---

## 6. Kişisel Gelişim & Uygulamalı Derin Öğrenme Çalışmaları (BTK Akademi)
*Derin Öğrenme ile Görüntü İşleme Pratikleri* programı kapsamında uçtan uca geliştirilen ve uygulanan bilgisayarlı görü modelleri:
* **Nesne Tespiti & Gerçek Zamanlı Takip:** YOLO ile Trafik Levhaları Tespiti, YOLO ile Şehir İçi Trafikte Araç Takibi, Video Üzerinden YOLO ile Araç ve İnsan Sayma.
* **Görüntü Bölütleme (Segmentation) & İskelet/Poz Analizi:** U-Net ile Uydu Görüntülerini Bölütleme, Poz Tahmini ve Hareket Sınıflandırma (Pose Estimation).
* **Görüntü Sınıflandırma & Transfer Learning:** MNIST ile Görüntü Ön İşleme ve ANN, Gerçek Zamanlı Görüntü İşleme ile Rakam Sınıflandırma, CNN ile Çiçek Türü Sınıflandırma, Transfer Learning ile Zatürre Hastalığı Tespiti, Kemik Yaşı Tahmini, Yüz İfadesinden Duygu Tanıma.
* **Üretken Modeller (GAN) & Çok Modlu (Multimodal) Uygulamalar:** GAN ile Moda Ürün Tasarımı, Stil Transferi (Style Transfer), Resimden Açıklama Oluşturma (Image Captioning).

---


