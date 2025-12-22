# ⚙️ DOMINION_FIRMWARE | Embedded Intelligence

Alp Logic sisteminin donanım ile iletişim kurmasını sağlayan düşük seviyeli yazılım katmanı. Donanım soyutlama (HAL) ve sürücü yönetimi bu modülde gerçekleşir.

## 🛡️ Stratejik Kapsam

### 1. Hardware Abstraction Layer (HAL)
Üst seviye mantık algoritmalarının, kullanılan mikrodenetleyiciden (MCU) bağımsız çalışmasını sağlayan katman.
- **Unified API:** Donanım spesifik komutları, sistem genelinde standartlaştırılmış bir dile dönüştürür.
- **Peripheral Management:** I2C, SPI, UART ve GPIO birimlerinin merkezi yönetimi.

### 2. Gerçek Zamanlı İşleme (RTOS)
Kritik görevlerin zamanında ve kesintisiz çalışması için kullanılan zamanlama (scheduling) yönetimi.
- **Preemptive Multitasking:** Önemli görevlerin işlemciyi anlık olarak devralması.
- **Semaphore & Mutex:** Eşzamanlı erişim yönetimi ile veri bütünlüğü koruması.

## 🚀 COMPETITIVE EDGE: MISSION-CRITICAL RELIABILITY
Alp Logic, standart endüstriyel çözümlerin ötesine geçerek **Havacılık ve Savunma (Aerospace & Defense)** standartlarını hedef alır:
- **MISRA C Enforcement:** Yazılım hatalarını kod yazım aşamasında minimize eden katı standart denetimi.
- **Military Grade Drivers:** Radyasyon dayanımı, ekstrem sıcaklık farkları ve EMI (elektromanyetik parazit) altında bile kusursuz çalışan sürücü mimarisi.
- **Hard Real-Time Precision:** Gecikme sürelerinde (jitter) mikrosaniye hassasiyetinde deterministik çalışma garantisi.

## 🛠️ Katman Yapısı
```mermaid
graph LR
    subgraph HW_Layer [Donanım Katmanı]
        MCU[Microcontroller]
        PER[Peripherals]
    end
    subgraph FW_Layer [Firmware Katmanı]
        Driver[Drivers]
        HAL[HAL API]
        RTOS[RTOS Kernel]
    end
    subgraph App_Layer [Uygulama Katmanı]
        Logic[Logic Core]
    end
    
    MCU --- Driver
    PER --- Driver
    Driver --- HAL
    HAL --- RTOS
    RTOS --- Logic
```
