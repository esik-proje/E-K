# EŞİK

Türkiye'nin kültürel mirasını etkileşimli haritalar, geçmişe açılan tahminî canlandırmalar,
3B modeller ve eğitici oyunlarla keşfetmeyi sağlayan ve bu dijital deneyimin öğrenme etkisini
araştıran bir web ve mobil uygulama projesi. İlk örnek olarak Antalya'dan altı, İzmir ve Şanlıurfa'dan birer tarihî yer
eklendi. TÜBİTAK 2204-A Lise Öğrencileri Araştırma Projeleri için hazırlanıyor.

## Öne çıkanlar

- **İngilizce dil seçeneği:** Üstteki EN düğmesi (ya da adreste `?lang=en`) bütün arayüzü ve yer
  bilgilerini İngilizceye çevirir; seçim cihazda hatırlanır. Rehber şimdilik Türkçe cevap verir.
- **Kanıt katmanı:** Tarihçedeki her cümle kanıt düzeyine göre işaretlenir: kaynaklı bilgi,
  tahmin, tartışmalı ya da efsane. Kaynak numarasına basınca kaynağın türü de görünür
  (birincil kaynak, resmî kurum ya da ikincil kaynak). Her yerde "Tartışmalı ve Belirsiz
  Noktalar" bölümü, kaynakların ayrıştığı ya da yalnız tahmin yürüttüğü bilgileri toplar.
- **"Bu tahmin nasıl yapıldı?":** Yapay zekâ ile üretilen her canlandırmada, resmin nasıl
  hazırlandığı, ana öğelerinin kaynaktaki karşılığı ve hangi ayrıntıların tahmin olduğu yazar.
- **Öğretmenler İçin:** Öğretmen bir yer seçer, o yer için görev QR kodu oluşur. Öğrenciler
  QR'ı okutunca uygulama o yerde, 5 adımlık görev listesi ve 30 dakikalık sayaçla açılır.
- **Geçmişe Açılan Pencere (6 yerin hepsinde):** Pencere her yerde önce bir **tahminî
  canlandırma** ile açılır: kaynaklardaki bilgilerden yazılan tarifle yapay zekâya (Canva)
  çizdirilmiş, üzerinde "Yapay zekâ ile tahminî" yazan bir resim. Ardından bir yerin güncel fotoğrafı, aynı açıdan
  çizilmiş eski görselleriyle üst üste konur; çizgiyi kaydırarak dün ile bugün karşılaştırılır
  (Aspendos, Perge, Yivli Minare). Aynı açıdan eski görseli bulunmayan yerlerde (Termessos,
  Alanya Kalesi, Karain) dönemin belgeleri gösterilir; bu açıkça yazılır.
  Kesin, muhtemel ve tahminî bilgiler renkle ayrılır; her bilginin kaynağı gösterilir.
- **Zamanıma Göre Rota:** Seçilen başlangıç noktasından, verilen sürede gezilebilecek
  en yakın yerler.
  Sonuç, numaralı duraklarla haritada gösterilir ve kaydedilebilir.
- **Tarihsel Geçmiş ve efsaneler:** Kültür ve Turizm Bakanlığı ve UNESCO sayfalarından,
  kendi cümlelerimizle özetlenmiş, kaynaklı metinler; "Tanıtımı dinle" ile sesli okuma.
- **3B modeller:** Her yerde, kaynaklardaki ölçülerden programla kurulan "EŞİK modeli"
  (Aspendos tiyatrosu bugün ve Roma dönemi, Aspendos kenti ve su kemerleri, Perge Stadyumu,
  Karain kesit şeması, Yivli Minare ve camisi, Termessos Tiyatrosu, Kızıl Kule). Kaynakta
  ölçüsü olmayan kısımlar her modelin "Bu modeli nasıl yaptık?" bölümünde "temsilî" diye
  yazılıdır. Model programları (`*.py`) `3B-calisma/` klasöründedir. Ayrıca açık lisanslı (CC BY 4.0)
  Sketchfab modelleri, model sahibinin adıyla.
- **EŞİK Rehber (mini asistan):** Her yer sayfasında fotoğrafın köşesindeki düğmeyle açılır.
  İnternete bağlı bir sohbet robotu değildir; yalnız uygulamadaki kaynaklı cümlelerden cevap
  verir, bulamazsa "bulamadım" der. Her cevapta "Dinle" ve "Kaynaklar" vardır; destekleyen tarayıcılarda soru sesle de sorulabilir.
- **Mini oyunlar:** Yapboz, Eşleştirme ve kaynaklı sorulardan oluşan Bilgi Testi
  (37 soru; her sorunun altında "Kaynağı incele" bağlantısı).
- **Kişisel liste:** Favoriler, gezilen ve gitmek istenen yerler, rotalar ve oyun ilerlemesi
  yalnız kullanıcının kendi cihazında saklanır. Hiçbir kişisel bilgi (ad, e-posta, şifre) toplanmaz.
- Arama, kategoriler, ziyaret saatleri, paylaşma ve aranabilir kaynakça.

## Çalıştırma

`index.html` dosyasını tarayıcıda açmak yeterli; kurulum gerekmez. Telefonda tarayıcının
"Ana ekrana ekle" seçeneğiyle uygulama gibi kullanılabilir.

## Gelecek aşama

Hesap (e-posta ya da Google ile giriş) ve yorum sistemi kodda hazırdır ama henüz açılmadı;
açılması için Firebase kurulumu ve kişisel veriler için KVKK sürecinin tamamlanması gerekir.

## Kaynaklar ve görseller

Bilgilerin ve görsellerin kaynakları uygulamadaki **Kaynakça** sayfasında listelenir.
Eski çizimler Lanckoroński (1890–1892), *Städte Pamphyliens und Pisidiens* kitabından
ve Beaufort'un *Karamania* (1817) kitabındandır (telif süresi dolmuş; Internet Archive,
Wikimedia Commons). Görsellerin kullanım koşulları kendi kaynaklarına aittir.
