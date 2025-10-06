# 🛡️ Sentiric Vertical Insurance Service - Görev Listesi

Bu servisin mevcut ve gelecekteki tüm geliştirme görevleri, platformun merkezi görev yönetimi reposu olan **`sentiric-tasks`**'ta yönetilmektedir.

➡️ **[Aktif Görev Panosuna Git](https://github.com/sentiric/sentiric-tasks/blob/main/TASKS.md)**

---
Bu belge, servise özel, çok küçük ve acil görevler için geçici bir not defteri olarak kullanılabilir.

## Faz 1: Minimal İşlevsellik (INFRA-02)
- [x] Temel Go projesi ve Dockerfile oluşturuldu.
- [ ] Yeni `vertical/v1/insurance.proto` kontratı eklenmelidir. (INFRA-03)
- [ ] gRPC sunucusu iskeleti (`LookupPolicy`, `SubmitClaim`) implemente edilecek. (VBS-INS-01)
- [ ] Harici PMS (Policy Management System) Mock adaptörü kurulacak. (VBS-INS-02)