# Network Traffic Mirroring & Analysis (GRE / tc / tshark)

**Stack:** Linux `tc` (traffic control) · GRE tunneling · tshark · Nmap · vsftpd · VMware Fusion

> **Summary (EN):** Without a physical switch, I built a SPAN/RSPAN-style software traffic mirror in a 3-VM lab using a GRE tunnel and Linux `tc`/mirred. Traffic captured with tshark was analyzed to reconstruct an attack chain (Nmap scan + FTP session), demonstrating that FTP transmits credentials in cleartext. The write-up closes with secure alternatives (SFTP/FTPS/SCP) and the network-monitoring perspective. A defensive, lab-only exercise in an isolated network.

**Özet (TR):** Fiziksel bir switch olmadan, 3 VM'lik bir lab ortamında GRE tüneli ve Linux `tc`/mirred ile SPAN/RSPAN benzeri yazılımsal trafik yansıtma kuruldu. tshark ile yakalanan trafik analiz edilerek Nmap taraması + FTP oturumundan oluşan bir saldırı zinciri tespit edildi ve FTP'nin kimlik bilgilerini düz metin (cleartext) ilettiği doğrulandı.

📄 [Tam raporu PDF olarak indir](./report.pdf)

Hazırlayan: Mikail Özyılmaz

---

## 1. Mirror Trafik Analizi Nedir?

Normal bir ağda switch, gelen paketi doğrudan hedef cihaza iletir. Bu tasarım gereği diğer cihazlar arası iletişimi dinlemek mümkün değildir. Ancak ağ güvenliği, izleme ve sorun giderme ihtiyaçları için trafiğin kopyalanarak üçüncü bir noktaya yönlendirilmesi gerekebilir. Bu işleme **trafik yansıtma** (traffic mirroring) veya **port yansıtma** (port mirroring) denir.

Kurumsal ağlarda bu işlem yönetilen switch'lerin SPAN (Switched Port Analyzer) özelliği ile yapılır. SPAN belirli bir porttan geçen tüm trafiğin kopyasını başka bir porta iletir; orijinal trafiğe etki etmez. Kısacası SPAN switch'e şunu söyler: "X portundan geçen her paketi Y portuna kopyala".

### 1.1 SPAN ve RSPAN

- **SPAN:** Aynı switch üzerindeki bir portun trafiğini başka bir porta kopyalar.
- **RSPAN (Remote SPAN):** Trafik kopyası, VLAN üzerinden farklı bir switch'teki monitör portuna iletilir. Büyük ağ altyapılarında kullanılır.

### 1.2 Yazılımsal Taraf

Fiziksel switch bulunmayan sanal ortamlarda trafik yansıtma, yazılım araçlarıyla gerçekleştirilebilir. Bu çalışmada fiziksel bir switch olmadığı için Linux'un yerleşik trafik kontrol aracı `tc` (traffic control) ve GRE (Generic Routing Encapsulation) tünelleme protokolü kullanılmıştır. Normalde fiziksel switch'lerde bu ayar CLI (Command Line Interface) üzerinden yapılır.

## 2. Lab Ortamı

### 2.1 Topoloji

Aşağıdaki üç sanal makine VMware Fusion üzerinde, aynı izole ağda (172.16.184.0/24) çalışmaktadır.

![Topoloji tablosu](table.png)

### 2.2 Trafik Akış Diyagramı

![Trafik akış diyagramı](image1.png)

## 3. Trafik Yansıtma Kurulumu

### 3.1 GRE Tüneli Nedir?

GRE (Generic Routing Encapsulation), bir ağ paketini başka bir paketin yüküne sararak taşıyan kapsülleme protokolüdür. Bu çalışmada GRE tüneli, kurban makinesindeki trafiğin kopyasını monitör makinesine iletmek için kullanılmıştır. `tc` aracının mirror aksiyonu kopyalanacak trafiği bir ağ arayüzüne yönlendirir; GRE tüneli bu iletimi ağ katmanında sağlar.

### 3.2 tc (Traffic Control) Nedir?

`tc`, Linux çekirdeğinin ağ trafiğini şekillendirme, sıralama ve yönlendirme aracıdır. Üç temel bileşeni vardır:

- **qdisc (queueing discipline):** Paketlerin nasıl sıraya alınacağını belirler. Bu çalışmada `ingress` qdisc, gelen trafiği yakalamak için kullanılmıştır.
- **Filter:** Hangi paketlerin kural kapsamına gireceğini belirler. `protocol all` ile tüm protokoller hedeflenmiştir.
- **Action:** Filtreye uyan pakete uygulanacak işlem. `mirred egress mirror` komutu paketi kopyalayarak GRE tüneline yönlendirir.

### 3.3 Kurban Makinesinde Uygulama

GRE çekirdek modülünün yüklenmesi:

