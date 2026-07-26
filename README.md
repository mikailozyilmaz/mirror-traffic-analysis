# Network Traffic Mirroring & Analysis (GRE / tc / tshark)

**Stack:** Linux `tc` (traffic control) · GRE tunneling · tshark · Nmap · vsftpd · VMware Fusion

**Özet:** Fiziksel bir switch olmadan, 3 VM'lik bir lab ortamında GRE tüneli ve Linux `tc`/mirred ile SPAN/RSPAN benzeri yazılımsal trafik yansıtma kuruldu. tshark ile yakalanan trafik analiz edilerek Nmap taraması + FTP oturumundan oluşan bir saldırı zinciri tespit edildi ve FTP'nin kimlik bilgilerini düz metin (cleartext) ilettiği doğrulandı.

📄 [Tam raporu PDF olarak indir](./report.pdf)

---

**Mirror Trafik Analizi**

***GRE Tüneli, tc ve tshark ile Sanal Ortamda Trafik yakalama***

1.  **Mirror Trafik Analizi Nedir?**

> Normal bir ağda switch, gelen paketi direkt olarak hedef cihaza
> iletir. Bu tasarım gereği diğer cihazlar arası iletişimi dinlemek
> mümkün değildir. Ancak ağ güvenliği, izleme ve sorun giderme
> ihtiyaçları için trafiğin kopyalanarak üçüncü bir noktaya
> yönlendirilmesi gerekebilir. Bu işleme trafik yansıtma (traffic
> mirroring) veya port yansıtma (port mirroring) denir.
>
> Kurumsal ağlarda bu işlem yönetilen switch'lerin SPAN (Switched Port
> Analyzer) özelliği ile yapılır. SPAN belirli bir porttan geçen tüm
> trafiğin kopyasını başka bir porta iletir; orijinal trafiğe etki
> etmez. Yani kısacası SPAN switch'e şunu söyler: "X portundan geçen her
> paketi Y portuna kopyala".

1.  **SPAN ve RSPAN**

> SPAN: Aynı switch üzerindeki bir portun trafiğini başka bir porta
> kopyalar.
>
> RSPAN (Remote SPAN): Trafik kopyası, VLAN üzerinden farklı bir
> switch'teki monitör portuna iletilir. Büyük ağ altyapılarında
> kullanılır.

2.  **Yazılımsal Taraf**

> Fiziksel switch bulunmayan sanal ortamlarda trafik yansıtma, yazılım
> araçlarıyla gerçekleştirilebilir. Bu çalışmada elimizde fiziksel bir
> switch olmadığı için Open vSwitch (OVS) yani bir sanal switch ve
> Linux'un yerleşik trafik kontrol aracı olan tc (traffic control) ve
> GRE (Generic Routing Encapsulation) tünelleme protokolü
> kullanılmıştır. Normalde fiziksel switch'lerde bu ayar CLI (Command
> Line Interface)'dan yapılır.

2.  **Lab Ortamı**

> **2.1 Topoloji**
>
> Aşağıdaki üç sanal makine VMware Fusion üzerinde, aynı izole ağda
> (172.16.184.0/24) çalışmaktadır.

+----------------------+-----------------------+-----------------------+
| Makine               | IP Adresi             | Rol                   |
+======================+=======================+=======================+
| Kali Linux           | 172.16.184.100        | Saldırgan -- Nmap     |
|                      |                       | taraması ve FTP       |
| (Saldırgan)          |                       | bağlantısı            |
+----------------------+-----------------------+-----------------------+
| Ubuntu Server        | 172.16.184.129        | Hedef -- vsftpd FTP   |
|                      |                       | servisi aktif         |
| (Kurban)             |                       |                       |
+----------------------+-----------------------+-----------------------+
| Ubuntu Server        | 172.16.184.131        | Dinleyici -- tshark   |
|                      |                       | ile trafik yakalama   |
| (Monitor)            |                       |                       |
+----------------------+-----------------------+-----------------------+

**2.2 Trafik Akış Diyagramı**

![](images/image1.png){width="6.5in" height="2.4784722222222224in"}

3.  **Trafik Yansıtma Kurulumu**

    1.  **GRE Tüneli Nedir?**

> GRE (Generic Routing Encapsulation), bir ağ paketini başka bir paketin
> yüküne sararak taşıyan kapsülleme protokolüdür. Bu çalışmada GRE
> tüneli, kurban makinesindeki trafiğin kopyasını monitör makinesine
> iletmek için kullanılmıştır.
>
> tc aracının mirror aksiyonu kopyalanacak trafiği bir ağ arayüzüne
> yönlendirir. GRE tüneli bu iletimi ağ katmanında sağlar.

2.  **tc (Traffic Control) Nedir?**

> tc, Linux çekirdeğinin ağ trafiğini şekillendirme, sıralama ve
> yönlendirme aracıdır. Üç temel bileşeni vardır:

-   qdisc ( queueing discipline): Paketlerin nasıl sıraya alınacağını
    belirler. Bu çalışmada ingress qdisc, gelen trafiği yakalamak için
    kullanılmıştır.

-   Filter: hangi paketlerin kural kapsamına gireceğini belirler[.
    protocol all]{.underline} ile tüm protokoller hedeflenmiştir.

-   Action: Filtreye uyan pakete uygulanacak işlem. Mirred egress mirror
    komutu paketi kopyalayarak GRE tüneline yönlendirir.

    1.  **Kurban Makinesinde Uygulama**

