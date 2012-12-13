Git paketini ubuntu'da konsola şu komutu vererek yapabiliriz.
> sudo apt-get install git-core 


Ancak bu şekilde yaptığımızda Git'in son versiyonu kurulmayacaktır. Amacımız son versiyonu kurmak ise bir takım ayarlamalar yapmamız gerekli.


    1. Git gerçekten çok hızlı
    2.Git kaynak depoları disk üzerinde çok az yer kaplıyor.
    3.Git ile dallanma (branching) ve birleştirme(merging) işlemleri kolay ve hızlı
    4.Git offline olarak kullanılabiliyor.
    5.Git dağıtık (distributed) olduğu için her bir geliştiricinin makinesinde proje bütün geçmişi ile birlikte tutulabiliyor. İlk başta bunun işlemleri yavaşlattığı ve disk israfı olduğu düşünülebilir. Fakat git'in oldukça etkin algoritmalar kullanması sayesinde bu sorunlar hiç yaşanmıyor.

1. İhtiyaç duyulan paketlerin kurulumunu yapmalıyız.
   > $ sudo aptitude build-dep git-core 
