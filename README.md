# EŞİK

Türkiye'nin kültürel mirasını etkileşimli haritalar, geçmişe açılan tahminî canlandırmalar,
3B modeller ve eğitici oyunlarla keşfetmeyi sağlayan ve bu dijital deneyimin öğrenme etkisini
araştıran bir web ve mobil uygulama projesi. İlk örnek olarak Antalya'dan altı tarihî yer
eklendi. TÜBİTAK 2204-A Lise Öğrencileri Araştırma Projeleri için hazırlanıyor.

## Öne çıkanlar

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
  verir, bulamazsa "bulamadım" der. Her cevapta "Dinle" ve "Kaynaklar" vardır.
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

## Yapay zekâ kullanımı

EŞİK'in fikri, kapsamı, içerik kuralları ("kaynağını görmediğimiz bilgiyi eklemiyoruz"), kaynak
araştırması ve araştırma tasarımı öğrenciye aittir. Kodlama, 3B model programları ve eski
çizimlerin fotoğraflarla hizalanması gibi teknik işlerde yapay zekâdan (Claude, Anthropic)
yardım alındı; öğrenci bu işleri yönlendirdi, her sonucu denetledi ve son kararları verdi.
Pencere'deki tahminî canlandırma resimleri Canva'nın yapay zekâsıyla üretildi ve uygulamada
"Yapay zekâ ile tahminî" diye açıkça işaretlenir. Ayrıntı proje raporundaki beyandadır.
