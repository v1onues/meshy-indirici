# Meshy İndirici

Meshy.ai modellerini ve dokularını tek tıkla indirmeni sağlayan Türkçe Chrome eklentisi.

Meshy İndirici, Meshy.ai üzerinde ürettiğin 3D modelleri yerel arşivine daha hızlı alman için hazırlanmıştır. Oturum bilgini tarayıcı içinden algılar, modellerini listeler, `.glb` dosyalarını ve varsa ilişkili doku haritalarını indirmeni sağlar.

## Özellikler

- **Türkçe arayüz**: Popup ekranı, durum mesajları ve hata bildirimleri Türkçedir.
- **Otomatik oturum algılama**: API anahtarı girmen gerekmez; Meshy.ai hesabında oturum açmış olman yeterlidir.
- **Model indirme**: Modelleri doğrudan `.glb` olarak indirir.
- **.meshy çözme desteği**: Şifreli `.meshy` dosyalarını Meshy.ai sekmesindeki yerel WASM iş akışıyla `.glb` çıktısına dönüştürür.
- **Doku indirme**: Temel renk, metalik, pürüzlülük ve normal haritalarını toplu indirebilir.
- **Model bilgileri**: Önizleme görseli, tarih, model durumu, yüz ve tepe noktası sayıları gibi bilgileri gösterir.
- **Yerel çalışma**: Modeller ve token bilgisi harici bir sunucuya gönderilmez.

## Görseller

<img src="https://i.ibb.co/HLkSqhYS/image.png" alt="image" border="0"><br />
<img src="https://i.ibb.co/CKLyw3YH/image.png" alt="image" border="0"><br />

## Kurulum

1. Bu projeyi bilgisayarına indir veya klonla.

   ```bash
   git clone https://github.com/v1onues/meshy-indirici
   cd meshy-indirici
   ```

2. Chrome'da eklentiler sayfasını aç.

   ```text
   chrome://extensions/
   ```

3. Sağ üstten **Geliştirici modu** seçeneğini etkinleştir.

4. **Paketlenmemiş öğe yükle** düğmesine tıkla.

5. Proje klasörünü seç.

## Kullanım

1. [Meshy.ai](https://meshy.ai) hesabına giriş yap.
2. Meshy.ai sekmesinin tamamen yüklenmesini bekle.
3. Tarayıcı araç çubuğundan **Meshy İndirici** eklentisini aç.
4. **Modelleri Getir** düğmesine tıkla.
5. Listelenen modellerden istediğini indir:
   - **GLB İndir** ile modeli indir.
   - **Dokuları İndir** ile modelin doku haritalarını indir.

> Not: `.meshy` formatındaki modellerin çözülebilmesi için açık bir Meshy.ai sekmesi gerekir.

## İndirilen Dosyalar

Eklenti dosyaları varsayılan olarak Chrome indirme yöneticisi üzerinden indirir. Modeller ve dokular `meshy_models/` klasörü altında düzenlenir.

## Nasıl Çalışır?

```mermaid
graph TD
    A[Meshy.ai Sekmesi] --> B[Oturum Token'ı Algılama]
    B --> C[Arka Plan Servisi]
    C --> D[Meshy API Üzerinden Model Listesi]
    D --> E[Popup Arayüzü]
    E --> F[Model veya Doku İndirme]
    F --> G[Yerel İndirme Klasörü]
```

Şifreli `.meshy` dosyalarında eklenti, Meshy.ai sekmesindeki yerel şifre çözme iş parçacığını kullanır. İşlem tarayıcı içinde gerçekleşir ve dönüştürülen `.glb` dosyası standart indirme olarak kaydedilir.

## Gizlilik

- Token bilgisi Chrome'un yerel depolama alanında tutulur.
- Model verileri üçüncü taraf bir sunucuya gönderilmez.
- Eklenti yalnızca Meshy.ai ve Meshy varlık alan adlarında çalışır.
- İndirme işlemleri Chrome'un yerleşik indirme sistemiyle yapılır.

## Sorun Giderme

| Sorun | Çözüm |
| :--- | :--- |
| **Token bulunamadı** | Meshy.ai sekmesini yenile, oturumunun açık olduğundan emin ol ve birkaç saniye bekledikten sonra tekrar dene. |
| **Modeller listelenmiyor** | İnternet bağlantını ve Meshy.ai hesabına giriş yapıp yapmadığını kontrol et. |
| **.meshy modeli indirilemiyor** | Açık bir Meshy.ai sekmesi olduğundan ve sayfada en az bir 3D model görüntülediğinden emin ol. |
| **Dokular inmiyor** | Modelde doku haritaları olmayabilir veya Chrome çoklu indirme izni isteyebilir. |

## Geliştirme

Bu proje bağımlılıksız, sade bir Chrome Manifest V3 eklentisidir.

Temel dosyalar:

- `manifest.json`: Eklenti izinleri ve giriş noktaları.
- `popup.html`: Eklenti popup arayüzü.
- `popup.js`: Popup davranışı ve indirme düğmeleri.
- `background.js`: Meshy API istekleri ve indirme işlemleri.
- `content.js`: Token yakalama ve `.meshy` çözme akışı.
- `main_world.js`: Meshy.ai sayfasındaki WASM yetkilendirme bilgisini yakalama kancası.
- `styles.css`: Popup arayüz stilleri.

## Yasal Not

Bu araç, kendi Meshy.ai hesabında erişebildiğin modelleri kişisel arşivine indirmeyi kolaylaştırmak için hazırlanmıştır. Meshy.ai kullanım koşullarına ve indirdiğin içeriklerin lisanslarına uymak senin sorumluluğundadır.

## Lisans

Bu proje MIT lisansı ile yayımlanmıştır. Ayrıntılar için `LICENSE` dosyasına bak.
