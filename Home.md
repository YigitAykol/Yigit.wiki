Yazılım Geliştirme Yaşam Döngüsü
Yazılım geliştirme de her türlü üretim de olduğu gibi bir takım süreçlere dayanır, bu sürece kısaca SDLC denmektedir.
Yazılım geliştirme yaşam döngüsü nedir ve ne işe yarar?
SDLC proje yönetim protokollerine verilen genel bir isimlendirmedir ve projeyi bir düzlemde tutmaya yarar.  Farklı yaklaşımlar mevcuttur ama protokol tiplerine geçmeden önce genel prensiplere bakmakta fayda var.
Bunlar başlıca beş ana maddeye ayrılabilir. Bunlar sırası ile planlama, analiz, tasarım, uygulama ve bakımdan oluşur. Bu temel ilkeler esas alınarak çeşitli yaklaşımlar geliştirilmiştir ama ilk olarak bu ilkelere değinmek gerekir.
1.Planlama: Ürünü kullanıcısının hedefleri, çözülmek istenen problem belirlenerek bir maliyet tablosu çıkartılır.
2.Analiz: Bazı kaynaklar bu adıma ihtiyaç analizi de demektedir. Problemin doğası ve kapsamı, olası çözüm önerileri ile sonuçta elde edilecek ilerlemenin bir tahmini yapılır. Burada dikkat edilmesi gereken en önemli şeyin müşteri üretici ilişkisidir bunun nedeni yazının devamında bolca değineceğimiz gibi değişen gereksin- imlerin hem üretici hem de tüketiciye zaman ve sermaye kaybına yol açmasıdır.                                                           Aynı zaman da üreticiye düşen bir diğer görev ise hem hukuki, mali, yazılım içeren vb. her türlü karşılıklı işin yazılı olarak dokümanlarının tutulmasıdır.
3.Tasarım: Tasarımın sözlükteki anlamı bir sanat eserinin, bir yapının veya herhangi bir teknik ürününün izleyeceği yollu tarif eden bir sözcüktür. Tasarım sözlükteki anlamını karşılar şekilde genel gereksinimler toplandıktan sonra işin nasıl yapılması gerektiğini tarif eden bir kılavuzdur. Yazılım geliştirmede üç temel tasarım seviyesi bulunur.
     3.1.Mimari tasarım: Her biri, bir biri ile iletişim halindeki birleşenlerden oluşan yazılım sistemi tasarımına, mimari tasarım denilmektedir. Bu tasarımcıya çözüm odaklı fikirler vermesinde de yardımcı olur.
     3.2.Yüksek seviyeli tasarım: Mimari tasarımın çok birleşenden oluşan daha soyut yapısını alt sistemlere ve modüllere daha somut bir şekilde böler. Bu seviye aynı zamanda da modüller arası ilişkilerin bütününü de tarif eder.
    3.3.Detaylı tasarım: Modüller arası ilişkilerdeki mantıksal ilişkiyi göz önüne serer.
Not: Bu tasarım süreçlerinde hiyerarşi diyagramları, sözde kod, use-case ve uml diyagramları kullanılabilir.
4.Geliştirme: Asıl kodlamanın yapıldığı yerdir.
5.Test: Ürün hakkında hataları yakalamak için yapılan tetkikler de denilebilir. Aynı zamanda agile(çevik) yaklaşımında kurucularından Kent Beck’e göre test aşaması okuması ve anlaması kolay, maliyeti düşük, güvenilir, programın üzerindeki değişikliklere tepki verebilecek şekilde yazılmalıdır.
6.Uygulama: Ürünün piyasaya sokulması.
7.Bakım veya evrim süreci: Yapılan hataların düzeltilmesi ve aynı zamanda yeni özelliklerin eklenmesidir. Üretici ve kullanıcı arasında bir adam saat ilkesi dahilinde ir anlaşma imzalanır, belirli adam saat üstü işlerden ek gelir istenebilir.
**Şimdi sırası ile farklı SDLC yöntemlerini inceleyelim.





1.Waterfall Modeli: İlk defa 1970 yılında Wiston W. Royce tarafından resmileştirilmiştir. En temel modeldir. Prensiplerin lineer bir şekilde uygulanmasıdır. Bir aşama bitmeden diğer adımlara geçilmez.  Uygulamada dikkat edilmesi gereken taraflarından biri de iyi gereksinimlerin iyi tanımlanması gerekliliğidir. Kullanıcı süreç içinde pek fazla bulunmaz. Her aşama için test yapılabilir.

