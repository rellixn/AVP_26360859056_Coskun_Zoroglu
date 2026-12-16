# Isıl Deneyler Laboratuvar Simülasyonu

**Bursa Teknik Üniversitesi · Bilgisayar Mühendisliği**
**Algoritmalar ve Programlama · Proje Ödevi · 2026-2027 Güz Dönemi**

| | |
|---|---|
| **Hazırlayan** | [Ad Soyad] |
| **Öğrenci No / Şube** | [Öğrenci No] / [Şube] |
| **Çalışma şekli** | Bireysel |
| **Dil** | C (C11) |

---

## Proje Hakkında

Bu proje, bir malzeme mühendisinin laboratuvarda **sekiz farklı malzeme** üzerinde yaptığı ısıl deneyleri taklit eden, **konsol tabanlı** bir simülasyondur. Program yalnızca C dili ile yazılmıştır, yalnızca metin çıktısı üretir; grafik arayüz ya da görsel kütüphane kullanılmamıştır.

Program açıldığında mühendisin adı ve laboratuvar sicil numarası alınır. Ardından deney menüsü gösterilir, seçilen deney için gerekli değerler istenir ve hesaplama sekiz malzemenin her biri için ayrı ayrı yapılır. Sonuçlar bir **"deney tutanağı"** başlığı altında alt alta yazdırılır, her deneyin sonunda en yüksek ve en düşük sonucu veren malzeme belirtilir.

**Program akışı:**

```
Mühendis bilgisi → Menü → Deney seçimi → Değer girişi → 8 malzemede hesaplama → Sonuç + en yüksek / en düşük malzeme → Menüye dönüş
```

Menüde `0` girilince program, o oturumda yapılan deney sayısını gösteren kısa bir özet yazdırıp kapanır.

---

## Deneyler

Tüm hesaplamalarda SI birimleri (kg, m, s, J, W, K) kullanılır. Sıcaklıklar °C girilir, sıcaklık farkı için 1 °C = 1 K kabul edilir.

| No | Deney | Girdiler | Formül | Çıktı |
|---|---|---|---|---|
| 1 | Isı Miktarı | m, ΔT | Q = m·c·ΔT | Q (J) |
| 2 | Sıcaklık Değişimi | Q, m | ΔT = Q / (m·c) | ΔT (°C) |
| 3 | Kütle Ölçüm | V | m = ρ·V | m (kg) |
| 4 | Isı Sığası | V | C = ρ·V·c | C (J/K) |
| 5 | Boyca Uzama | L₀, ΔT | ΔL = L₀·α·ΔT, L = L₀ + ΔL | ΔL (mm), L (m) |
| 6 | Hacimce Genleşme | V₀, ΔT | ΔV = V₀·(3α)·ΔT | ΔV (cm³) |
| 7 | Isı İletimi | A, d, T₁, T₂ | P = k·A·(T₁ − T₂) / d | P (W) |
| 8 | Isıtıcı Süresi | m, ΔT, P | t = m·c·ΔT / P | t (s) ve dk : sn |
| 9 | Isıl Denge (Kalorimetre) | m₁, T₁, m₂, T₂ | T_son = (m₁·c·T₁ + m₂·c_su·T₂) / (m₁·c + m₂·c_su) | T_son (°C) |

### Malzeme Verileri

Değerler ders kitaplarındaki oda sıcaklığı yaklaşık değerleridir. Suyun özgül ısısı `c_su = 4186 J/kg·K` olarak `#define` ile tanımlanmıştır.

| İndis | Malzeme | Özgül ısı c (J/kg·K) | Özkütle ρ (kg/m³) | Boyca uzama katsayısı α (1/K) | Isı iletkenliği k (W/m·K) |
|---|---|---|---|---|---|
| 0 | Alüminyum | 900 | 2700 | 23 × 10⁻⁶ | 237 |
| 1 | Bakır | 385 | 8960 | 17 × 10⁻⁶ | 401 |
| 2 | Demir | 450 | 7870 | 12 × 10⁻⁶ | 80 |
| 3 | Gümüş | 235 | 10490 | 19 × 10⁻⁶ | 429 |
| 4 | Altın | 129 | 19300 | 14 × 10⁻⁶ | 318 |
| 5 | Kurşun | 128 | 11340 | 29 × 10⁻⁶ | 35 |
| 6 | Titanyum | 523 | 4510 | 8.6 × 10⁻⁶ | 22 |
| 7 | Cam | 840 | 2500 | 9 × 10⁻⁶ | 1.0 |

---

## Derleme ve Çalıştırma

Gereksinim: herhangi bir C derleyicisi (GCC önerilir).

```bash
gcc main.c -o deney -std=c11
./deney          # Windows'ta: deney.exe
```

Code::Blocks ya da VS Code kullanıyorsanız `main.c` dosyasını açıp derleyip çalıştırmanız yeterlidir.