> GRE çekirdek modülünün yüklenmesi:

sudo modprobe ip_gre

> Kurban ile monitör arasında GRE tüneli oluşturulması:

sudo ip tunnel add mirror1 mode gre \\

> remote 172.16.184.131 local 172.16.184.129 ttl 255
>
> sudo ip link set mirror1 up

tc ile ens160 arayüzüne gelen tüm trafiğin mirror1 tüneline
kopyalanması:

sudo tc qdisc add dev ens160 ingress

> sudo tc filter add dev ens160 parent ffff: protocol all \\

u32 match u32 0 0 action mirred egress mirror dev mirror1

2.  **Monitor Makinesinde Uygulama**

> Monitor makinesinin GRE tünel paketlerini karşılayacak şekilde
> yapılandırılması:

sudo modprobe ip_gre

sudo ip tunnel add monitor1 mode gre \\

remote 172.16.184.129 local 172.16.184.131 ttl 255

> sudo ip link set monitor1 up
>
> Her VM yeniden başlatıldığında ayarların kalıcı olması ve her
> seferinde uğraşmamak için komutlar
> **/etc/networkd-dispatcher/routable.d/** dizininde script olarak
> tanımlanır (zorunlu değil isteğe bağlı).

4.  **Saldırı Senaryosu**

    1.  **Nmap Port Taraması**

> Kali makinesinden kurban makinesine yönelik servis keşif taraması
> gerçekleştirilmesi:
>
> ![](images/image2.png){width="5.8661340769903765in"
> height="1.5684208223972003in"}
>
> Tarama sonucunda kurban makinesinde iki açık port tespit ettik.
>
> Ftp servisinin açık olması, şifrelenmemiş veri iletimi ihtimali
> demektir. Bu durum, trafik yansıtma saldırısı için hedef oluşturur.

2.  **FTP Bağlantısı**

> Kali makinesinden kurban makinesine FTP bağlantı kurup, kullanıcı adı
> ve şifre gönderdik:
>
> ![](images/image3.png){width="3.8870614610673666in"
> height="2.345793963254593in"}
>
> FTP protokolü, kimlik bilgilerini düz metin (cleartext) olarak iletir.
> Bu nedenle ağ üzerinde konumlanmış bir dinleyici bu bilgileri
> kolaylıkla yabilir.

5.  **PCAP Analizi**

    1.  **Trafik Yakalama**

> Monitor makinesinde tshark kullanarak, monitor1 arayüzünü dinleyerek
> tüm gelen paketi /tmp/capture.pcap dosyasına kaydettik:

sudo tshark -i monitor1 -w /tmp/capture.pcap

> **NOT**: tshark, Wireshark ike aynı paket yakalama motorunu (libpcap)
> kullanan komut satırı aracıdır. Grafik arayüzü gerektirmez.

2.  **Analiz Bulguları**

> Öncelikle yakaladığımız PCAP dosyasını okuyalım:

sudo tshark -r /tmp/capture.pcap

> Aşağıdaki kritik FTP paketleri tespit edilmiştir.
>
> ![](images/image4.png){width="6.554329615048119in"
> height="1.4435454943132109in"}

3.  **Zararlı Aktivite Tespiti**

> PCAP analizi, iki farklı zararlı aktivite zincirini ortaya
> koymaktadır:
>
> **1.Keşif aşaması:**Kali makinesinden gerçekleştirdiğimiz Nmap
> taraması, kurban makinenin port yapısını ve servis sürümlerini tespit
> etti. Port 21 üzerinde vsftpd servisi açık olarak görünmektedir. Bu
> bilgi ile, saldırganın hedef sistemin zayıf noktasını belirledik.
>
> **2.Kimlik bilgisi ele geçirme:** FTP protokolü, RFC 959 standardı
> gereği kimlik doğrulama bilgilerine şifreleme uygulamaz. Bu nedenle
> trafik yansıtma aracılığı ile elde edilen PCAP dosyasında kullanıcı
> adı ve şifre komutlarını düz metin olarak görüyoruz. Aynı ağ
> segmentindeki herhangi bir dinleyici bu bilgilere erişebilir.
>
> **6.Sonuç ve Öneriler**
>
> Bu çalışma, trafik yansıtma yönteminin sanal bir ortamda yazılımsal
> olarak uygulanabildiğini ve FTP protokolünün kimlik bilgilerini
> şifresiz iletilmesi nedeniyle ciddi bir güvenlik açığı oluşturduğunu
> göstermektedir.
>
> **6.1 FTP Yerine Güvenli Alternatifler**

-   SFTP ( SSH File Transfer Protocol): Dosya transferini SSH şifreleme
    katmanı üzerinden gerçekleştirir.

-   FTPS (FTP over TLS): FTP protokolüne TLS şifreleme ekler.

-   SCP (Secure Copy Protocol): SSH üzerinden dosya kopyalama sağlayan
    protokol.

> **6.2 Ağ İzleme Perspektifinden**
>
> Trafik yansıtma; IDS/IPS sistemleri, ağ trafiği analiz araçları ve
> adli bilişim çalışmalarında meşru bir kullanım alanına sahiptir. Aynı
> zamanda, ağda yetkisiz bir dinleyicinin konumlanması durumunda
> şifresiz protokollerin ne kadar büyük bir risk oluşturduğunu açıkça
> ortaya koymaktadır.
