# Frekans Football 1.0

Futbol temalı bağımsız Frekans Online oyunu. 699 özgün iki uçlu kart. Türkiye, İngiltere, İspanya, İtalya, Almanya ve Fransa; geçmiş ve günümüz futbolu. Canlı kadro veya başkan listesi değildir. Kartların doğru cevabı yoktur.

## Yerel çalışma
Node.js 22+ ile `npm start`, ardından http://localhost:3000. 4–16 oyuncu, takım başına en az 2. `npm test` sunucu testi. `/offline.html` tek cihazlı futbol destesi (lig filtreleri çevrimiçi sürümde).

## Yayına alma
Yeni `frekans-football` repository açın; bu klasörün içeriğini köke yükleyin. Mevcut `frekans-online` reposuna yüklemeyin. Render GitHub bağlantısı üzerinden yeni Web Service: Frankfurt, Free, Node, main, build `npm install && npm test`, start `npm start`, health `/health`, Auto-Deploy On Commit. `render.yaml` alternatif Blueprint ayarıdır. Alt klasör halinde yüklediyseniz Root Directory `frekans-football` seçin veya komutlarda önce o dizine geçin. Tahsis edilecek alan adı müsaitliğe bağlıdır.

## Oyun
Davet linki yalnızca hedef lobiye katılım gösterir. Genel/takım sohbeti, özel kartlar, gizli hedef, 2/3/4 puan bölgeleri, bonus, geri dönüş ve uzatma. Ana ekrandaki Nasıl oynanır? kitapçığında interaktif örnek kadran. Lig veya konu destesi seçilir. Özel kartlar lobi süresince RAM'de kalır.

## Sınırlar
Oyun küçük arkadaş gruplarına yöneliktir; lobiler ve mesajlar RAM'de, yeniden başlatmada silinir. Tek sunucu örneği. Ücretsiz hizmet boşta uyuyabilir. Sesli sohbet ve canlı futbol verisi yoktur. Kulüpler ve liglerle resmi bağlantı yoktur. Kamuya geniş çapta açmadan önce marka/telif, gizlilik, moderasyon ve yük testi değerlendirilmelidir.
