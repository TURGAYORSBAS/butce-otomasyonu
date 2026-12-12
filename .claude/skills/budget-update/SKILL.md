---
name: budget-update
description: Apply my daily budget category changes on itbudget.koton.com.tr for one country via Tekil Satır Düzenleme, 2026 only. Use when I say /budget-update, "update budget", or "bütçe güncelle". Arguments like "Ülke: Kazakistan, Tedarikçi: X Firma" override the defaults.
---

# /budget-update — Günlük bütçe satırı güncelleme

Sayfa: https://itbudget.koton.com.tr/budget/category-change
Bunlar gerçek şirket bütçeleri. Kullanıcıyla **Türkçe** konuş.

Kullanıcının argümanları: `$ARGUMENTS`
Örnekler: `Ülke: Kazakistan` · `Ülke: Gürcistan, Tedarikçi: X Firma`

## Parametreler

Argümanları `Anahtar: Değer` çiftleri olarak, virgülle ayrılmış biçimde oku. Verilmeyen her alan için varsayılanı kullan.

| Parametre | Varsayılan | Not |
|---|---|---|
| Ülke | **yok — zorunlu** | Verilmemişse SOR, tahmin etme |
| Yıl | 2026 | |
| Tür | OPEX | |
| Versiyon | Revize (3+9) Bütçe | |
| Bölüm | 1244-BT Yurtdışı İş Çözümleri&Finans | |
| Satırlar | **Ülkedeki tüm satırlar** | Filtre yok. Mevcut kategori/alt kategori ne olursa olsun her satır değiştirilir |
| Yeni Kategori | 2. Kurumsal Uygulamalar & Projeler | |
| Yeni Alt Kategori | 2.1 ERP & Çekirdek Sistemler ve Projeleri | |
| Yeni Tedarikçi | Retmind Llc | |

Bu alanlara **asla dokunma**: Bölüm, Bütçe Kalemi, Nitelik/Durum, İş Birimi, Etiketler, Açıklama, Tutar.

Kullanıcının verdiği bir değer listede birebir yoksa en yakın seçeneği kendin seçme. Bulduğun seçenekleri göster ve sor.

## Hız kuralları
- Sayfayı **metin olarak** oku: `get_page_text`, `find`, `read_page` (filter: interactive). Ekran görüntüsünü yalnızca metinle anlaşılmayan bir durumda al (açılan listenin yeri, beklenmedik görünüm). Gerekirse küçük `scale` ya da `zoom` kullan.
- Tıklamaları `find` / `read_page` ref'leriyle yap, koordinatla değil. Tek istisna: Değiştir penceresinde açılmış listenin seçenekleri. Bunlara ekran görüntüsündeki konumla tıkla.
- Adımları `browser_batch` ile grupla. Sabit `wait` koyma. Yalnızca bir liste ya da tablo henüz yüklenmemişse 1 sn bekle.
- Her seçimden sonra ayrı kontrol yapma. Bütçe seçimini bir kez, en sonda `get_page_text` ile doğrula. Kayıttan sonra da tek bir son kontrol yap.

## Akış

### 0. Hazırlık
1. Parametreleri çıkar. **Ülke yoksa dur ve sor.**
2. Kullanılacak değerleri kısa bir listeyle göster (varsayılan mı, kullanıcıdan mı geldiğini belirt) ve devam et.

### 1. Sayfayı aç
1. Claude in Chrome: `tabs_context_mcp` (createIfEmpty) çağır, grubun boş sekmesini kullan, sayfaya git.
2. Giriş sayfası çıkarsa kullanıcıdan giriş yapmasını iste, "tamam" demesini bekle. Şifreyi asla sen yazma.
3. Sayfa açılmazsa VPN/şirket ağını kontrol etmesini söyle ve dur.

### 2. Tekil Satır Düzenleme (varsayılan ve tek yöntem)
Kullanıcı kararı (2026-12-11): **Toplu Eşleştirme sekmesine girme.** Doğrudan Tekil Satır Düzenleme'den çalış. Yalnızca **2026** yılı; **2027'yi asla seçme**.
Kullanıcı kararı (2026-12-12): **Her satırda `Kaydet`e basmadan önce kullanıcıya sor ve onay bekle.** Önceden verilmiş genel onay yok; bir satırın onayı sonraki satırlar için geçmez.

