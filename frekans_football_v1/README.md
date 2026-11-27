# Frekans Football 1.2

Futbol temalı bağımsız Frekans Online oyunu. 200 iki uçlu kart: 25 kart x 6 lig ve 50 ortak futbol kartı. Sadece futbolcu ve takım odaklı kartlar; başkan, yönetici ve teknik direktör desteleri kaldırıldı. Hazır kartlarda ipucu bir futbolcu veya takım adıdır (genellikle 1–2 kelime). Seçim anlık puan sıralaması değil; tarihsel tanınırlık ve başarıya göre editoryal seçimdir. Türkiye, İngiltere, İspanya, İtalya, Almanya ve Fransa; geçmiş ve günümüz futbolu. Canlı kadro listesi değildir. Kartların doğru cevabı yoktur.

## Yerel çalışma
Node.js 22+ ile `npm start`, ardından http://localhost:3000. 4–16 oyuncu, takım başına en az 2. `npm test` sunucu testi. `/offline.html` tek cihazlı futbol destesi (lig filtreleri çevrimiçi sürümde).

## Yayına alma
Mevcut `frekans-football` repository içindeki `frekans_football_v1/` klasörüne bu güncellemenin dosyalarını yükleyin; klasörü yeniden adlandırmayın. Mevcut `frekans-online` reposuna yüklemeyin. Render GitHub bağlantısı üzerinden yeni Web Service: Frankfurt, Free, Node, main, build `npm install && npm test`, start `npm start`, health `/health`, Auto-Deploy On Commit. `render.yaml` alternatif Blueprint ayarıdır. Alt klasör halinde yüklediyseniz Root Directory `frekans_football_v1` seçin veya komutlarda önce o dizine geçin. Tahsis edilecek alan adı müsaitliğe bağlıdır.

## Oyun
Davet linki yalnızca hedef lobiye katılım gösterir. Genel/takım sohbeti, özel kartlar, gizli hedef, 2/3/4 puan bölgeleri, bonus, geri dönüş ve uzatma. Ana ekrandaki Nasıl oynanır? kitapçığında interaktif örnek kadran. Lig, futbolcu, takım veya ortak futbol destesi seçilir. Özel kartlar lobi süresince RAM'de kalır.

## Sınırlar
Oyun küçük arkadaş gruplarına yöneliktir; lobiler ve mesajlar RAM'de, yeniden başlatmada silinir. Tek sunucu örneği. Ücretsiz hizmet boşta uyuyabilir. Sesli sohbet ve canlı futbol verisi yoktur. Kulüpler ve liglerle resmi bağlantı yoktur. Kamuya geniş çapta açmadan önce marka/telif, gizlilik, moderasyon ve yük testi değerlendirilmelidir.

## Kulüp kapsamı
- tr: Galatasaray, Fenerbahçe, Beşiktaş, Trabzonspor, Başakşehir
- eng: Manchester United, Liverpool, Arsenal, Manchester City, Chelsea
- esp: Real Madrid, Barcelona, Atlético Madrid, Sevilla, Athletic Bilbao
- ita: Juventus, Inter, Milan, Napoli, Roma
- ger: Bayern Münih, Borussia Dortmund, Bayer Leverkusen, RB Leipzig, Eintracht Frankfurt
- fra: Paris Saint-Germain, Marsilya, Lyon, Monaco, Lille
