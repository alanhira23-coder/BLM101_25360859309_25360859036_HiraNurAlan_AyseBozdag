# BLM101_25360859309_25360859036_HiraNurAlan_AyseBozdag
Malzeme mühendisi ısı laboratuvarı simülasyonu — C dili ile 9 ısıl deney, pointer aritmetiği ve dinamik bellek yönetimi.
# Malzeme Mühendisi Isı Laboratuvarı Simülasyonu

Bu proje, sekiz farklı mühendislik malzemesi (**Alüminyum, Bakır, Demir, Gümüş, Altın, Kurşun, Titanyum ve Cam**) üzerinde gerçekleştirilen dokuz ısıl deneyi simüle eden konsol tabanlı bir C uygulamasıdır. Program yalnızca standart C kütüphaneleriyle geliştirilmiştir ve grafik arayüz ya da harici görsel kütüphane kullanmaz.

## Grup Üyeleri ve İş Bölümü

- **Hira Alan** — Öğrenci No: `25360859309` — Şube: `[Şube 1 ]`  
  Proje iskeleti, malzeme dizileri, girdi doğrulama (`eksiIseDuzelt`, `degerOku`), pointer tabanlı en büyük/en küçük bulma (`enleriBul`) ve **Deney 1–5** fonksiyonları.
- **Ayşe Bozdağ** — Öğrenci No: `25360859036` — Şube: `[Şube 1]`  
  Dinamik bellek ayırma (`yerAyir`), metin okuma (`yaziOku`), menü ve oturum özeti akışı, **Deney 6–9** fonksiyonları, testler ve proje raporu.

## Kapsanan Deneyler

1. **Isı Miktarı Deneyi (`isiMiktari`):** Kütle ve sıcaklık değişimine göre alınan/verilen ısı miktarını ($Q = m \cdot c \cdot \Delta T$) Joule cinsinden hesaplar.
2. **Sıcaklık Değişimi Deneyi (`sicaklikDegisimi`):** Isı miktarı ve kütleye göre sıcaklık değişimini ($\Delta T = Q / (m \cdot c)$) °C cinsinden hesaplar.
3. **Kütle Ölçüm Deneyi (`kutleHesapla`):** Hacme göre kütleyi ($m = \rho \cdot V$) kg cinsinden hesaplar.
4. **Isı Sığası Deneyi (`isiSigasi`):** Hacim üzerinden kütle ve özgül ısıyı kullanarak ısı sığasını ($C = m \cdot c$) J/K cinsinden hesaplar.
5. **Boyca Uzama Deneyi (`boyUzama`):** İlk boy ve sıcaklık değişimine göre boyca genleşmeyi ($\Delta L = L_0 \cdot \alpha \cdot \Delta T$) mm cinsinden ve son boyu m cinsinden verir.
6. **Hacimce Genleşme Deneyi (`hacimGenlesme`):** İlk hacim ve sıcaklık değişimine göre hacimce genleşmeyi ($\Delta V = V_0 \cdot (3\alpha) \cdot \Delta T$) $\text{cm}^3$ cinsinden hesaplar.
7. **Isı İletimi Deneyi (`isiIletimi`):** Alan, kalınlık ve iki taraf sıcaklığına göre iletilen ısı gücünü ($P = (k \cdot A \cdot (T_1 - T_2)) / d$) Watt cinsinden hesaplar.
8. **Isıtıcı Süresi Deneyi (`isitmaSuresi`):** Kütle, sıcaklık artışı ve ısıtıcı gücüne göre gerekli süreyi ($t = (m \cdot c \cdot \Delta T) / P$) saniye ve `dakika:saniye` biçiminde verir.
9. **Isıl Denge (Kalorimetre) Deneyi (`isilDenge`):** Malzeme ve suyun kütle/sıcaklık değerlerine göre denge sıcaklığını ($T_{\text{son}}$) °C cinsinden hesaplar ve ısı akış yönünü belirtir.

## Teknik Özellikler ve Kurallar

- Dizi tanımları dışında eleman erişimlerinde köşeli parantez (`[i]`) yerine **pointer aritmetiği** (`*(ptr + i)`) kullanılmıştır.
- Negatif girilen fiziksel büyüklükler üçlü (**ternary**) operatör (`?:`) ile pozitife çevrilmiştir.
- Her deneyde sonuç dizisi `malloc` ile dinamik olarak ayrılmış, `NULL` kontrolü yapılmış ve işlem sonunda `free()` ile serbest bırakılmıştır.
- `scanf` sonrası giriş tamponu temizleme ve sıfıra bölme / geçersiz aralık kontrolleri uygulanmıştır.

## Derleme ve Çalıştırma

`gcc` ile derlemek için terminalde kaynak dosyanın bulunduğu klasöre gidip şu komutu çalıştırabilirsiniz:

```bash
gcc -Wall -Wextra -std=c11 main.c -o lab_simulasyonu
./lab_simulasyonu
