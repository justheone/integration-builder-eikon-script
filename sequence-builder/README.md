# Sequence Builder (deneysel)

Sequence Builder, önceden EIKON'da çizilmiş `.logicsymbol` şablonlarından bir kontrol programı oluşturan bir EIKON script'idir. Ekipman tipini ve seçenekleri seçersiniz, script ilgili bölümleri açık olan programa sırayla ekler ve şablonlardaki `{EQUIP}` gibi işaretleri sizin girdiğiniz değerlerle değiştirir.

Integration Builder'daki `logic.append { symbol(...) }` yöntemini kullanır. Script bölümler arasında wire çizmez; her bölüm kendi içinde bağlıdır, bölümler birbirleriyle label'lar üzerinden haberleşir. İncelenen örnek programlarda (AHU, VAV, egzoz fanı) bölümler arasında hiç wire yoktu.

## Kurulum

1. Bu klasördeki `templates` klasörünü `C:\WebCTRL9.0\resources\sequencebuilder\templates` olacak şekilde kopyalayın.
2. `Sequence Builder.logic-script` dosyasını EIKON'da Tools → Scripts → Configure… → Add… ile ekleyin.
3. Boş bir program açıp Tools → Scripts → Sequence Builder ile çalıştırın.

Script sadece standart Java Swing kullanır, `groovy-swing` gerektirmez.

## Şablon klasörü

```
templates\
  exhaust_fan\
    sections.txt
    oa_conditions.logicsymbol
    run_conditions.logicsymbol
    ...
```

`sections.txt` bölümleri çizim sırasıyla listeler. Her satır `<dosya> ; <seçenek>` şeklindedir. Seçenek boşsa bölüm her zaman eklenir; doluysa sadece arayüzde o seçenek işaretliyse eklenir.

```
oa_conditions.logicsymbol ;
ef_control.logicsymbol ;
ef_vfd.logicsymbol ; vfd
```

## İşaretler (token)

Şablonlarda şu yerlere `{ANAHTAR}` şeklinde işaret koyabilirsiniz:

- yazı figürleri (text figure)
- mikrobloklarda: display name, description, property page text, alarm text, return text

`{EQUIP}` her zaman ekipman adıyla değiştirilir. Diğerleri arayüzdeki "Values" kutusuna satır satır `ANAHTAR=değer` olarak yazılır. Değeri verilmemiş işaretler program oluşturulduktan sonra bir uyarıda listelenir.

## Nokta tablosu (fiziki I/O ve network adresleri)

Arayüzdeki "Point table" alanına bir CSV dosyası verirseniz, script bölümleri ekledikten sonra programdaki mikroblokların özelliklerini bu tablodan doldurur. Böylece her noktanın hangi expander'ın hangi girişine/çıkışına bağlı olduğu ya da network'te hangi adresten geldiği programa yazılır.

- İlk satır başlıktır. `reference name` sütunu zorunludur ve mikrobloğun reference name'i ile eşleşir.
- Diğer her sütunun başlığı, EIKON'daki özellik adıdır. Özellik adlarını görmek için `Property Dump.logic-script` ile bir programı inceleyin. Sık kullanılanlar: `expander`, `input number`, `input type`, `sensor type`, `output number`, `output type`, `actuator type`, `address`, `communications enabled`, `default value`, `display name`.
- Boş hücreler atlanır. Ayraç `;` ya da `,` olabilir (Türkçe Excel'in CSV'si `;` kullanır). Ondalık değerlerde virgül de kabul edilir.
- Eşleşmeyen reference name'ler ve mikroblokta olmayan özellikler sonuç penceresinde ve Output'ta listelenir.

Örnek: `templates/exhaust_fan/points_example.csv`

## Şablon hazırlama

1. Kaynak programı (örneğin `dumbo_ef_sched_vfd.equipment`) EIKON'da açın.
2. Tek bir bölüm kalacak şekilde diğer bölümleri silin.
3. İsterseniz isimlere `{EQUIP}` gibi işaretler ekleyin.
4. Bölümü `.logicsymbol` olarak kaydedin ve `templates\<ekipman_tipi>` klasörüne koyun.
5. Her bölüm için tekrarlayın, sonra `sections.txt` dosyasına ekleyin.

## Bilinen sınırlar

- EIKON'un script API'sinin belgesi yok; script, Integration Builder'ın kullandığı çağrılarla sınırlı. Gerçek EIKON'da henüz test edilmedi.
- Aynı reference name'e sahip iki bölüm eklenirse EIKON'un nasıl davrandığı henüz bilinmiyor.
- Program bir seferde tek ekipman için oluşturulur.
