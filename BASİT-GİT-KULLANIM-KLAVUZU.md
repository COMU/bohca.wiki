
#İÇİNDEKİLER


* Sürüm Kontrol Sistemleri
* Git Nedir?
* Git Kurulumu
* Git Kullanımı
* Proje Geçmişini Görüntülemek
* Dalları Yönetmek

#SÜRÜM KONTROL SİSTEMLERİ

Proje geliştirirken, proje geliştirim sürecine bağlı olarak kodlarımızı bir klasörde yedekleriz. Ancak yedekler çoğaldıkça hem yedekler karışmaya hem de alandan israf etmeye başlarız. Bu problemleri çözmeye yarayan yardımcı programlar vardır. Bunlar bizim çalışmalarımızın yedeğini bizim yerimize alarak hem yerden, zamandan hem de kargaşadan tasarruf etmemizi sağlar. Görevleri sadece yedek almak değildir. Yaptığı en basit görevi budur. Bu araçlara sürüm kontrol sistemleri ya da versiyon kontrol sistemleri denir. 


Sürüm kontrol sistemleri projeniz ya da herhangi bir klasör üzerinde yapılan değişiklikleri zamanları, kullanıcı bilgisi, versiyon numarası gibi bilgilerle birlikte tutmanıza yardımcı olur.

* Hazırladığınız bir projenin yayına çıkacak kısmının beklemesini istiyorsak ve üzerinde de bir şeyler denemek istiyorsak o zaman çalışan kopyamız belli bir dallanmayla (branching) ayrılarak diğer kopyalar üzerinde rahatça çalışmamızı sağlar.
* Oluşturduğumuz bu deneme kopyasını eğer istersek var olan çalışır durumdaki kopyayla birleştirmemize olanak verir. 
* Gruplar halinde çalışılan projelerde projenin gelişme sürecinde herkesin yaptığı değişikliği asıl kopyaya rahatça uygulayabilmemizi sağlar.
* Diğer çalışanların değişikliklerden haberdar olmasını sağlar.
* Kopyalar arasında rahatça geçiş yapıp farklı denemeler ve testler yapmamıza olanak sağlar.

# GİT NEDİR?
Git de bir sürüm kontrol sistemine bir alternatiftir. En büyük farkı ise dağıtık bir yapı kullanıyor olmasıdır. Diğer sistemler merkezi bir yapı kullanırken ve bu yapıya sürekli bağlı olmak gerekirken git’te her kullanıcıda bütün bir kopya mevcuttur ve internet olmayan ortamlarda dahi proje geliştirilmeye devam edilebiliyor.

* Git gerçekten çok hızlı
* Git kaynak depoları disk üzerinde çok az yer kaplıyor.
* Git ile dallanma (branching) ve birleştirme(merging) işlemleri kolay ve hızlı
* Git offline olarak kullanılabiliyor.
* Git dağıtık (distributed) olduğu için her bir geliştiricinin makinesinde proje bütün geçmişi ile birlikte tutulabiliyor. İlk başta bunun işlemleri yavaşlattığı ve disk israfı olduğu düşünülebilir. Fakat git'in oldukça etkin algoritmalar kullanması sayesinde bu sorunlar hiç yaşanmıyor.

***

**_Git Linux Kernel, android gibi büyük projelerde şu anda kullanılmaktadır._** 


***

# GİT KURULUMU


Git komut satırı aracını yüklemek için konsolda aşağıdaki komutu kullanırız: 

`sudo apt-get install git-core`
         



Git genel ayarlarımızı home dizinindeki .gitconfig dosyasında saklamamızı sağlar.

Git ile çalışmaya başlamadan önce git'e ad ve epostamızı vermemiz gerekir. Bunu en kolay yolu:



`git config  - -global user.name “isim,soyisim”`
`git config  - -global user.email “email adresi”`  


# GİT KULLANIMI
Proje isminde bir dizinde projemizin kodları bulunsun. Projeyi git sürüm kontrolüne vermek için şöyle yapmalıyız:
`cd proje`
 

              
`git init`



Bu adımdan sonra git'ten bir cevap gelir.

`İnitialized empty Git repository in .git/`

Böylece yeni bir çalışma dizini başlatmış olduk. Klasörümüz bir git deposu haline geldi. Yani  `-- .git` adında yeni bir dizin oluşturuldu.



Şimdi git'e geçerli dizindeki tüm dosyaların görüntüsünü almasını söylemeliyiz.
             
`git add . ` 


Bu görüntü git'in `index` denilen geçici bir alanında saklanır. İndexin içeriğini kalıcı olarak saklamak için; 

`git commit `


komutunu kullanırız. Bu komutu girdiğinizde karşınıza yaptığınız versiyonu açıklamak için bir tanım girmeniz istenecek. Böylece projenin ilk versiyonu kaydedilmiş olur.
 
`git commit -m 'mesaj' `


şeklinde komut verirsek commit mesajımızı komut ile birlikte yazmış oluruz.
  

Bundan sonra projenin yeni sürümlerini eklemek veya değişiklikler yapmak için yine değişiklikleri önce index'e ekleriz.



`git add dosya1 dosya2 dosya3`

Nelerin teslim edilmek üzere olduğunu görmek için;
`git diff  -- cached`



