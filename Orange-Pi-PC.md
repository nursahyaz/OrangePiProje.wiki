Öncelikle Herkese Merhabalar,

Projemizde MIT App İnvertor üzerinden bir mobil uygulama oluşturup 220 V ile çalışan bir ampülü telefondan açıp kapatmayı yapacağız.

Bu kısımda OrangePi PC+ 'ı aldığınız andan itibaren neler yapmanız gerektiğini bulabileceksiniz.

 ** 1.  ORANGE Pİ PC+ TANIMA**

![](http://www.orangepi.org/orangepipcplus/orangepipcplus.jpg)

İşletim sistemini kurabilmek için öncelikle bir monitöre ve klavyeye ihtiyacımız olacak. Gerekli olan donanımı elde ettikten sonra yukarıdaki görselden görüntü girişini ve usb bağlantılarını donanımlarınızın ihtiyacına göre kablolarla bağlantısını yapabilirisiniz. Bağlantıyı yapmadan önce işletim sistemini yükleme işlemi yapmalıyız. 

Orangepi PC+ Kendi gömülü SD cardı (Embedded Multimedia Card) mevcut ve içerisinde Android işletim sistemiyle geliyor. Fakat ben kendi projemde işletim sistemi olarak ARMBİAN Buster kullandım. 

 **2.  İşletim siteminin Yüklenmesi **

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





