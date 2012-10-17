![resim](http://imageshack.us/scaled/landing/13/stagea001j.jpg)## GİT NEDİR?

* Proje geliştirirken, kodlarımızı bir klasörde yedekliyoruz. Ancak yedekler çoğaldıkça hem yedekler karışmaya başlıyor hem de alanımız azalıyor. Bu problemleri çözmeye yarayan yardımcı programlar var. Bunlar bizim çalışmalarımızın yedeğini bizim yerimize alarak hem yerden, zamandan hem de kargaşadan tasarruf etmemizi sağlıyor. Bu araçlara sürüm kontrol sistemleri ya da versiyon kontrol sistemleri deniyor.

* Projemiz ya da herhangi bir klasör üzerinde yapılan değişiklikleri zamanları, kullanıcı bilgisi, versiyon numarası gibi bilgilerle birlikte tutuyorlar.

* Projenin yayına çıkacak kısmının beklemesini istiyorsak ve üzerinde de bir şeyler denemek istiyorsak o zaman çalışan kopyamız belli bir dallanmayla (branching) ayrılarak diğer kopyalar üzerinde rahatça çalışmamız sağlanıyor.İstersek bu kopyayı çalışabilir durumdaki kopya ile birleştirebiliyoruz.
* Grup halinde çalışmalarda herkesin yaptığı değişiklikleri görebiliyoruz.
   

* Git dağıtık bir yapı kullanıyor.Diğer versiyon kontrol sistemleri merkezi bir yapı kullanırken ve bu yapıya sürekli bağlı olmak gerekirken git’te her kullanıcıda bütün bir kopya mevcuttur ve internet olmayan ortamlarda dahi proje geliştirilmeye devam edilebiliyor.

    1. Git gerçekten çok hızlı
    2.Git kaynak depoları disk üzerinde çok az yer kaplıyor.
    3.Git ile dallanma (branching) ve birleştirme(merging) işlemleri kolay ve hızlı
    4.Git offline olarak kullanılabiliyor.
    5.Git dağıtık (distributed) olduğu için her bir geliştiricinin makinesinde proje bütün geçmişi ile birlikte tutulabiliyor. İlk başta bunun işlemleri yavaşlattığı ve disk israfı olduğu düşünülebilir. Fakat git'in oldukça etkin algoritmalar kullanması sayesinde bu sorunlar hiç yaşanmıyor.

## GİT KURULUMU

Git kurulum paketi depoda mevcut.Oradan paketi kuruyoruz.

bknz.  [indirme](http://git-scm.com/downloads)
***

* `sudo apt-get install git-core`

***
Paketi kurduktan sonra git yapılandırmasına geçiyoruz. 
> 
Bu kısmı isterseniz yapmazsınız.Ama buradaki isim ve mail bilgilerini vermediğiniz zaman proje üzerinde commit yaptığınızda, commit mesajlarınızda github kullanıcı adınız değil de commiti yaptığınız bilgisayarın kullanıcı adı görünüyor.

***
* `git config - -global user.name “isim,soyisim”` 
* `git config - -global user.email “email adresi”`

***

> 
*Bu ayarlar kurulumdan sonra da yapılabiliyor.
 
 Bilgisayarımız ve Github arasında güvenli bir bağlantı sağlayabilmek için ssh-key kullanmalıyız.
Bunun için bilgisayarımızda ssh-key oluşturmamız gerek.Önce var olan bir key var mı diye bakalım.

***

* `cd ~/.ssh`
* ls
# config  id_rsa  id_rsa.pub  known_hosts

***
>
 Daha önce oluşturulmuş bir key'imiz varsa onu silip yeni oluşturabiliriz.
 

***

* `mkdir key_backup`

* `cp id_rsa*` 

* `rm id_rsa*`


***

Yeni bir ssh key oluşturmak için :


***

* `ssh-keygen`

***
>
* Creates a new ssh key using the provided email
* Generating public/private rsa key pair.
* Enter file in which to save the key (/home/you/.ssh/id_rsa):
 
 

***

Karşımıza yukarıdaki kısım geliyor ve onu enter ile geçiyoruz...

***

> 
* Enter passphrase (empty for no passphrase): [Type a passphrase]
* Enter same passphrase again: [Type passphrase again]

 

***

Burada ise bizden, ssh-key oluşturmak için(belli bir algoritma ile oluşturulur) anahtar bir kelime yazmamız isteniyor.

***
`
* Your identification has been saved in /home/you/.ssh/id_rsa.
* Your public key has been saved in /home/you/.ssh/id_rsa.pub.
* The key fingerprint is:
* 01:0f:f4:3b:ca:85:d6:17:a1:7d:f0:68:9d:f0:a2:db your_email@youremail.com
`
***
> 
Buna benzer bir ekran çıktısı aldıysak işlemi doğru tamamlamışız demektir.
 

* Şimdi ~/.ssh/id_rsa.pub ' da oluşmuş olan ssh-key 'imizi github'a eklememiz gerekli.
* Github'ta Account settings'te sol taraftaki add ssh key bölümüne girip oraya ssh keyimizi ekliyoruz.

Sıra geldi github'taki projemizi bilgisayarımıza çekmeye.
Git üç ağaç kolu şeklinde çalışıyor diyebiliriz.İlk kısım çalıştığımız dizin,ikinci kısım yereldeki depomuz,diğer kısım ise uzak depodur.Şimdi **clone** komutu ile uzaktaki projeyi çekeceğiz.


***

`git clone uzak_sunucu_adresi`

***
> 
Bu adres github'ta proje sayfamızda bulunmakta.
bknz.[https://github.com/COMU/bohca](https://github.com/COMU/bohca)

Proje tüm değişiklikleri ile artık bilgisayarımızda.

## GİT KULLANIMI

### DEPOYA DOSYA EKLEME 
Projemize ilk commit'i yapalım:
> Öncelikle depoya eklemek istediğimiz veya daha önce eklenmiş,değişiklik yapılmış dosyayı index denilen git geçici alanına eklemeliyiz.

***
`git add dosya_ismi`

***
> Şimdi bu dosyanın geçici alandan alınıp yerel depoya gönderilebilmesi için commit edilmesi gerekli.

***
`git commit -m"commitin içeriğini anlatan mesajımız"`

***
> Böylece dosyamız yerel depoya atıldı.Ancak henüz uzak depoya ulaşmadı.Uzak depoya atabilmemiz için ise:

***
`git push origin bulunduğumuz_branch_dalı`

***
> * Bu komut ile beraber yaptığımız değişiklikler uzak depoya gönderilmiş oldu.
  * Bu şekilde proje arkadaşlarımızın yaptığı değişiklikleri kendi yerl depomuza çekmek için ise:

***
`git pull`

***
### DALLAR (BRANCHES)
Git'te default olarak master dalı gelir.İstersek başka dallar oluşturabiliriz ve silebiliriz.

> * git branch yeni_dal_ismi (yeni dal oluşturmamızı sağlar.)
* git checkout yeni_dal_ismi (o dala geçmemizi sağlar.)
* git branch -D branch_adı     (dalı siler.)

Birden fazla dalımız varken iki daldaki değişiklikleri birleştirmek için merge komutunu kullanıyoruz.
> * git merge dal_adı

Bu komut ile bulunduğumuz branch, burada ismini verdiğimiz branch ile birleşmiş oluyor.
Merge işlemi iki farklı geliştirici ortak değşiklikleri commitlemiş ise çakışmalara yol açabilir.Buna dikkat etmek gerekir.

### DOSYA SİLME
Commitlediğimiz bir dosyayı silmek için :

***
`git rm dosya_adı`
`git push origin bulunduğumuz_dal_ismi` (bu adım yapılan her değişikliğin uzak depoya gönderilebilmesi için yapılmalıdır.)
***


Ancak bu komut ile dosya silinir.Dosyayı geri döndürmek mümkündür.Ve dosya silindikten sonra commit mesajları tutulmaya devam eder.Dosyayı geri döndürme ise dosyanın loglarının tutuluyor olması ile mümkündür.

***
`git revert silinen_dosya_log_id`

***