2. V model: İlk defa Alman hükümetinin kullandığı sistem geliştirme metodolojisidir. Waterfall                       modelinin geliştirilmiş bir versiyonudur.
Kodlama ve uygulamadan sonra işlem terse dönerek her adım test edilir. Bu neden ile V modeli denmektedir.  Bazı kaynaklar modelin test aşamasında fark edilen hatalar sonucu ne yapılması gerektiğini belirmemekte olduğunu ve çokta esnek olmadığını söylemektedir.
Dikkat edilmesi gereken konular ise analize dikkat edilmeli ve kullanılan teknoloji iyi bilinmelidir.
3.Prototipleme modeli: 1960-1970’lı yıllar arası kullanılan tekil üretime karşı 1976 da  Frederick P.Brooks tarafından ortaya atılmıştır. Yapılmak istenen programın öncüllerinin üretilmesidir. Asıl amacı müşterinin                                                                  isteklerinin daha iyi anlaşılmasıdır. İki tipi vardır.
3.1. Tek kullanımlık prototip kullanımı:
            1.Plan ve ön analiz
            2.Analiz 
            3.Tasarım
            4.Uygulama ve prototip üretimi 
            Not: Burada bahsedilen prototip üretim sonucu direkt olarak kullanılmaz. Bu prototip müşteriye örnek göstermek içindir
            5.Uygulama: Burada ürün piyasaya çıkartılır.
3.2. Evrimsel prototip kullanımı: Müşteriden alınan geri bildirim ile prototip evrimleşir.
        1.İhtiyaç analizi
        2.Analiz
        3.Prototip
        4.Kullanıcı ile görüşme 
Not: Bu adımdan sonra yeniden tasarım, kodlama ve test yapılır.
       5.Ürün piyasaya çıkar.
3.3.Artırımlı prototip  kullanımı: Ayrı ayrı prototiplerin birleştirilmesi ile son ürün elde edilir.
      1.Planlama
      2.Analiz
      3.Tasarım
Not: Buradan sonra istenilen sayıda adıma bölünebilir.
      5.Her biri için ayrı ayrı geliştirme, test ve kullanıcı ile görüşme yapılır.

3.4.Extreme prototip kullanımı: Daha çok web tabanlı ve kullanıcı etkileşimli projelerde kullanılır.                                Üç aşaması vardır.
  1.HTML sayfalarından oluşan statik bir prototiptir.
  2.Ekranlar simüle edilmiş hizmet katmanları ile kodlanır.
  3.Servis üzerine uygulanır.

3.5.Spriral Modelleme: Spiral Model: 1986 yılında Barry Boehm tarafından yayımlanmıştır.                                  Prototipleme ve Waterfall modelinin bir nevi birleşiminden ortaya çıkmıştır.
Büyük, pahalı ve karmaşık projelerde kullanılmaktadır. Bolca risk analizi bulundurur. Kullanıcı katkısı çok önemlidir fakat sonuca ulaşmak çok zaman ve maliyetlidir. Çok fazla doküman tutmak gereklidir.


4.Artırımlı Model(iterative and incremental model) : Mini Waterfall döngülerinden oluşur. Ayrıca mini V modelleriyle de yapılabilir. Planlama ve analiz çok iyi olmaz ise döngüler arası kalıtım sorun olabilir.
Küçük parçalardan oluşan sistemlerde kullanılabilir. Waterfall modeline göre daha fazla müşteri iletişimi                  sağlar. İşlevleri ve özellikleri sıraya sokmak zor olabilir.


5.Agile model(Çevik yazılım geliştirme): Kent Beck ile beraber on yedi diğer yazılımcının ortak bildirisi ile tanımlanmıştır. 
     1.Manifestoya göre ekip içi ve kullanıcı arası iletişim dahil olmak üzere bireysel iletişime önem verilmesi gereklidir.                       
     2.Süreçler daha basit ve anlaşılabilir olmalıdır.  
     3.Cesaret de çok önemli bir unsurdur yani bir işi gerekirse tekrar yapılmalıdır.
     4.Kodlar grup tarafından ortaklaşa şekilde sahiplenilmelidir.
     5.Temiz kodlama önemlidir.
