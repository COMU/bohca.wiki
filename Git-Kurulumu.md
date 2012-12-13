Git paketini ubuntu'da konsola şu komutu vererek yapabiliriz.
> sudo apt-get install git-core 


Ancak bu şekilde yaptığımızda Git'in son versiyonu kurulmayacaktır. Amacımız son versiyonu kurmak ise bir takım ayarlamalar yapmamız gerekli.


***
1. İhtiyaç duyulan paketlerin kurulumunu yapmalıyız.
   > $ sudo aptitude build-dep git-core 