---

## Örnek Kullanım

Deney 1 (Isı Miktarı), m = 1 kg, ΔT = 10 °C girişi için:

```
Seciminiz: 1
Kutle giriniz (kg): 1
Sicaklik degisimi giriniz (C): 10

========== DENEY TUTANAGI ==========
Muhendis : Ad Soyad
Sicil No : 12345
Deney 1 : Isi Miktari Deneyi
Girdiler : m = 1.00 kg, dT = 10.00 C
------------------------------------
Aluminyum : Q =    9000.00 J
Bakir     : Q =    3850.00 J
Demir     : Q =    4500.00 J
Gumus     : Q =    2350.00 J
Altin     : Q =    1290.00 J
Kursun    : Q =    1280.00 J
Titanyum  : Q =    5230.00 J
Cam       : Q =    8400.00 J
------------------------------------
En yuksek : Aluminyum (9000.00 J)
En dusuk  : Kursun (1280.00 J)
Yorum : dT pozitif, cisim isi aldi.
```

Oturum `0` ile kapatıldığında:

```
Oturum Ozeti: 1 deney yapildi.
```

> Çıktılar, konsol kodlama sorunlarını önlemek için Türkçe karakter kullanmadan (ASCII) yazdırılmaktadır.

---

## Kod Yapısı

Proje tek bir kaynak dosyadan (`main.c`) oluşur.

| Bileşen | Görevi |
|---|---|
| `malzemeler`, `ozgulIsi`, `ozKutle`, `boycaUzama`, `isiIletkenligi` | Malzeme adları ve dört ayrı özellik dizisi. Hepsi aynı indislidir (0: Alüminyum, 7: Cam). |
| `deneyler` | Menüde gösterilen deney adları |
| `tutanak_basilgi` | Mühendis adı, sicil no ve seçilen deney başlığını yazdırır |
| `enBuyukKucuk` | Sonuç dizisinde en yüksek ve en düşük değerin indisini bulan ortak fonksiyon |
| `deney1` … `deney9` | Her deneyin hesaplamasını ve çıktısını ayrı fonksiyonda yapar |
| `dkSnYazdir` | Saniye cinsinden süreyi "dk : sn" biçiminde yazdırır (Deney 8) |
| `main` | Mühendis bilgisi, menü döngüsü, girdi alma ve doğrulama, oturum özeti |

### Öne Çıkan Teknik Özellikler

- **Pointer aritmetiği:** Dizi elemanlarına köşeli parantez yerine `*(dizi + i)` ile erişilir. Malzeme dizileri ve kullanıcıdan alınan değerler fonksiyonlara pointer olarak gönderilir.
- **Dinamik bellek:** Her deneyde 8 elemanlı sonuç dizisi `malloc` ile ayrılır, ayırma başarısızsa (`NULL`) uyarı verilir, yazdırma bitince `free` ile serbest bırakılır.
- **Ortak karşılaştırma fonksiyonu:** En yüksek/en düşük malzeme tüm deneylerde `enBuyukKucuk` ile bulunur. Karşılaştırma işaretli değerlerle yapılır, eşitlikte indisi küçük olan malzeme seçilir.
- **Struct kullanılmamıştır;** malzeme bilgileri aynı indisli paralel dizilerde tutulur.

---

## Girdi Doğrulama ve Hata Yönetimi

| Durum | Programın davranışı |
|---|---|
| Negatif kütle, hacim, uzunluk, alan, kalınlık ya da güç | Ternary operatör (`?:`) ile mutlak değere çevrilir (`if` ve `abs`/`fabs` kullanılmaz) |
| Sıcaklıklar ve sıcaklık farkları (Deney 8'deki ΔT hariç), Deney 2'deki Q | Negatif girilebilir; negatif sonuç "cisim ısı verdi" olarak yorumlanır |
| Deney 2'de m = 0 | Uyarı verilir, değer yeniden istenir |
| Deney 7'de d = 0 | Uyarı verilir, değer yeniden istenir |
| Deney 8'de P = 0 veya ΔT < 0 | Uyarı verilir, değer yeniden istenir |
| Deney 9'da m₁ = m₂ = 0 | Uyarı verilir, iki değer yeniden istenir |
| Menü dışı seçim (örn. 12 veya −3) | Uyarı verilir, menüye dönülür |

---

## Bilinen Sınırlamalar

- Sayı beklenen yere harf girilirse `scanf` değeri okuyamaz; bu durum şu an ayrıca ele alınmamıştır.
- Konsol çıktıları Türkçe karakter içermez (ASCII).
- Başlangıç sıcaklığı istenmediği için Deney 1 ve 2'de "son sıcaklık" gösterilmez, yalnızca değişim hesaplanır.

---


## Dosyalar

```
.
├── main.c        # Kaynak kod
└── README.md     # Bu dosya
```
