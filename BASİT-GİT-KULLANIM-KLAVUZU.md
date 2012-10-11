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

`**_sudo apt-get install git-core_**`
         



Git genel ayarlarımızı home dizinindeki .gitconfig dosyasında saklamamızı sağlar.

Git ile çalışmaya başlamadan önce git'e ad ve epostamızı vermemiz gerekir. Bunu en kolay yolu:



`**_git config  - -global user.name “isim,soyisim”_**`
`**_git config  - -global user.email “email adresi”_**`  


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



