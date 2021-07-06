Öncelikle projede DHT11 ve Thingspeak için kullanılacak kütüphaneler indirilmiştir.
konsola girilen aşağıdaki kodlar vasıtasıyla;
sudo pip install thingspeak //thingspeak kütüphanesi indirilmiştir.
sudo pip install Adafruit_DHT //DHT11 'i kullanabilmemiz için gerekli olan Adafruit kütüphanesi indirilmiştir.

![](https://github.com/muhammedaozcan/SicakliknemsensoruRaspberryPi3/blob/main/kodgorselleri/1Kutuphaneler.PNG?raw=true)

Thingspeak'e bağlantı için kullanacağımız Thingspeak, DHT11'i kullanmak için gerekli Adafruit_DHT ve projede süre için kullanılacak time kütüphaneleri import edilmiştir.

![](https://github.com/muhammedaozcan/SicakliknemsensoruRaspberryPi3/blob/main/kodgorselleri/2DegiskenlerPin.PNG?raw=true)

kanal_id değişkenine kullanılan Thingspeak Kanal idsi yazılmıştır. write_key değişkenine Thingspeak kanalının API keyi yazılmıştır. Ardından DHT11'den veri akışının sağlandığı 16. pin tanımlanmış ve Adafruit kütüphanesinden DHT11 sensörü için gerekli modül çağırılmıştır.

![](https://github.com/muhammedaozcan/SicakliknemsensoruRaspberryPi3/blob/main/kodgorselleri/3modul.PNG?raw=true)

olcum adında bir fonksiyon tanımlanmıştır. Bu fonksiyon dahilinde DHT11 'den herhangi bir veri akışı varsa bu veriler sicaklik ve nem değişkenine atanacak herhangi bir veri akışı yoksa hata verecek. Ayrıca oluşacak farklı hatalar sonucu programın hata vermemesi ve yanıt vermeme durumu için try-except kullanılmıştır.

![](https://github.com/muhammedaozcan/SicakliknemsensoruRaspberryPi3/blob/main/kodgorselleri/4son.PNG?raw=true)

olcum fonksiyonunun yerel değişkeni channel'a thingpseak id ve API key atanmıştır. Herhangi bir hata olmaması durumunda veri 15 saniyede 1 Thingspeak cloud'una gönderilecektir.

NOT: 15 saniyede 1 gönderilmesinin sebebi; Thingspeak'in Free account kullanan kullanıcılara 15snde bir veri gönderimine izin vermesinden dolayıdır.
konsola yazılan kodlar;
python dht11_projem.py //komutuyla çalıştırılmıştır