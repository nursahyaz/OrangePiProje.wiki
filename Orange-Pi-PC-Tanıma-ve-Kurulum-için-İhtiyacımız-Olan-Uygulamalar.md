Öncelikle Herkese Merhabalar,

Projemizde MIT App İnvertor üzerinden bir mobil uygulama oluşturup 220 V ile çalışan bir ampülü telefondan açıp kapatmayı yapacağız.

Bu kısımda OrangePi PC+ 'ı aldığınız andan itibaren neler yapmanız gerektiğini bulabileceksiniz.

 **1.  ORANGE Pİ PC+ TANIMA**

![](http://www.orangepi.org/orangepipcplus/orangepipcplus.jpg)

İşletim sistemini kurabilmek için öncelikle bir monitöre ve klavyeye ihtiyacımız olacak. Gerekli olan donanımı elde ettikten sonra yukarıdaki görselden görüntü girişini ve usb bağlantılarını donanımlarınızın ihtiyacına göre kablolarla bağlantısını yapabilirisiniz. Bağlantıyı yapmadan önce işletim sistemini yükleme işlemi yapmalıyız. 

Orangepi PC+ Kendi gömülü SD cardı (Embedded Multimedia Card) mevcut ve içerisinde Android işletim sistemiyle geliyor. Fakat ben kendi projemde işletim sistemi olarak ARMBİAN Buster kullandım. 

 **2.  İşletim sisteminin Yüklenmesi**

İşletim sisteminde değişiklik yapacağımız için SD carda ihtiyacımız olacak.

İhtiyacımız olan Programlar 
* **SDFormatter:** Sd kartımızın içeriğini silmek için kullandığımız program.
 ![](http://orangepi.com.tr/doc/doc-img-box/orangepi_baslagic/sdformatter.PNG)
*  **Win32DiskImager:** Sd kartımıza imaj dosyasını atmak için kullandığımız program.
![](http://orangepi.com.tr/doc/doc-img-box/orangepi_baslagic/win32diskImager.PNG)
* **Advanced Port Scanner:** Eğer Orange pi ethernet veya wifi bağlantısı kullanıyorsa Orange pi’ nin hangi IP aldığını öğrenmek için kullanırız. Port olarak 22 nolu port karşısında Orange pi’ nin aldığı IP vardır.
![](http://orangepi.com.tr/doc/doc-img-box/orangepi_baslagic/PortScanner.jpg)
*  **PuTTY ve ya KiTTY :** SSH bağlantısı kurmak için kullanacağımız program. Bu programla Orangepi'nin Terminal kısmına ulaşabilirsiniz.
![](http://orangepi.com.tr/doc/doc-img-box/orangepi_baslagic/putty.PNG)
* **VNC Viewer:** Uzaktan masaüstü bağlantısı için kullandığımız program.
![](http://orangepi.com.tr/doc/doc-img-box/orangepi_baslagic/vnc.PNG)

  Bu programları edindikten sonra işletim sistemini indirmeliyiz bunun için http://orangepi.com.tr/doc/orange_pi_armbian_server_kurulum.html internet sitesinden yardım alabilir ve imaj dosyasını indirebilirsiniz.Ayrıca seçeceğiniz farklı işletim sistemlerininde kurulum ve açılış aşamaları ayrıntılı şekilde anlatılmıştır.  

**3.Armbian işletim sisteminde Masaüstü ekleme**

Eğer ilk defa gömülü sistemle ilgileniyorsanız masaüstü uygulamasını kullanmanız size çok kolaylık sağlayacaktır. Performans açısından terminal üzerinden işlemlerinizi tamamlamanızı tavsiye ederim.

İndirmiş ve kurmuş olduğumuz imaj dosyasın masaüstü kurulu olarak gelmiyor. Kurulum yapmak için ;

Terminal ekranında « sudo armbian-config » komutunu kullanarak >System>Desktop yolunu izleyerek kolaylıkla kurulum yapabiliriz.

![](https://pbs.twimg.com/media/E498agLWEAMZVoH?format=png&name=small)


Aynı zamanda masaüstüne erişim sağlamak için yukarıdaki programlardan farklı olarak AnyDesk veya Uzaktan Masaüstü Bağlantı uygulamalarıda kullanılabilir.




