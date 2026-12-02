# AISTA Claude Cache Timer v0.1.0 Kullanım Kılavuzu

Bu kılavuz, eklentinin kurulumunu, bant kontrollerini ve önbellek maliyetini düşük tutmak için pratik kullanım ipuçlarını özetler.

---

## 1. Kurulum

### Terminal oturumu içinden
```text
/plugin install onbellek-sayaci --marketplace sta-logic/AISTA-Claude-Cache-Timer
```

### Komut satırından (CLI)
```bash
claude plugin install onbellek-sayaci --marketplace sta-logic/AISTA-Claude-Cache-Timer
```

### Claude Code Masaüstü Uygulamasından
1. İstem kutusunun yanındaki **`+`** simgesine tıklayın.
2. **Plugins** > **Add marketplace** seçeneğine girin ve `sta-logic/AISTA-Claude-Cache-Timer` adresini ekleyin.
3. **Add plugin** ile `onbellek-sayaci` eklentisini etkinleştirin.

---

## 2. Günlük Kullanım Akışı

1. Yeni bir sohbet açtığınızda mesaj kutusunun üstünde `💤 Önbellek henüz yok` bandı görünür.
2. İlk mesajınızdan sonra geri sayım otomatik başlar ve önbellekte tutulan token miktarı (`🔥 ... · 128k token sıcak`) görüntülenir.
3. Uzun bir inceleme veya mola sırasında önbellek bitmeye yaklaştığında:
   - Bant sarıya döner (`⏳`) ve bir bildirim (toast) çıkar.
   - Yeni mesajınızı hemen gönderebilir veya henüz yazmaya hazır değilseniz **♻ Sıcak tut** düğmesine basarak önbelleği `~0.1x` maliyetle tazeleyebilirsiniz.
4. Önbellek süresi dolduysa bant `❄️ Önbellek soğuk` durumuna geçer; bir sonraki mesajın kaç token'ı baştan yazacağını görürsünüz.

---

## 3. Detay Görünümü ve Komutlar

- Bant sağındaki **`▾`** okuna bastığınızda ikinci bir özet satırı açılır:
  - Son istekte önbellekten okunan ve yeni yazılan token miktarı
  - Oturum boyunca önbellekten okunan toplam token
  - Oturumda yaşanan soğuk başlangıç (`misses`) sayısı
- Bandı geçici olarak ekrandan kaldırmak için **`✕`** düğmesine tıklayın veya `/onbellek gizle` yazın; geri getirmek için `/onbellek goster` kullanın.
- Otomatik TTL algılamasını beklemeden süreyi sabitlemek isterseniz `/onbellek 5m` veya `/onbellek 1h` yazın; tekrar otomatik moda dönmek için `/onbellek auto` yeterlidir.

---

## 4. Maliyet Tasarrufu İpuçları

- **Büyük bağlamda (100k+ token):** 1 saatlik önbelleğin soğumasını engellemek için son 5 dakikada **♻ Sıcak tut** kullanmak, soğuk başlangıçta tüm bağlamı `~20x` maliyetle yeniden yazmaktan çok daha ekonomiktir.
- **Küçük bağlamda veya oturum bitişinde:** Çalışmayı bitirdiyseniz **♻ Sıcak tut** düğmesine basmayın; eklenti sizin onayınız olmadan asla otomatik yenileme yapmaz.
- **Model değişimi öncesi:** Farklı bir modele geçmek mevcut önbelleği anında soğutur; bant bunu `model değişti` uyarısıyla bildirir.
