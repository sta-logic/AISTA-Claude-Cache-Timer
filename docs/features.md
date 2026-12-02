# AISTA Claude Cache Timer v0.1.0 Özellik ve Fonksiyon Referansı

Bu belge, eklentinin görsel durumlarını, Anthropic önbellek maliyet hesaplamalarını, bildirim eşiklerini ve `/onbellek` komutlarını ayrıntılı olarak listeler.

---

## 1. Bant Durumları (`AbovePrompt`)

| Durum | Görünüm | Açıklama |
| :--- | :--- | :--- |
| **Henüz önbellek yok** | `💤 Önbellek henüz yok: ilk mesaj tam fiyat yazılır` | Oturum yeni açıldığında veya `/clear` sonrası ilk istekten önce görünür. |
| **Tazeleniyor** | `♨️ Önbellek tazeleniyor…` | Model yanıt üretirken veya **♻ Sıcak tut** işlemi çalışırken görünür. |
| **Sıcak (Warm)** | `🔥 ▰▰▰▰▰▰▰▰▱▱▱▱ 42:00 · 1 sa · 128k token sıcak` | 12 hücreli ilerleme çubuğu, kalan süre (`mm:ss`), TTL etiketi ve sıcak token miktarı. |
| **Soğumak üzere (Warn)** | `⏳ ▰▰▱▱▱▱▱▱▱▱▱▱ 04:12 · 1 sa · 128k token sıcak [♻ Sıcak tut]` | Uyarı eşiğine girildiğinde bant sarıya döner, toast bildirimi çıkar ve **♻ Sıcak tut** düğmesi görünür. |
| **Soğuk (Cold)** | `❄️ Önbellek soğuk (10 dk önce soğudu) · sonraki mesaj ~128k token baştan, ~20× pahalı` | Süre dolduğunda veya erken geçersizleşme yaşandığında yeniden yazım maliyet katını gösterir. |

---

## 2. Maliyet Çarpanları ve Uyarı Eşikleri

Anthropic istem önbellekleme fiyat çarpanları (`hooks/register.tsx` sabitleri):

| Önbellek Ömrü (TTL) | Okuma Çarpanı | Yazma Çarpanı | Soğuk Başlangıç Katı (`Yazma / Okuma`) | Uyarı Eşiği |
| :--- | :--- | :--- | :--- | :--- |
| **5 dakika (`5m`)** | `0.1x` | `1.25x` | `~13x` | Son `1 dakika` (`60 sn`) |
| **1 saat (`1h`)** | `0.1x` | `2.0x` | `~20x` | Son `5 dakika` (`300 sn`) |

---

## 3. Erken Soğuma Sebepleri

Önbellek süresi dolmadan geçersiz hale geldiğinde bant sebebi doğrudan yazar:
- **`model değişti`:** Oturum içinde başka bir modele geçildiğinde (`classic.PostModelSwitch`).
- **`sohbet sıkıştırıldı`:** `/compact` çalıştırıldığında (`session.compact`).
- **`/clear`:** Oturum temizlendiğinde (`session.end`, `reason === 'clear'`) sayaç tamamen sıfırlanır.

---

## 4. `♻ Sıcak tut` Mekanizması (`keepWarm`)

- Kullanıcı **♻ Sıcak tut** düğmesine bastığında veya `/onbellek sicak` yazdığında tetiklenir.
- `$.model.fork({ prompt: 'Önbellek yenileme. Yalnızca "ok" yaz.' })` ile ana sohbet akışını kirletmeden minimal bir yenileme isteği atar.
- Önbellek hâlâ sıcaksa yalnızca okuma maliyeti (`~0.1x`) ödenerek süre başa sarılır; zaten soğumuşsa önbelleğin yeniden yazıldığı bilgisi döndürülür.
- Aynı anda çift tıklamayı önlemek için `view.isRefreshing` kilidi kullanılır.

---

## 5. Kontroller ve `/onbellek` Komutları

- **`▾` / `▴`:** Detay satırını açar/kapatır (son istekte okunan/yazılan token, oturumda önbellekten okunan toplam token ve soğuk başlangıç sayısı). Detay açıkken sıcak durumda da **♻ Sıcak tut** düğmesi erişilebilir olur.
- **`✕`:** Bandı gizler (önbellek takibi arka planda devam eder; `/onbellek goster` ile geri açılır).
- **`/onbellek`:** Durum özetini ve istatistikleri yazdırır.
- **`/onbellek 5m | 1h | auto`:** Önbellek ömrü modunu değiştirir ve kalıcı olarak kaydeder.
- **`/onbellek gizle | goster`:** Bandın görünürlüğünü değiştirir.
- **`/onbellek sicak`:** Önbelleği hemen tazeler.
