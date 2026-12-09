# Sürüm notları

## v2.3.0 · Aralık 2026

Oyunun dengesi, puanlaması, bölüm üretimi ve kayıt anahtarları değişmedi; yeni kayıt anahtarı yok.

**Yenilikler**
- **İniş halkası:** havadayken (zıplama, düşme) altındaki çatı yüzeyinde ince bir halka belirir ve yaklaştıkça küçülür. Gölge ayarından bağımsızdır, yani `Düşük` kalitede de görünür. "Hareketi azalt" açıkken boyutu sabit kalır, "Yüksek karşıtlık" açıkken sarıdır. Yalnızca görseldir; fiziğe dokunmaz.
- **"Sıradaki hedef" satırı:** bölüm sonuç kartında eksik yıldız varsa tek satır söyler: kaç lokum ya da kaç saniye kaldığı, düşmeden bitirme; süre yıldızı eksikse en çok zaman kaybedilen kapı ("Kapı 3: 1,2 sn geride"). Üç yıldızda satır çıkmaz.
- Tüm yeni metinler Türkçe ve İngilizce.

## v2.2.0 · Aralık 2026

Oyunun dengesi, puanlaması, bölüm üretimi ve mevcut kayıt anahtarları değişmedi; eklemeler geri bildirim ve kolaylık içindir.

**Yenilikler**
- **Hızlı yeniden başlat:** koşarken 1,5 sn içinde iki kez `R` (ilk basış yalnızca sorar); duraklatma menüsünde ve sonuç kartında tek `R`.
- **"Kıl payı!" geri bildirimi:** en az 0,4 sn havada kaldıktan sonra bir çatının kenarına inince ses, kıvılcım ve bildirim çıkar. Kıvılcım "Hareketi azalt" ayarında kapanır. Çarşı Turu sonuç kartında sayısı görünür.
- **Çarşı Turu rekor çizgisi:** kayıtlı rekora 50 m kala uyarı, rekor geçilince kutlama (koşu başına bir kez).
- **İstatistikler penceresi:** Başarımlar penceresindeki düğmeden açılır; oyun süresi, bitirilen bölüm, Çarşı Turu koşuları, lokum, düşme, devrilen tezgâh, en iyi zincir, kıl payı. Kayıt: `arena.carsi.stats` (yalnız tarayıcıda; `?auto`, `?nosave`, `?demo` ile yazılmaz).
- Tüm yeni metinler Türkçe ve İngilizce.

## v2.1.2 · Aralık 2026

**Düzeltmeler**
- HUD 'Süre' etiketi `statSmalls[1]` üzerinden 'Mesafe' öğesinin üzerine yazılıyordu; `statSmalls[2]` olarak düzeltildi.
- Müzik motorunda `[4,6,11,14][st%16] !== undefined` hatalı koşulu yüzünden hiç çalmayan darbuka tek vuruşu `includes` kontrolüyle düzeltildi.
- Tam ekran butonu `aria-pressed` durumu `syncSettings` ve `fullscreenchange` olayında güncelleniyor.
- Klavye odaklanması için canvas'a `tabindex="0" role="application"` eklendi.

## v2.1 · Kasım 2026

Oynanış, kayıt anahtarları ve oyunun adresi değişmedi; eski kayıtlarla açılır.

**Yenilikler**
- **Başarımlar:** 9 hedef (ilk yakalama, üç yıldız, lonca işaretleri, tezgâh zinciri, günlük meydan okuma, Çarşı Turu'nda 300 m...). Ana menüde "Başarımlar" düğmesi; açılınca küçük bir bildirim çıkar. Daha önce ilerleyen oyuncular için uygun olanlar sessizce açık gelir. Kayıt: `arena.carsi.ach` (yalnız tarayıcıda).
- **Sürüm etiketi ve "Yenilikler" penceresi:** ana menüde `v2.1 · Kasım 2026` ve Yenilikler düğmesi; Esc ile kapanır.
- **"Diğer oyunlar" bağlantısı:** ana menüden https://furkiozknn.github.io/ adresine.

**Düzeltmeler**
- Tarayıcı her açılışta `favicon.ico` isteyip 404 alıyordu; sekme simgesi eklendi.
- `theme-color` eklendi (mobil tarayıcı çubuğu oyunun rengine uyar).
- Sayfa açıklaması ve Open Graph kartı İngilizceydi ama sayfa dili Türkçeydi; açıklama Türkçe yapıldı, Twitter kartı alanları ve paylaşım görseli açıklaması eklendi.
- Bulunamayan adresler için `404.html` eklendi (oyuna ve merkez sayfaya bağlantı).
- `tools/smoke.mjs` ve `tools/gate.mjs`: Playwright'ın kendi tarayıcısı yoksa `PW_EXECUTABLE=<yol>` ile yerel bir Chromium tabanlı tarayıcı kullanılabilir.
