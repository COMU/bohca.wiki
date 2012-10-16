# GİT KURULUMU

Git kurulum paketi depoda mevcut.Oradan paketi kuruyoruz.

bknz.  [indirme](http://git-scm.com/downloads)

***

* `sudo apt-get install git-core`

***
Paketi kurduktan sonra git yapılandırmasına geçiyoruz. 
> 
Bu kısmı isterseniz yapmazsınız.Ama buradaki isim ve mail bilgilerini vermediğiniz zaman proje üzerinde commit yaptığınızda, commit mesajlarınızda github kullanıcı adınız değil de commiti yaptığınız bilgisayarın kullanıcı adı görünüyor.
> 
***
* `git config - -global user.name “isim,soyisim”` 
* `git config - -global user.email “email adresi”`

***

> 
*Bu ayarlar kurulumdan sonra da yapılabiliyor.
> 
 Bilgisayarımız ve Github arasında güvenli bir bağlantı sağlayabilmek için ssh-key kullanmalıyız.
Bunun için bilgisayarımızda ssh-key oluşturmamız gerek.Önce var olan bir key var mı diye bakalım.

***

* `cd ~/.ssh`
* ls
# config  id_rsa  id_rsa.pub  known_hosts

***
>
 Daha önce oluşturulmuş bir key'imiz varsa onu silip yeni oluşturabiliriz.
> 

***

* `mkdir key_backup`

* `cp id_rsa*` 

* `rm id_rsa*`


***


