# AISTA Claude Cache Timer

**Claude Code için gerçek zamanlı istem önbelleği (prompt cache) geri sayım sayacı. Önbelleğin soğumasına kalan süreyi, token miktarını ve maliyet etkisini mesaj kutusunun üstünde tek satırda gösterir.**

**Türkçe** · [English](./README-EN.md)

![Lisans: MIT](https://img.shields.io/badge/lisans-MIT-5db8a6)
![Sürüm](https://img.shields.io/badge/s%C3%BCr%C3%BCm-0.1.0-cc785c)
![Platform: Claude Code](https://img.shields.io/badge/Claude%20Code-Plugin-e8a55a)
![TypeScript](https://img.shields.io/badge/TypeScript-TSX-141413)

![AISTA Claude Cache Timer arayüz görünümü](./docs/screenshot.png)

> **Yalnızca izler, önbelleğe dokunmaz.** Bandı göstermek veya gizlemek hiçbir API isteği üretmez; yalnızca **♻ Sıcak tut** butonuna bastığınızda veya `/onbellek sicak` komutunu verdiğinizde önbelleği tazeler.

Claude Code oturumlarında istem önbelleği (prompt cache) soğuduğunda bir sonraki mesajınız tüm bağlamı baştan yazmak zorunda kalır ve normal önbellek okumasına kıyasla 12x - 20x daha maliyetli olur. **AISTA Claude Cache Timer** (`onbellek-sayaci`), mesaj kutusunun hemen üstündeki tek satırlık bantta önbelleğin sıcak mı, soğumak üzere mi, yoksa soğuk mu olduğunu anlık olarak gösterir.

## Özellikler

- **🔥 Sıcak durum göstergesi:** 12 hücreli geri sayım çubuğu, kalan süre (`mm:ss`), önbellek süresi (`5 dk` / `1 sa`) ve sıcak tutulan token miktarı.
- **⏳ Erken soğuma uyarısı:** 1 saatlik önbellekte son 5 dakika, 5 dakikalık önbellekte son 1 dakika kaldığında bant sarıya döner ve bildirim (toast) çıkarır.
- **❄️ Soğuk durum ve maliyet etkisi:** Önbellek soğuduğunda bir sonraki mesajın baştan yazacağı token miktarını ve yaklaşık maliyet katını (`~13x` veya `~20x`) gösterir.
- **Erken geçersizleşme takibi:** Model değişimi veya `/compact` nedeniyle önbellek süresi dolmadan soğursa sebebini bildirir; `/clear` sonrası otomatik sıfırlanır.
- **Otomatik TTL öğrenme:** Oturum içi istek aralıklarından önbellek ömrünün `5 dk` mı yoksa `1 sa` mı olduğunu kendiliğinden öğrenir ve hatırlar.
- **♻ Sıcak tut düğmesi:** Önbelleği yaklaşık `0.1x` okuma maliyetiyle tek tıkla tazeler (yalnızca siz istediğinizde çalışır).
- **Genişletilebilir detay satırı:** `▾` düğmesiyle son isteğin okuma/yazma dökümü, oturum boyunca önbellekten okunan toplam token ve soğuk başlangıç sayısını gösterir.

## Kurulum

### Terminal oturumunda
```text
/plugin install onbellek-sayaci --marketplace sta-logic/AISTA-Claude-Cache-Timer
```

### Kabukta (CLI)
```bash
claude plugin install onbellek-sayaci --marketplace sta-logic/AISTA-Claude-Cache-Timer
```

### Claude Code Masaüstü Uygulamasında
İstem kutusunun yanındaki **`+`** simgesi > **Plugins** > **Add marketplace** (`sta-logic/AISTA-Claude-Cache-Timer`) > **Add plugin**.

## Komutlar

| Komut | İşlev |
| :--- | :--- |
| `/onbellek` | Anlık önbellek durumu, TTL modu, oturum istatistikleri |
| `/onbellek 5m` | Önbellek süresini elle 5 dakika olarak ayarla |
| `/onbellek 1h` | Önbellek süresini elle 1 saat olarak ayarla |
| `/onbellek auto` | Otomatik TTL öğrenme moduna dön |
| `/onbellek gizle` | Mesaj kutusu üstündeki bandı gizle |
| `/onbellek goster` | Gizlenen bandı tekrar göster |
| `/onbellek sicak` | Önbelleği hemen tazele (~0.1x okuma maliyeti) |

## Teknoloji

Saf TypeScript / TSX ile Claude Code eklenti API'si (`claude-code`) üzerinde yazılmıştır. Harici çalışma zamanı bağımlılığı veya üçüncü taraf sunucu çağrısı içermez; tüm sayaç ve durum verileri yerel Claude Code oturum deposunda tutulur.

## Proje Yapısı

```
AISTA-Claude-Cache-Timer/
├── .claude-plugin/
│   ├── plugin.json            # Eklenti kimliği, sürüm ve tip tanımı yolu
│   └── marketplace.json       # Claude Code marketplace tanımı
├── hooks/
│   ├── hooks.json             # Eklenti giriş modülü tanımı
│   └── register.tsx           # Sayaç mantığı, hook'lar, komutlar ve AbovePrompt arayüzü
├── types/
│   └── index.d.ts             # TypeScript durum ve eklenti tip tanımları
├── tests/
│   └── band.test.tsx          # Bant durumları için birim testleri
├── docs/
│   ├── overview.md            # Mimari, hook yaşam döngüsü ve otomatik TTL algoritması
│   ├── features.md            # Bant durumları, maliyet çarpanları ve komut referansı
│   ├── usage.md               # Kurulum ve günlük kullanım kılavuzu
│   └── screenshot.png         # Eklenti arayüz ekran görüntüsü
├── tsconfig.json              # TypeScript derleme ayarları
├── .gitignore                 # Git hariç tutma kuralları
├── LICENSE                    # MIT Lisansı
├── README.md                  # Türkçe ana dokümantasyon
└── README-EN.md               # İngilizce dokümantasyon
```

## Dokümantasyon

1. [Mimari ve Genel Bakış](./docs/overview.md): Claude Code hook yaşam döngüsü, atom durum şeması ve otomatik TTL öğrenme mantığı.
2. [Özellik ve Fonksiyon Referansı](./docs/features.md): bant durumları, Anthropic maliyet çarpanları, erken soğuma sebepleri ve komutlar.
3. [Kullanım Kılavuzu](./docs/usage.md): kurulum adımları, detay görünümü ve maliyet tasarrufu ipuçları.

## Gizlilik

Eklenti yalnızca mevcut Claude Code oturumundaki token kullanım metriklerini okur ve TTL tercihini yerel eklenti deposunda (`$.store`) saklar. Herhangi bir harici sunucuya veri göndermez.

## Lisans

[MIT Lisansı](./LICENSE) kapsamında dağıtılır. Telif hakkı (c) 2026 Stalogic.

## İletişim

- Web: [stalogic.net](https://stalogic.net)
- E-posta: [contact@stalogic.net](mailto:contact@stalogic.net)
