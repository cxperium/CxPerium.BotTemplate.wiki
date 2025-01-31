### CXPerium Bot Yapılandırma Dosyası (appsettings.json)

Bu dokümanda, CXPerium SDK kullanarak geliştirilen chatbot projelerinde kullanılan JSON yapılandırma dosyasının içeriği, her bir alanın ne işe yaradığı ve bu değerlerin nereden alınacağı detaylı olarak açıklanmaktadır.

---

## JSON Yapısı

Aşağıdaki JSON yapısı, CXPerium bot konfigürasyonu için temel bir örnektir:

```json
{
  "BotConfiguration": {
    "Provider": {
      "BaseUrl": "https://provider.cxperium.com",
      "Version": "v21.0"
    },
    "BotUrl": "",
    "CXPerium": {
      "HookUrl": "",
      "ApiKey": "",
      "ApiUrl": "https://api.cxperium.com"
    }
  }
}
```

---

## JSON Alanlarının Anlamları ve Değerlerin Alınacağı Yerler

| JSON Alanı   | Değerin Alındığı Yer                                                                                      | Açıklama                                                                                  |
| ------------ | --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Provider** |                                                                                                           |                                                                                           |
| BaseUrl      | CXPerium Dokümantasyonu / Geliştirici Portalı                                                             | CXPerium sağlayıcısının API taban URL’si.Herhangi bir değişiklik yapılmasına gerek yoktur |
| Version      | CXPerium Dokümantasyonu / Sürüm Notları                                                                   | Kullanılacak API sürümü.                                                                  |
| **BotUrl**   | Kendi Sunucunuz / Bulut Hizmetleri / Chat Platformu                                                       | Botunuzun barındırıldığı URL.                                                             |
| **HookUrl**  | Assistant > Developer Settings ekranından alınabilir, `https://hook/` ile başlayan adres kullanılacaktır. | Botun olaylara yanıt vereceği webhook URL’si.                                             |
| **ApiKey**   | Ayarlar > API Integration sayfasından alınabilir.                                                         | CXPerium API erişim anahtarı.                                                             |
| **ApiUrl**   | CXPerium Dokümantasyonu / Geliştirici Portalı                                                             | CXPerium API’nin temel erişim URL’si.                                                     |

---

## Güvenlik Notları

- **ApiKey** gibi hassas bilgiler asla kamuya açık ortamlarda (GitHub, forumlar vb.) paylaşılmamalıdır.
- Webhook URL’lerinizin **güvenli** olduğundan ve sadece yetkili kaynaklardan gelen istekleri kabul ettiğinden emin olun.
- CXPerium API anahtarlarını periyodik olarak güncelleyerek güvenliği sağlayın.

---

## Sonuç

Bu dokümanda, CXPerium bot konfigürasyonu için JSON yapısını, her bir alanın ne anlama geldiğini ve ilgili değerlerin nereden alınacağını açıkladık. Yapılandırmanızı doğru bir şekilde yapmak için CXPerium geliştirici dokümantasyonunu takip etmenizi öneririz.
