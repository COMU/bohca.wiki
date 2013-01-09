Git paketini ubuntu'da konsola şu komutu vererek kurabiliriz.
 
 `sudo apt-get install git-core`
 
Ancak bu şekilde yaptığımızda Git'in son versiyonu kurulmayacaktır. Amacımız son versiyonu kurmak ise bir takım ayarlamalar yapmamız gerekli.


    1.İhtiyaç duyulan paketlerin kurulumunu yapmalıyız.
             $ sudo aptitude build-dep git-core 
    2.Git'in son versiyonunu *buradan indirmeliyiz.
             $ wget http://git-core.googlecode.com/files/git-1.7.9.2.tar.gz
    3.İndirdiğimiz paketi açıp içerisine geçmeliyiz.
             $ tar zxvf git-1.7.9.2.tar.gz && cd git-1.7.9.2 
    4.Ve daha sonra kaynak kodları make ile derleyip kurulumu gerçekleştirmeliyiz.
             $ ./configure
             $ make
             $ sudo make install
    5.Kurulumu kontrol edelim.
             $ git --version 

 *[İndirmek için Link](http://git-scm.com/)
 
  Paketi kurduktan sonra git yapılandırmasına geçiyoruz.(Bu kısmı isterseniz yapmazsınız.Ama buradaki isim ve mail bilgilerini vermediğiniz zaman proje üzerinde commit yaptığınızda, commit mesajlarınızda github kullanıcı adınız değil de commiti yaptığınız bilgisayarın kullanıcı adı görünür.)

 *  `git config --global user.name "kullanıcı adınız" `
 *  `git config --global user.email "eposta adresiniz"`
  

