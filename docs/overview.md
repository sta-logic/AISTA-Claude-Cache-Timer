# AISTA Claude Cache Timer v0.1.0 Mimari ve Genel Bakış

Bu belge, **AISTA Claude Cache Timer** (`onbellek-sayaci`) Claude Code eklentisinin mimarisini, hook yaşam döngüsünü, atom tabanlı durum şemasını ve otomatik TTL öğrenme algoritmasını açıklar.

---

## 1. Genel Eklenti Mimarisi

Eklenti, Claude Code'un yerel eklenti çalışma zamanı (`claude-code`) üzerinde çalışan tek bir modül (`hooks/register.tsx`) ve ona eşlik eden tip tanımları (`types/index.d.ts`) ile birim testlerinden (`tests/band.test.tsx`) oluşur.

- **`.claude-plugin/plugin.json`:** Eklenti adını (`onbellek-sayaci`), sürümünü (`0.1.0`) ve TypeScript tip dosyasını tanımlar.
- **`.claude-plugin/marketplace.json`:** Eklentinin Claude Code marketplace üzerinden kurulabilmesini sağlar.
- **`hooks/hooks.json`:** Eklenti giriş noktası olarak `./register.tsx` dosyasını kaydeder.
- **`hooks/register.tsx`:** Tüm yaşam döngüsü olaylarını dinler, `/onbellek` komutunu kaydeder ve `AbovePrompt` bileşenini oluşturur.

---

## 2. Hook Yaşam Döngüsü

| Hook | Görev |
| :--- | :--- |
| `session.start` | Kayıtlı `ttlMode` ve `learnedTtl` değerlerini `$.store` üzerinden yükler, `/onbellek` komutunu kaydeder ve 1 saniyelik geri sayım zamanlayıcısını (`$.clock.every(1000)`) başlatır. |
| `turn.step` | Yalnızca ana iş parçacığındaki (`e.agentId === undefined`) model isteklerini izler. `cache_read_input_tokens` ve `cache_creation_input_tokens` değerlerini okur, oturum toplamını günceller ve otomatik TTL öğrenmesini çalıştırır. |
| `session.compact` | `/compact` sonrası bağlam değiştiği için önbelleği `cold: 'compact'` olarak işaretler. |
| `session.end` | `e.reason === 'clear'` olduğunda tüm önbellek durumunu başlangıç değerine (`EMPTY`) sıfırlar. |
| `classic.PostModelSwitch` | Model değiştiğinde önbelleği `cold: 'model'` olarak işaretler; `ttlMode === 'auto'` ise yeni modelin `e.cache_ttl` bilgisini alır. |
| `command.run` (`onbellek`) | `/onbellek` alt komutlarını (`5m`, `1h`, `auto`, `gizle`, `goster`, `sicak` ve durum özeti) işler. |
| `ui.render` (`AbovePrompt`) | Mesaj kutusunun üstündeki tek satırlık önbellek bandını ve genişletilebilir detay satırını çizer. |

---

## 3. Durum Şeması (Atoms & Kalıcı Depo)

Eklenti, Claude Code'un `atom` API'si ile 5 reaktif durum tutar:

```typescript
interface PluginState {
  'onbellek-sayaci': {
    cache: CacheInfo   // Son istek zamanı, token sayısı, okuma/yazma, cold sebebi, misses, savedTokens
    ttlMode: TtlMode   // 'auto' | '5m' | '1h'
    ttl: Ttl           // Etkin önbellek ömrü: '5m' | '1h'
    now: number        // 1 saniyede bir güncellenen saat damgası
    view: View         // { isHidden, isExpanded, isRefreshing }
  }
}
```

Kalıcı ayarlar `$.store` üzerinde yalnızca 2 anahtarla saklanır:
- `ttlMode`: Kullanıcının seçtiği mod (`auto`, `5m` veya `1h`).
- `learnedTtl`: Otomatik olarak öğrenilen son geçerli TTL (`5m` veya `1h`).

---

## 4. Otomatik TTL Öğrenme Algoritması

`ttlMode === 'auto'` iken iki ana istek arasındaki süre (`gap = sentAt - before.lastAt`) **5.5 dakika ile 59 dakika** arasındaysa ve bağlam **2048 token'dan büyükse**:
- `cache_read_input_tokens > cache_creation_input_tokens` ise önbellek 5 dakikadan uzun yaşamıştır -> `1h` olarak öğrenilir.
- Aksi halde önbellek 5 dakika dolmadan soğumuştur -> `5m` olarak öğrenilir.
- Öğrenilen değer hem anlık `ttl` atom'una hem de `$.store` deposuna kaydedilir.
