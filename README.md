# HawkFlyer-7-Controller
İnsansız Su Altı  ve İnsansız Hava Araçları İçin Kontrol Kartı



 HawkFlyer 7 - Flight & System Controller

HawkFlyer 7; İnsansız Su Altı Araçları (İSA), İHA ve İKA sistemleri için tarafımdan tasarlanmış, özgün bir kontrol kartıdır. Pixhawk mimarisi temel alınarak, endüstriyel standartlarda donanım çözümü sunmak amacıyla geliştirilmiştir.

Teknik Özellikler

Donanım mimarisi ve bileşen seçimi tamamen tarafımdan projelendirilmiş olup şu özelliklere sahiptir:

*   **Ana İşlemci:** STM32F765VIT6 (ARM Cortex-M7 çekirdek).
*   **Sensör Grubu (Yedekli IMU & Barometre):**
    *   **ICM-20602:** 6 eksenli yüksek hassasiyetli IMU.
    *   **MPU-9250:** 9 eksenli yardımcı sensör seti (Ivmeölçer, Jiroskop, Manyetometre).
    *   **MS5611-01BA:** Hassas barometrik basınç sensörü (Altimetre).
*   **Haberleşme Arayüzleri:**
    *   **Dual CAN Bus:** CAN1 ve CAN2 hatları üzerinden yedekli haberleşme protokolü.
    *   **8x PWM Output:** Motor ve servo kontrolü için 8 adet bağımsız çıkış kanalı.
    *   **UART & Telemetry:** GPS ve telemetri modülleri için ayrılmış yüksek hızlı portlar.
    *   **I2C & SPI:** Harici çevre birimleri için genişleme hatları.
*   **Güç Yönetimi:** 
    *   5V DC giriş koruması.
    *   Hassas sensör verileri için düşük gürültülü (Low-Noise) 3.3V regülasyon katı.

Tasarım ve Şematik Süreci

Aşağıda, tasarımını gerçekleştirdiğim sistemin ana işlemci ve sensör katmanlarını içeren teknik şematiği yer almaktadır:

![HawkFlyer 7 Schematic](https://github.com/user-attachments/assets/8a9d939a-faf3-42f0-8568-2c811239efa0)

> **Tasarım Notu:** Kartın PCB dizaymında, sensör verilerinin bütünlüğünü korumak adına yüksek hızlı SPI hatları ve gürültü izolasyonu ön planda tutulmuştur. Bu sayede otonom sistemlerde milisaniye seviyesinde kararlı veri işleme sağlanmaktadır.
PCB Tasarım Süreci (4-Layer Design)

Kartın fiziksel tasarımı, elektromanyetik uyumluluk (EMC) ve sinyal bütünlüğü kriterleri göz önünde bulundurularak tarafımdan **4 katmanlı (4-layer)** olarak gerçekleştirilmiştir.

### Katman Yapısı ve Tasarım Detayları:
*   **Sinyal Bütünlüğü:** Yüksek hızlı SPI ve veri hatları, paraziti en aza indirmek için optimize edilmiş yollarla (routing) tasarlanmıştır.
*   **Güç ve Şase Dağıtımı:** İç katmanlar güç (Power Plane) ve toprak (Ground Plane) düzlemleri olarak ayrılarak voltaj dalgalanmalarının önüne geçilmiştir.
*   **Kompakt Tasarım:** Otonom sistemlerin dar hacim gereksinimlerine uygun olarak tüm bileşenler yüksek yoğunluklu bir yerleşimle (High-Density Placement) dizayn edilmiştir.

<img width="882" height="647" alt="image" src="https://github.com/user-attachments/assets/b3a8505b-bfc8-4ea0-8eb3-eecd631ad72d" />



> **Mühendislik Detayı:** 4 katmanlı yapı sayesinde hassas sensör hatları, güç yollarından izole edilmiştir. Bu durum, özellikle su altı ve hava araçları gibi titreşimin ve elektriksel gürültünün yüksek olduğu ortamlarda sensör verilerinin kararlılığını maksimum seviyeye çıkarmaktadır.
## 👤 Tasarımcı
**Hüseyin Yuşa Sarı**  
Elektronik ve Haberleşme Mühendisi (Yıldız Teknik Üniversitesi)
