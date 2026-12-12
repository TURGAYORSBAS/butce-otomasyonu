# Bütçe uygulaması notları (taslak — Phase 2)

- **URL:** https://itbudget.koton.com.tr/budget/category-change
- **Sayfa başlığı:** "Bütçe Kategorisi Değiştirme" (menü: Bütçe Yönetimi → Bütçe Kategorisi Değiştirme)
- **Erişim:** Şirket ağı / VPN. Chrome'daki mevcut oturum kullanılıyor (Claude in Chrome).
- **Arayüz:** Ant Design benzeri; açılır listeler `combobox type="search"` (yazarak aranabilir).

## Sekmeler

### 1. Toplu Eşleştirme (varsayılan)
Seçilen bütçe(ler)de, "Eski" değerlere uyan TÜM satırları "Yeni" değerlere çevirir.

**Bütçe seçimi**
| Alan | Placeholder | Not |
|---|---|---|
| Yıl | Yıl seçin | |
| Bütçe Türü | Tür seçin | |
| Versiyon | Versiyon seçin | |
| Bölüm | Bölüm seçin | |
| Ülke | (Tüm ülkeler) | boş = tüm ülkeler |

**Eski → Yeni eşleştirme**
| Eski alan | Yeni alan | Kural (sayfadaki açıklamadan) |
|---|---|---|
| Mevcut Bölüm | Yeni Bölüm "(Bölüm değişmez)" | Mevcut bölüm yukarıdan gelir |
| Eski Bütçe Kalemi | Yeni Bütçe Kalemi | Zorunlu alan; Yeni boşsa değişmez |
| Eski Kategori | Yeni Kategori | Zorunlu alan; Yeni boşsa değişmez |
| Eski Alt Kategori "(Tüm alt kategoriler)" | Yeni Alt Kategori "(Alt kategorisiz — temizlenir)" | Eski boşsa kategori altındaki TÜM satırlar eşleşir; yalnızca alt kategorisizler için "(Alt kategorisiz)" seçilmeli |
| Eski Nitelik/Durum | Yeni Nitelik/Durum | Eski seçili + Yeni boş → alan BOŞ kaydedilir! |
| Eski İş Birimi | Yeni İş Birimi | Eski seçili + Yeni boş → BOŞ kaydedilir! |
| Eski Tedarikçi | Yeni Tedarikçi | Eski seçili + Yeni boş → BOŞ kaydedilir! |
| Eski Etiket | Yeni Etiketler (çoklu) | Eski seçili + Yeni boş → BOŞ kaydedilir! |

- Her seçilen Eski alan, diğer Eski listelerini yalnızca gerçekten var olan kombinasyonlarla daraltır (zincirleme filtre → sıra önemli, listeler yavaş yüklenebilir).
- Yeni değer seçmek için o alanın Eski değeri seçilmiş olmalı.
- 2026-12-11 tespiti: Eski Tedarikçi listesinde "boş / tedarikçisiz" seçeneği YOK (yalnızca gerçek firmalar). Tedarikçisi `-` olan satırlara Toplu ile tedarikçi atanamaz → Tekil Satır Düzenleme gerekir.
- 2026-12-11 tespiti: 2026/OPEX/Revize/1244, tüm ülkeler, Eski Kategori "1. Lisans Yönetimi & SaaS" altında yalnızca 1.1 ve 1.2 alt kategorileri kaldı (1.3 yok).
- Ülke boş "(Tüm ülkeler)" kalırsa "Eşleşen bütçe(ler)" 15 ülkeyi gösterir → değişiklik hepsine uygulanır.
- **Buton:** `Önizle` — kaydetme öncesi önizleme (sonraki adım henüz görülmedi).

### 2. Tekil Satır Düzenleme  ← KULLANICININ GÜNLÜK KULLANDIĞI SEKME
**Varsayılan bütçe seçimi (kullanıcı aksini söyleyene kadar):**
| Alan | Değer (sayfadaki yazımıyla) |
|---|---|
| Yıl | 2026 (seçenekler: 2027, 2026) |
| Bütçe Türü | OPEX (seçenekler: CAPEX, OPEX, Masraf) |
| Versiyon | Revize (3+9) Bütçe (diğeri: Orjinal Bütçe) |
| Bölüm | 1244-BT Yurtdışı İş Çözümleri&Finans (sayfa açılınca zaten seçili geliyor) |
| Ülke | Kazakistan — bölümde birden çok ülke olduğu için ZORUNLU; seçilmezse "Bu bölümde birden fazla ülkeye ait bütçe var — devam etmek için Ülke seçin" uyarısı çıkar |