komutunu kullanırız.
 
Sadece    `git diff`    komutu ise index'e eklenmemiş değişikliklerimizi görmemizi sağlar.



Durumumuzun kısa özeti için ise;
`git status`
deriz.
Her dosya için `git add` kullanmak yerine 
            
 `git commit -a`


diyerek otomatik olarak içeriği değişen dosyaları fark edip index'e eklemesini sağlayabiliriz.

# PROJE GEÇMİŞİNİ GÖRÜNTÜLEMEK

Herhangi bir noktada, yaptığımız değişikliklerin geçmişini görmek için;
              
` git log`



Her adımda yaptığımız değişikliklerin tamamı için;
`git log -p`



Değişikliklerin özeti için ise;


`git log  - -stat - -summary `

komutları kullanılır.


# DALLARI YÖNETMEK

Bir git deposu geliştirmenin birçok dalını idare edebilir.
          
`git branch deneme`

          
komutu “deneme” adında bir dal oluşturmamızı sağlar.

` git branch` 


ile var olan tüm dalların listesini görürüz.

***

        ** Deneme** 
        ** *master **

***

şeklinde gördüğümüz dalların listesinde “ * ” işareti çalışmakta olduğumuz dalı gösterir. Master varsayılan daldır. Deneme ise bizim oluşturduğumuz daldır.

git checkout deneme 

komutu ile deneme dalına geçebiliriz.


Bir daldayken değişiklik yapar ve master dalına geçersek o değişiklik o dalda kalır. Oluşturduğumuz tüm dallar birbirinden ayrılır. Masterda tüm değişiklikleri birleştirmek için; 



           `git merge deneme`           
Eğer değişiklikler çakışırsa şüpheli dosyalar solunda bir işaret ile gösterilir. “git diff” komutu ile bu yapılır. Sorun çözülünce 
 
`git commit -a `


komutu birleştirmenin sonucunu teslim eder.
 Ve “ gitk ” komutu geçmişteki değişikliklerin görsel halini verir.
Bir dalı silmek için;


               `git branch -D dal_adı` 

`git clone  /home/kullanici_adi/klasor_adi   dizin_adı`


komutu belirtilen yoldaki projeyi tüm geçmişi ile birlikte tamamen bu yeni dizine kopyalar.



`git pull  /home/kullanici_adi/klasor_adi  master`


komutu ise master dalındaki değişiklikleri geçerli dal ile birleştirir.

Eğer yapılan değişikliklerde çakışmalar olursa bunlar elle düzeltilmek zorundadır.
`git fecth  /home/kullanci_adi/klasor_adi master`



Komutu bir önceki komuttan farklı olarak dalları birleştirmeden değişiklikleri gösteriyor.
`'gitk'` dahili git GUI(Grafiksel Kullanıcı Arayüzü) için kullanılır. Bir kullanıcı için geçmişten bu yana yapılan değişiklikleri görselleştirmek istersek o zaman ise şu komutu kullanmalıyız:
`
gitk HEAD..FETCH_HEAD`


Bu komut git log ile gördüğümüz iki noktalı aralık gösterimini kullanıyor.
Ancak biz dersek ki her iki kullanıcı tarafında olan değişiklikleri gösterme, taraflardan herhangi birinde olmayan değişikleri göster dersek o zaman komutta ufak bir değişiklik yapmalıyız.




`gitk HEAD…FETCH_HEAD`
Bir önceki komuttan tek farkı sadece üç noktalı olmasıdır. 
	Bir proje üzerinde grup halinde çalışırken genellikle bir depo ile tekrar tekrar çalışırız. İşimizi daha da kolaylaştırmak için uzak bir depo tanımlayabiliriz. Bunu da şu komutla gerçekleştiriyoruz:

`git remote add  depo_adi  uzak_sunucu_yolu`


	Bu komut ile çekilen ne varsa bir uzak takip dalında tutulur. Bu durumdaysa dalın adı …/master olur.
 `git log  –p master..octo/master `


	Eğer bir kullanıcı diğer kullanıcının “master” dalından ayrıldığı andan itibaren yaptığı değişikleri listelemek istersek:

`git pull  .remotes/…/master`

**#(kullanıcının ismi burada ‘octo’)**
	Daha sonra yapılan değişiklikleri kendi master dalımızda birleştirmek istersek daha önce bahsettiğimiz ‘merge’ komutunu kullanmalıyız. Ancak birleştirme daha farklı bir yolla da yapılabilir. Aşağıdaki komut bunu sağlar.


 ‘pull’ komut satırında ne verilirse verilsin her zaman geçerli dal ile birleştirir. Dolayısıyla ‘merge’ ile yaptığımız birleştirme işlemi ‘pull’ ile de yapabiliyoruz.


`git grep “merhaba” v2.5`

komutu herhangi bir metni, herhangi bir sürüm içinde aramak için kullanabiliriz.
Bu komut v2.5 içinde “merhaba” geçen tüm dosyaları arayacaktır. Eğer teslim adını vermezsek git-grep dizindeki bütün dosyalarda arama yapacaktır.
	

`git show v2.5:Makefile`

Komutu dosyaları görüntülemek için kullanılıyor.








