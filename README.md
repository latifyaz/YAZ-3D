# YAZ-3D — ürün kataloğu ve PWA

YAZ-3D, GitHub deposundan Netlify’a yayınlanan statik ürün kataloğudur. Ziyaretçiler ürünleri ve fotoğraf galerilerini görüntüler. Düzenleme paneli yalnızca kendi bilgisayarında, yerel sayfayı ?edit=1 ile açtığında görünür. Yönetim şifresi veya çevrimiçi yönetim servisi yoktur.

## Bilgisayarda katalog düzenleme

1. Proje klasöründeki index.html dosyasını yerel sunucuda aç. Örneğin VS Code’da Live Server eklentisi ile klasörü açıp Go Live düğmesine bas.
2. Açılan yerel adresin sonuna ?edit=1 ekle. Örnek: http://127.0.0.1:5500/index.html?edit=1. file:///.../index.html?edit=1 de denenebilir; tarayıcıların dosya adreslerinde depolama davranışı farklı olabileceğinden yerel sunucu daha kararlıdır.
3. Panelden ürün ve kategori ekle, düzenle veya sil. Görselleri URL ile ekleyebilir ya da JPG, PNG, WebP dosyası seçebilirsin. Seçilen dosyalar katalog JSON dosyasına gömülür; her görsel en fazla 5 MB olmalıdır.
4. Güncel kataloğu indir düğmesi catalog.json dosyasını indirir.
5. İndirilen dosyayla proje klasöründeki catalog.json dosyasını değiştir. Bu dosya GitHub’a gönderilecek güncel katalogdur.

Tarayıcıdaki yerel kaydetme yalnızca o tarayıcı profilinde görünür. Fotoğraf veya ürün düzenlemeleri diğer cihazlara kendiliğinden gitmez.

## GitHub ve Netlify ile otomatik yayın

### 1. Projeyi GitHub’a yükle

1. GitHub’da yeni bir depo oluştur.
2. Bu klasördeki index.html, app.js, styles.css, manifest.json, sw.js, catalog.json, assets ve README.md dosyalarını depoya yükle.
3. Her katalog güncellemesinde değiştirdiğin catalog.json dosyasını GitHub deposunda aynı dosyayla değiştir ve commit et. GitHub web arayüzünde depoda Add file → Upload files yoluyla dosyayı yükleyip değişikliği commit edebilirsin. [GitHub dosya yükleme yönergesi](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)

### 2. Netlify’ı GitHub’a bağla

1. Netlify hesabında Add new project → Import an existing project seç.
2. Git sağlayıcısı olarak GitHub’ı seçip hesabına izin ver.
3. Bu depoyu ve yayınlanacak dalı seç (genellikle main).
4. Bu statik proje için Build command alanını boş bırak; Publish directory alanını depo kökü (.) olarak ayarla.
5. Deploy ile ilk yayını başlat.

Netlify depoya bağlandıktan sonra GitHub’a gönderilen her commit için otomatik deploy başlatır. Eski Netlify Drop yayınına bağlama seçeneği görünmüyorsa aynı depodan yeni bir Netlify projesi oluşturup yeni site adresini kullan. [Netlify’dan Git deposu içe aktarma](https://docs.netlify.com/manage/projects/add-new-project/)

### 3. Güncellemeyi ziyaretçilere yayınla

Yerel editörde değişiklik yap → catalog.json indir → GitHub’daki catalog.json dosyasını güncelle ve commit et → Netlify deploy tamamlanınca site yeni kataloğu sunar. Açık sayfaların güncellenmesi için ziyaretçilerin sayfayı yenilemesi gerekir. GitHub ve Netlify otomatik yayın sağlar; tarayıcılar arasında canlı veri eşitlemesi sağlamaz.

## PWA

Site HTTPS üzerinden Netlify’da açıldığında tarayıcı menüsünden ana ekrana eklenebilir. Service worker sayfa dosyalarını çevrimdışı kullanım için önbelleğe alır ve catalog.json dosyasını ağdan güncel tutmaya çalışır. Yeni deploy sonrasında eski sürüm görünürse sayfayı yenile; telefon ana ekranındaki uygulamayı kapatıp yeniden aç.

## Görsel önerileri

- WebP veya JPEG ürün fotoğrafları için uygundur; şeffaf alan gerekiyorsa PNG kullan.
- Mobil açılışı hızlandırmak için görselleri yaklaşık 1200–1600 piksel genişlikte ve mümkünse 200–500 KB civarında tut.
- Editörde bilgisayardan eklenen görseller JSON içine gömüldüğü için catalog.json büyür. GitHub web arayüzü dosya yüklemelerinde dosya başına 25 MiB sınırı uygular; büyük kataloglarda görselleri optimize et veya URL ile bağla. [GitHub dosya ekleme sınırları](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)

## Sorun giderme

- Düzenleme paneli görünmüyorsa adresin localhost veya 127.0.0.1 ile açıldığını ve sonuna ?edit=1 eklendiğini kontrol et. Netlify’daki herkese açık sayfa düzenleme panelini açmaz.
- Netlify güncellemesi görünmüyorsa Netlify’da Deploys bölümünden son deploy’un tamamlandığını kontrol et; sonra siteyi yenile.
- Fotoğraf eklerken dosya tipi JPG, PNG veya WebP olmalı ve her dosya en fazla 5 MB olmalı.