```bash
sudo modprobe ip_gre
```

Kurban ile monitör arasında GRE tüneli oluşturulması:

```bash
sudo ip tunnel add mirror1 mode gre \
  remote 172.16.184.131 local 172.16.184.129 ttl 255
sudo ip link set mirror1 up
```

`tc` ile `ens160` arayüzüne gelen tüm trafiğin `mirror1` tüneline kopyalanması:

```bash
sudo tc qdisc add dev ens160 ingress
sudo tc filter add dev ens160 parent ffff: protocol all \
  u32 match u32 0 0 action mirred egress mirror dev mirror1
```

### 3.4 Monitor Makinesinde Uygulama

Monitor makinesinin GRE tünel paketlerini karşılayacak şekilde yapılandırılması:

```bash
sudo modprobe ip_gre
sudo ip tunnel add monitor1 mode gre \
  remote 172.16.184.129 local 172.16.184.131 ttl 255
sudo ip link set monitor1 up
```

> **Not:** Her VM yeniden başlatıldığında ayarların kalıcı olması için komutlar `/etc/networkd-dispatcher/routable.d/` dizininde script olarak tanımlanabilir (isteğe bağlı).

## 4. Saldırı Senaryosu

### 4.1 Nmap Port Taraması

Kali makinesinden kurban makinesine yönelik servis keşif taraması gerçekleştirilmiştir.

![Nmap taraması](image2.png)

Tarama sonucunda kurban makinesinde iki açık port tespit edilmiştir. FTP servisinin açık olması, şifrelenmemiş veri iletimi ihtimali demektir; bu durum trafik yansıtma analizi için hedef oluşturur.

### 4.2 FTP Bağlantısı

Kali makinesinden kurban makinesine FTP bağlantısı kurulup kullanıcı adı ve şifre gönderilmiştir.

![FTP bağlantısı](image3.png)

FTP protokolü kimlik bilgilerini düz metin (cleartext) olarak iletir. Bu nedenle ağ üzerinde konumlanmış bir dinleyici bu bilgileri kolaylıkla ele geçirebilir.

## 5. PCAP Analizi

### 5.1 Trafik Yakalama

Monitor makinesinde tshark kullanarak `monitor1` arayüzü dinlenmiş ve tüm gelen paketler `/tmp/capture.pcap` dosyasına kaydedilmiştir:

```bash
sudo tshark -i monitor1 -w /tmp/capture.pcap
```

> **Not:** tshark, Wireshark ile aynı paket yakalama motorunu (libpcap) kullanan komut satırı aracıdır. Grafik arayüzü gerektirmez.

### 5.2 Analiz Bulguları

Yakalanan PCAP dosyasının okunması:

```bash
sudo tshark -r /tmp/capture.pcap
```

Aşağıdaki kritik FTP paketleri tespit edilmiştir.

![Kritik FTP paketleri](image4.png)

### 5.3 Zararlı Aktivite Tespiti

PCAP analizi iki farklı aktivite zincirini ortaya koymaktadır:

1. **Keşif aşaması:** Kali makinesinden gerçekleştirilen Nmap taraması, kurban makinenin port yapısını ve servis sürümlerini tespit etti. Port 21 üzerinde vsftpd servisi açık görünmektedir.
2. **Kimlik bilgisi ele geçirme:** FTP protokolü, RFC 959 standardı gereği kimlik doğrulama bilgilerine şifreleme uygulamaz. Bu nedenle PCAP dosyasında kullanıcı adı ve şifre komutları düz metin olarak görülmektedir. Aynı ağ segmentindeki herhangi bir dinleyici bu bilgilere erişebilir.

## 6. Sonuç ve Öneriler

Bu çalışma, trafik yansıtma yönteminin sanal bir ortamda yazılımsal olarak uygulanabildiğini ve FTP protokolünün kimlik bilgilerini şifresiz iletmesi nedeniyle ciddi bir güvenlik açığı oluşturduğunu göstermektedir.

### 6.1 FTP Yerine Güvenli Alternatifler

- **SFTP (SSH File Transfer Protocol):** Dosya transferini SSH şifreleme katmanı üzerinden gerçekleştirir.
- **FTPS (FTP over TLS):** FTP protokolüne TLS şifreleme ekler.
- **SCP (Secure Copy Protocol):** SSH üzerinden dosya kopyalama sağlar.

### 6.2 Ağ İzleme Perspektifinden

Trafik yansıtma; IDS/IPS sistemleri, ağ trafiği analiz araçları ve adli bilişim çalışmalarında meşru bir kullanım alanına sahiptir. Aynı zamanda, ağda yetkisiz bir dinleyicinin konumlanması durumunda şifresiz protokollerin ne kadar büyük bir risk oluşturduğunu açıkça ortaya koymaktadır.