Sıra: Yıl → Bütçe Türü → Versiyon → (Bölüm) → Ülke. Ülke seçilince satır tablosu yüklenir.

**Satır tablosu sütunları:** Bütçe Kalemi | Kategori | Alt Kategori | Nitelik/Durum | İş Birimi | Tedarikçi | Etiketler | Tutar | İşlem (`Değiştir` butonu). Tek sayfa, sayfalama var.

2026-12-11 itibarıyla 9 satır, hepsi `H1001 - Yazılım Bakım Onarım Gideri` / `1. Lisans Yönetimi & SaaS` / `1.3 Tasarım, Mühendislik & Özel Lisanslar` / Devam Eden Proje / Tedarikçi `-`:
| # | İş Birimi | Tutar |
|---|---|---|
| 1 | YD Mağazacılık | 1.718.625 TRY |
| 2 | YD Mağazacılık | 0 TRY |
| 3 | YD Mağazacılık | 204.893 TRY |
| 4 | YD Merkez | 112.000 TRY |
| 5 | YD Mağazacılık | 33.600 TRY |
| 6 | YD Merkez | 450.800 TRY |
| 7 | YD Merkez | 16.800 TRY |
| 8 | YD Merkez | 560.000 TRY |
| 9 | YD Merkez | 228.575 TRY |
Tutar formatı: `1.718.625 TRY` (nokta binlik ayırıcı).

**`Değiştir` → modal "Satırın Alanlarını Değiştir"**
- Üstte salt okunur özet: Mevcut Bölüm, Kategori, Alt Kategori, Nitelik/Durum, İş Birimi, Tedarikçi, Etiketler, **Açıklama** (satırı tanımlamak için en ayırt edici alan; ör. satır 1: "Retail sabit aylık bakım hizmeti alınacaktır - 24 Mevcut Eylül Global HR 24 X10 USD").
- Alanlar (mevcut değerlerle dolu gelir): *Yeni Bölüm, *Yeni Bütçe Kalemi, *Yeni Kategori, Yeni Alt Kategori, Yeni Nitelik/Durum, Yeni İş Birimi, Yeni Tedarikçi, Yeni Etiketler (* = zorunlu).
- Butonlar: `İptal`, `Kaydet` (modal altta, kaydırma gerekebilir), sağ üstte `×`.
- Yeni Kategori değişince Alt Kategori temizlenir ve yeni kategorinin alt listesi gelir.
- Tutar alanı YOK — bu sayfada tutar değişmez.

**Seçenek değerleri (tam yazım):**
- Kategoriler: `1. Lisans Yönetimi & SaaS`, `2. Kurumsal Uygulamalar & Projeler`, `3. Sistem & Sunucu & Veri Merkezi`, `4. Ağ & Siber Güvenlik`, `5. Donanım & Saha Sistemleri`, `6. BT Operasyon & Yönetişim`, `9. Ekstra Yazılan`, `EXPENSE`
- Kategori 2 alt kategorileri: `2.1 ERP & Çekirdek Sistemler ve Projeleri`, `2.2 CRM, E-Ticaret & Müşteri Sistemleri & Projeleri`, `2.3 Veri, İş Zekası & AI Sistemleri & Projeleri`
- Tedarikçi: arama kutusuna yazınca filtreler; `Retmind Llc` mevcut.

**Kullanıcının tarif ettiği günlük değişiklik:** Yeni Kategori = `2. Kurumsal Uygulamalar & Projeler`, Yeni Alt Kategori = `2.1 ERP & Çekirdek Sistemler ve Projeleri`, Yeni Tedarikçi = `Retmind Llc`. Diğer alanlar aynen kalır.

**Kayıt sonrası:** Ayrı onay adımı yok (kullanıcı beyanı). Kullanıcı kaydetmeden önce kontrol etmek istiyor.

## Açık sorular
- Hangi satır(lar) değişecek ve satır nasıl tanımlanacak (Açıklama? İş Birimi + Tutar?)
- Kaydet sonrası başarı/hata mesajı nasıl görünüyor? (ilk gerçek kayıtta gözlenecek)
- Kaydetme API çağrısı (endpoint + payload şekli)?
