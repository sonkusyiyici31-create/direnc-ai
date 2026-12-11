RESISTOR AI - ilk prototip

Özellik:
- Tablet tarayıcısında çalışan arayüz
- Canlı arka kamera görüntüsü
- Görüntüden dokunulan noktadaki rengi örnekleme
- 4/5/6 bant seçimi ve direnç/tolerans hesabı
- İlk ziyaret sonrası önbelleğe alınarak çevrimdışı açılabilen PWA

ÖNEMLİ KURULUM:
1) Bu klasörü HTTPS destekleyen bir statik site barındırıcısına yükle (ör. GitHub Pages).
2) Tabletinde sitenin HTTPS adresini Chrome ile aç.
3) Kamera iznini ver.
4) Tarayıcı menüsünden "Ana ekrana ekle" / "Uygulamayı yükle" seç.
5) İlk açılış ve önbellekleme tamamlandıktan sonra uygulamanın arayüzü internet olmadan açılabilir.

Kamera güvenliği:
Tarayıcılar kamerayı genellikle HTTPS veya localhost üzerinde açar. Dosyayı doğrudan indirip file:// üzerinden açmak kamerayı çalıştırmayabilir.

KULLANIM:
- Kamerayı başlat.
- Direnci yatay tut, bantları iyi ışıkta göster.
- Her bandın ortasına sırayla dokun.
- 4/5/6 bant sayısını doğru seç.
- Renk algılama yaklaşık RGB sınıflandırmasıdır; ışık, yansıma ve kamera beyaz dengesi hataya neden olabilir.
- Kesin ölçüm için multimetre gerekir.

Bu sürüm MVP'dir. İlk hedef kamera erişimi ve temel renk örnekleme akışını tabletinde doğrulamak. Sonraki sürümde otomatik bant konumu bulma, kalibrasyon ve daha iyi renk tanıma eklenebilir.