**2a. Bütçe seçimi:** `find "Tekil Satır Düzenleme tab"` → tıkla. Sonra Yıl → Bütçe Türü → Versiyon → Bölüm → Ülke (yöntemler aşağıdaki tabloda). Ardından `get_page_text` ile beşini birden doğrula.
- Yıl **2026** değilse (ör. 2027 seçildiyse) satırlara dokunma; Yıl'ı düzelt ve yeniden doğrula.
- Ülke listede yoksa dur ve sor; listede gördüğün ülkeleri de yaz.

**2b. Satır listesi:** Tabloyu `get_page_text` ile oku (sayfalama varsa tüm sayfalar). Kullanıcı kararı (2026-12-11): **hedef/filtre yok, ülkedeki tüm satırlar değiştirilir.** Mevcut kategorisi zaten 2. / 2.1 olan satırlar da açılıp yeniden seçilip kaydedilir. Başlangıçtaki listeyi (Bütçe Kalemi + İş Birimi + Tutar) not al ve satır sayısını tek satırla yaz. Tablo boşsa "Bu ülkede satır yok" de ve bitir.

**2c. Her satır için:**
1. `find "Değiştir button in table row"` → `Değiştir`e bas.
2. Pencerenin üstündeki "Mevcut ..." özetini oku (Açıklama log için).
3. **Yeni Kategori:** kutuya tıkla → ekran görüntüsü al → listede görünen `2. Kurumsal Uygulamalar & Projeler` seçeneğine tıkla. Değer zaten aynı olsa bile listeden yeniden seç.
4. **Yeni Alt Kategori:** kategoriden sonra kutuya tıkla → ekran görüntüsü al → görünen `2.1 ERP & Çekirdek Sistemler ve Projeleri` seçeneğine tıkla. Değer zaten aynı olsa bile yeniden seç.
5. **Yeni Tedarikçi:** `Retmind Llc` değilse kutuya tıkla → `Retmind` yaz → görünen seçeneğe tıkla (liste kutunun üstünde açılır).
6. **Kaydet'ten önce ekran görüntüsü al ve kontrol et:** Kategori = 2. Kurumsal, Alt Kategori = 2.1 ERP, Tedarikçi = Retmind Llc; Bölüm, Bütçe Kalemi, Nitelik/Durum, İş Birimi, Etiketler "Mevcut" değerlerle aynı. Tutmazsa İptal et, dur ve sor.
7. **Kullanıcıya sor ve bekle:** Satırı (Bütçe Kalemi + İş Birimi + Tutar) ve kaydedilecek değerleri (Kategori / Alt Kategori / Tedarikçi, önce → sonra) kısaca göster, ayrı bir paragrafta "Bu satırı kaydedeyim mi?" diye sor. Pencereyi açık bırak.
   - "Evet / tamam / kaydet" → `Kaydet`e bas.
   - "Hayır" ya da başka bir yanıt → `İptal`e bas, satırı log'da "kullanıcı kaydetmedi" olarak işaretle ve sonraki satıra geç (kullanıcı durmamı istediyse dur).
   - Onay beklerken pencere kapanmışsa ya da değerler değişmişse kaydetme: pencereyi yeniden aç, 3–6. adımları tekrarla, yeniden sor.
8. `Kaydet`e bas (yalnızca 7. adımdaki onaydan sonra).
9. Kaydetmeden sonra liste yeniden sıralanabilir. Sıra numarasına güvenme. Tabloyu `get_page_text` ile yeniden oku ve henüz işlenmemiş satırı Bütçe Kalemi + İş Birimi + Tutar ile (gerekirse penceredeki Mevcut Açıklama ile) bul. Aynı değerlere sahip birden çok satır varsa Açıklama'dan ayırt et ve işlenenleri not tut. Her satırdan sonra kısa ilerleme yaz (ör. "3/9 tamam").

