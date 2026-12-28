# YAZ-3D — ürün kataloğu ve PWA

Site statik olarak Netlify’da yayınlanır. Ürün adı, açıklaması, kategorisi ve fotoğraf yolları catalog.json dosyasındadır. Gerçek fotoğraf dosyaları depo kökündeki images/ klasöründe durur. Görseller Base64 olarak JSON’a gömülmez.

## Yerelde düzenleme

1. YAZ-3D depo klasörünü GitHub Desktop ile klonla.
2. Bu klasörün içinde images adlı klasör oluştur veya mevcut olanı kullan.
3. Yeni fotoğrafları önce images/ klasörüne kopyala. JPG, PNG veya WebP kullan; fotoğraf başına 5 MB sınırını aşma. Dosya adlarını benzersiz tut.
4. VS Code Live Server ile depo içindeki index.html dosyasını aç ve adresin sonuna ?edit=1 ekle. Örnek: http://127.0.0.1:5500/index.html?edit=1
5. Ürün düzenleyicisinde fotoğrafları images/ klasöründen seç. Kaydedince catalog.json içine yalnızca görsel yolları yazılır. Açıklama ve kategori düzenlemeleri de catalog.json içinde tutulur.
6. Fotoğraf kaldırmak üründen yalnızca görsel yolunu siler. Artık kullanılmayan dosyayı images/ klasöründen ayrıca silebilirsin.

Düzenleyici değişiklikleri bu tarayıcıda yerel olarak saklar. Düzenlemeleri yayınlamak için Güncel catalog.json dosyasını indirip depo içindeki catalog.json ile değiştir; eklediğin fotoğraf dosyalarını da images/ klasörüne kopyala. catalog.json ve images/ değişikliklerini birlikte GitHub’a gönder.

## GitHub Desktop ile tek commit

1. GitHub Desktop’ta YAZ-3D deposunu aç.
2. catalog.json dosyasını depo içindeki dosyayla değiştir; yeni görselleri depo içindeki images/ klasörüne koy.
3. GitHub Desktop Changes bölümünde catalog.json ve images/ dosyalarının tümünün listelendiğini kontrol et.
4. Summary alanına örneğin “Ürün kataloğunu ve görselleri güncelle” yazıp Commit to main, ardından Push origin düğmesine bas.

Tüm görsel ve katalog değişiklikleri bir commit içinde gönderilebilir.

## Netlify yayınlama

Netlify projesi GitHub deposuna bağlıysa push edilen commit otomatik deploy başlatır. Deploy tamamlanınca katalog güncellenir. Açık sayfalardaki ziyaretçilerin yeni içeriği görmesi için sayfayı yenilemesi gerekir. Netlify Drop ile elle yayınlanmış bir site GitHub commit’lerini kendiliğinden takip etmez; GitHub deposunu Netlify’a bağla.

## Görseller ve bant genişliği

Ürün kartlarında loading=lazy kullanılır. Ayrı dosyalardaki ekran dışı fotoğraflar, ziyaretçi sayfayı aşağı kaydırana kadar indirilmeyebilir. Bir görsel açıldığında aynı dosya yeniden kullanılabilir ve tarayıcı/service worker önbelleğinden gelebilir. Görselleri WebP/JPEG olarak optimize etmek aktarımı azaltır. Ürün açıklamaları ve fotoğraf yolları küçük catalog.json içinde kalır.

Site HTTPS üzerinden Netlify’da açıldığında telefonda ana ekrana eklenebilir. Service worker catalog.json ve yüklenen görselleri önbelleğe alır; yeni deploy sonrasında eski görünüm varsa sayfayı yenile.