Not: Kent Beck son zamanlarda  yayımladığı bir yazısında yazılım sektöründe en büyük problemin işin teknik kısmından çok  iletişim kısmı olduğunu söylemektedir. 
5.1.Extrem Programlama: Agile yaklaşımlarından biridir. Farklı olarak kodlamadan önce test programı yazılır. Çiftli programlama tekniği uygulanabilir. Kısa aralıklı sürümler ile üretim yapılır.
Not: Çiftli programlama aynı anda iki programcı bir işe odaklanarak hata payını azaltır. Bu yöntem ile yazılan programın hata payı çok azalabilir ama çalışanın baskı altında hissetme olasılığı da vardır. İşe yeni başlayan yazılımcıların işe adapte olmasında kolaylık sağlayabilir.
5.2.Scrum: Ken Schwaber ve arkadaşları tarafından ortaya atıldı. Sprint, Türkçe karşılığı kısa mesafeyi hızlı bir şekilde koşmak,  denen parçalardan oluşur. Gereksinimlerin kolayca belirlenemediği ve kaotik durumlar içeren projelerde özellikle büyük fayda sağlar.
    
    1.Product Backlog: Ürünün genel planı çıkartılır. Ekip üyeleri, geliştirme araçları ve maliyet başlıca üzerinde durulan konulardır. 
    2.Sprint Backlog: Her sprint başında yapılarak genel bir değerlendirme yapılarak ürün sahibi bilgilendirilerek gereksinimler sıraya konur. 
    3.Sprint: Üç ile dört hafta arasında sürebilen üretim döngüleridir. Burada diğer döngü modellerinden farklı olarak çalışan bir ürün üretilir.

Not: Her döngü içerisinde her gün başında mutlaka ortalama on dakika süren gün içi değerlendirmeler yapılır.
     4.Sprint döngüleri ürünün gelişimi tamamlanınca biter ve ürün piyasaya sokulur.
Not: Scrum modelinde bir takım roller vardır bunlar:
        Ürün sahibi: Sprint sonu toplantılara katılarak yapılan işi değerlendirir.
        Scrum master: Scrum ekibinin organizatörü, sorun çözücüsü ve lideridir.
        Scrum Team: Takımdan takıma değişmek ile beraber on ile sekiz kişi arasında değişir. 
5.2.1.Scrum kimler tarafından neden kullanılmaktadır?
Scrum piyasadaki değişikliklere adapte olmak, hızlı ürün çıkarabilmek, hızlı sonuç görmek ve bir ön görüye sahip olmak için kullanılır. Verimliliği içinde bulunulan duruma göre yüzde seksen dolaylarında artırabildiği söylenmektedir. Bu neden ile fortune beş yüzün içinde olan bir sürü yazılım şirketi bu yöntemi benimsemiştir.
Not: Agile modeli ile ilgili danışmanlık hizmeti veren Greg Cohen verdiği bir röportajda neredeyse her takımın agile kullandığını iddia ettiğini fakat bir çoğunun uygulamada başarısız olduğunu söylemektedir. Aynı zamanda legacy programlarla uğraşmak zorunda kalan ekiplerde pek fayda sağlamadığını da söylemiştir.

 Kaynakça: 
     http://agilemanifesto.org/
     https://www.linkedin.com/pulse/evolution-system-development-life-cycle-sdlc-shantanu-    choudhary/
    https://www.jamasoftware.com/blog/your-team-says-its-agile-but-is-it-really/
   https://artplusmarketing.com/this-is-why-fortune-500-companies-use-an-agile-approach-to-process-improvement-d4095d410a61
  https://medium.com/@kentbeck_7670/programmer-test-principles-d01c064d7934
  https://medium.com/@kentbeck_7670/software-design-is-human-relationships-part-1-of-3-perspective-1bcd53855557
 https://medium.com/@denizkilinc/yaz%C4%B1l%C4%B1m-ya%C5%9Fam-d%C3%B6ng%C3%BCs%C3%BC-temel-a%C5%9Famalar%C4%B1-software-development-life-cycle-core-processes-197a4b503696






  
  

















    


                                                                                                                                                