> Toplu Eşleştirme yalnızca kullanıcı açıkça isterse kullanılır. O sekmeyle ilgili kısıtlar (Ülke boş kalırsa tüm ülkeler etkilenir, Eski Tedarikçi'de "boş" seçeneği yok, Önizle sonrası kullanıcının "OK"u beklenir) `docs/budget-app-notes.md` dosyasında.

### 3. Durma kuralları (her adımda geçerli)
Şunlardan biri olursa dur ve ne gördüğünü yaz:
- hata mesajı, uyarı ya da beklenmedik bir açılır pencere,
- beklenmeyen bir değer (tutar değişmiş, satır kaybolmuş, başka ülke etkilenmiş),
- bir seçenek listede yoksa,
- aynı işlem 2 denemede olmuyorsa.

### 4. Bitiş (tek son kontrol)
1. Tekil Satır Düzenleme tablosunu `get_page_text` ile **bir kez** oku. Şunları kontrol et: tüm satırlar 2. Kurumsal / 2.1 ERP / Retmind Llc, tutarlar ve satır sayısı başlangıçtakiyle aynı. Son hali tablo olarak göster.
2. Log yaz: `logs/YYYY-MM-DD-<ülke>.md` (ülke küçük harf, Türkçe karakterler sadeleştirilmiş). Aynı gün ikinci çalıştırmada sona ekle. İçerik: tarih/saat, parametreler, her satır için önce → sonra ve sonuç (✅/❌), atlanan satırlar ve nedeni.
3. Açtığın sekmeyi kapat.
4. **Yöntem notu:** Bu çalıştırmada bir alanı seçmenin daha hızlı ya da daha güvenilir bir yolunu bulduysan, ya da tablodaki bir yöntem işe yaramadıysa, aşağıdaki "En hızlı seçim yöntemleri" tablosunu güncelle. Satıra tarihi yaz ve kullanıcıya tek satırla bildir.

## Dikkat (sayfa hakkında pratik notlar)

### En hızlı seçim yöntemleri
"Doğrulandı" sütunu, yöntemin gerçekten denenip çalıştığı tarihi gösterir. Doğrulanmamış bir yöntem ilk denemede çalışmazsa ekran görüntüsü al ve bu tabloyu düzelt.

| Alan | En hızlı yöntem | Doğrulandı |
|---|---|---|
| Sekme geçişi | `find "Tekil Satır Düzenleme tab"` → ref'e tıkla | 2026-12-11 |
| Bütçe seçimi (tek batch) | Sekmeye geçtikten sonra `find` ile 5 combobox ref'ini al, sonra tek `browser_batch`: Yıl ref tıkla → `ArrowDown` `Enter` (2026) · Tür ref tıkla → `ArrowDown` `Enter` (OPEX) · Versiyon ref tıkla → `ArrowDown` `Enter` (Revize) · Bölüm ref tıkla → `1244` yaz → `Enter` · Ülke ref tıkla → ülke adını yaz → `Enter` · 1 sn bekle → `get_page_text` ile doğrula | 2026-12-11 (iki kez) |
| Yıl uyarısı | Tıkla + `ArrowDown ArrowDown Enter` 2027 seçti; yalnızca bir `ArrowDown` kullan. Doğrulamada 2027 görürsen düzelt | 2026-12-11 |
| Değiştir butonu | `find "Değiştir button in table row"` → ref'e tıkla | 2026-12-11 |
| Yeni Kategori / Alt Kategori (pencere) | Kutu ref'ine tıkla → ekran görüntüsü → **görünen** seçeneğe koordinatla tıkla. Gizli `option` ref'ine tıklama (yanlış seçer). Yazıp `Enter` güvenilir değil | 2026-12-11 |
| Yeni Tedarikçi (Tekil pencere) | Kutuya tıkla → `Retmind` yaz → seçeneğe tıkla (liste kutunun üstünde açılır) | 2026-12-11 |
| Kaydet (Tekil pencere) | Pencereyi aşağı kaydır → `Kaydet`. Ref yoksa `find "Kaydet"` | 2026-12-11 |
| Sonuç kontrolü | `get_page_text` ("Satır güncellendi" mesajı + tablo) | 2026-12-11 |

**Bilinen tuzaklar:**
- ⚠️ **Değiştir penceresinde gizli (hidden) `option` ref'lerine tıklama.** 2026-12-11'de "2. Kurumsal" ref'ine tıklamak "1. Lisans"ı seçti, kategori değişince alt kategori temizlendi ve satır yanlış kaydedildi. Doğru yol: kutuyu aç → ekran görüntüsü al → görünen seçeneğe tıkla. Yeni Kategori her zaman `2. Kurumsal Uygulamalar & Projeler`, Yeni Alt Kategori her zaman `2.1 ERP & Çekirdek Sistemler ve Projeleri` seçilir; değer zaten aynı olsa bile listeden yeniden seçilir.
- **Kaydet'ten önce pencereyi mutlaka ekran görüntüsüyle kontrol et** (Kategori, Alt Kategori, Tedarikçi). Bu, ekran görüntüsünün zorunlu olduğu tek yer.
- Koordinatla tıklama bir kez kaydı (viewport değişmişti) ve tıklama soldaki menüde "Yeni Bütçe"ye gitti. Sayfa içindeki her tıklamada ref kullan.
- Aynı listeye art arda iki kez tıklamak listeyi açıp kapatır.

- **Açılır listeler:**
  - Yıl / Bütçe Türü / Versiyon listelerinde arama yok. Ref ile tıkla. Liste açılmazsa `ArrowDown` ile aç, sonra `ArrowDown` + `Enter` ile seç. Sıra: Yıl [2027, 2026], Tür [CAPEX, OPEX, Masraf], Versiyon [Orjinal Bütçe, Revize (3+9) Bütçe]. Yazıp Enter'a basmak listenin **ilk** seçeneğini seçer, dikkat.
  - Bölüm / Ülke / Kategori / Alt Kategori / Tedarikçi listelerinde arama var: tıkla, yaz (ör. `1244`, `Amerika`, `Lisans`, `Retmind`), tek eşleşme varsa `Enter`.
  - İlk tıklama bazen listeyi açmaz, ikinci tıklama kapatır. Tıklamadan sonra liste açık değilse `ArrowDown` kullan.
- **Toplu Eşleştirme formu** (read_page interactive sırası): Yıl, Tür, Versiyon, Bölüm, Ülke, Mevcut Bölüm, Yeni Bölüm, Eski/Yeni Bütçe Kalemi, Eski Kategori, Eski Alt Kategori, Yeni Kategori, Yeni Alt Kategori, Eski/Yeni Nitelik, Eski/Yeni İş Birimi, Eski/Yeni Tedarikçi, Eski Etiket / Yeni Etiketler, `Önizle`. Ref numaraları her yüklemede değişebilir; `find` ile al.
- Ülke seçilmeden bütçe satırının altında "Eşleşen bütçe(ler)" olarak tüm ülkeler listelenir. Ülke seçince bu tek ülkeye inmeli; Önizle'den önce kontrol et.
- Yeni Alt Kategori boş "(Alt kategorisiz — temizlenir)" kalırsa alt kategori **silinir**. Mutlaka 2.1'i seç.
- **Tekil Satır Düzenleme penceresi:** üstte "Mevcut ..." özeti var. Alanlar mevcut değerlerle dolu gelir. Kategori değişince alt kategori temizlenir. Tedarikçi listesi kutunun üstünde açılır. `Kaydet` pencerenin altındadır (`find` ile ref al). Kayıt sonrası "Satır güncellendi" mesajı çıkar.
- **Tam seçenek adları:** `1. Lisans Yönetimi & SaaS`, `2. Kurumsal Uygulamalar & Projeler`, `2.1 ERP & Çekirdek Sistemler ve Projeleri`, `Retmind Llc`. Türkçe karakterler ve `&` birebir eşleşmeli.
- **Tutar formatı:** `1.718.625 TRY`. Metin olarak karşılaştır.
- Ekran boyutu değişebiliyor. Koordinatla tıklama yerine ref kullan.
- Sil gibi alert/confirm açabilecek butonlara dokunma.
- Detaylı notlar: `docs/budget-app-notes.md`.
