Bu kısımda Orange Pi PC+ için yazdığımız kodları açıklayacağım. Kodları indirmek isterseniz CODE bölümünden indirebiirsiniz. 

Bu projede kodlar PYTHON diliyle yazılmış ve python 3 versiyonu kullanılmıştır. Öncelikle kod yazma kısmında iyi olmayanlar için kullanabileceğiniz bir siteden söz etmek istiyorum.

http://easycoding.tn/ep/demos/code/ bu sitede Rasperry Pi entegrasyonlu Python kodlarını bloklar yardımıyla çok daha rahat bir şekilde oluşturabilirsiniz. 

Tabiki burada unutmamamız gereken bizim gömülü sistemimiz ORANGE Pİ olduğu için oluşturduğumuz kodlar üzerinde kendi Orange pi modelimize uygun değişiklikler yapmamız gerekiyor. Bu Kodları orange pi de Kaydedebilmek için Orangepi ye IDLE arayüzünü yüklemeyi unutmayınız. Bunun için gerekli kodlar aşağıdadır. 

FOTO KOY

![](https://pbs.twimg.com/media/E5CwJWMXwAEp3IX?format=jpg&name=large)

Uygulamayı HTTP Server üzerinden kontrol edeceğimiz için bir HTTP server arayüzü oluşturmamız gerekiyor. 

Öncelikle Orange pi üzerinden Pinleri kullanabilmemiz için Kütüphaneye ihtiyacımız var.
Pinleri kontrol etmek için Orange pi modelinize uygun olan kütüphaneleri ekliyoruz. 
Son satırda http server kodlarını tanıyabilmemiz için http Server kütüphanesini ekliyoruz. 

![](https://pbs.twimg.com/media/E5CwzMRWQBAeR22?format=jpg&name=small)

3. satırda bulunan kodda pinlerimizi port üzerinden okuyacağımızı bildiriyoruz. 

![](https://pbs.twimg.com/media/E5Cxu6LWUAAyQWT?format=jpg&name=small)

Kodumuzun bu bölümünde seçtiğimiz pini bir değişgene atıyoruz ve bu değişkeni çıkış olarak ayarlıyoruz. 

Ben pin olarak 37 numaralı pini yani PA20 yi kullandım siz istediğiniz pini seçebilirsiniz. Aşağıdaki görselde Oarnge Pi PC+ ın pin tanımlamaları yapılmıştır. 

![](https://pbs.twimg.com/media/E5CyBB2XMAA_Ic6?format=png&name=900x900)

Kodun Bölümünde açılacak olan sayfanın tasarımını ve cevap olarak belirlemiş olduğumuz Request değişkenini tanımlıyoruz.
Oluşturduğumuz Requestten geri alacağımız bildirime göre gpio pinimizin açık veya kapalı olacağının kodunu yazıyoruz.  

![](https://pbs.twimg.com/media/E5CzkuqWYAEZcwJ?format=jpg&name=small)

Kodumuzun bu bölümünde Orange Pi nin bağlı olduğu internetteki IP adresini ve portunu yazıyoruz.

![](https://pbs.twimg.com/media/E5C0K_uWYAoYRab?format=jpg&name=small)

Try: except kalıbı kodumuzda herhangi bir sıkıntı olduğunda ve ya kodu kapatmak istediğimizde kesme yapabilmek için kullandığımız yapıdır. 

CTRL+C tuşuyla koddan çıkabiliriz. 

Kodumuzu terminalde Yönetici olarak başlatıp uygulamamıza giriş yapıyoruz.

![](https://pbs.twimg.com/media/E5C01KpWEAYRCSC?format=jpg&name=small)

Kodumuz hazır artık uygulamadan kontrol edilebilir durumda ampülülün bağlantısını yaptıktan sonra çalıştırmaya başlayabiliriz. 










