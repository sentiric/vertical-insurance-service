# 🛡️ Sentiric Vertical Insurance Service - Mantık ve Akış Mimarisi

**Stratejik Rol:** Sigortacılık sektörüne özel iş mantığını (poliçe sorgulama, hasar bildirimi, prim hesaplama) soyutlar.

---

## 1. Temel Akış: Poliçe Sorgulama (LookupPolicy)

```mermaid
sequenceDiagram
    participant Agent as Agent Service
    participant VIS as Insurance Service
    participant PMS as Harici Poliçe Yönetim Sistemi
    
    Agent->>VIS: LookupPolicy(policy_number, user_id)
    
    Note over VIS: 1. Yetkilendirme Kontrolü
    Note over VIS: 2. Harici PMS API Çağrısı
    VIS->>PMS: GET /policy/{policy_number}
    PMS-->>VIS: Poliçe Detayları
    
    Note over VIS: 3. Sonuçların Formatlanması
    VIS-->>Agent: LookupPolicyResponse(status, coverage_details, ...)
```

## 2. İş Mantığı Alanları
* Poliçe Yönetimi: Poliçe numarasına göre detayları çekme, geçerlilik süresi kontrolü.
* Hasar Takibi: Mevcut hasar başvurularının durumunu sorgulama.
* Adaptasyon: Farklı sigorta sağlayıcılarının sistemleriyle (örn: Guidewire, özel yazılımlar) entegrasyonu yönetir.