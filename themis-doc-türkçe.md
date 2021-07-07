# Başlamadan önce

Themis bir paket yöneticisi değildir temelinde yerel paket yöneticilerini kullanır themisin amacı basit yapıları birden çok platforma ayrı ayrı paket haline getirmek yerine sadece bağımlılıklarını değişkenler olarak belirtmenizin yeteceği bir çok amaçlı çapraz betik yönetim aracıdır (NOT ilk sürüm için herhangi bir versyon yönetim sistemi yoktur).

## Gereklilikler:
```
bash, python3/pip3(opt), ruby/gem(opt), wget, curl, gzip/tar
```

## Kurulum:
```bash
~$ git clone https://github.com/ByCh4n-Group/themis.git && cd themis && sudo make install
```

# Argümanlar ve kullanım amaçları
- --help, help, --yardım, yardım, -h
help argümanı diğer araçta ki argümanları ve kullanım amaçlarını ekrana yazdırır.

- --makepackage, makepackage, --paketyap, paketyap, -mp
paketyap argümanı ile Paket hazırlama prosedürüne göre hazırlanmış projeleri paket haline getirir. parametre(ler) olarak belirttiğiniz dizin(leri) önce doğrular eğer prosedüre uyuyor ise tar.gz(gzip) ile sıkıştırılmış dosya haline getirir ve komutu çalıştırığınız dizine kaydeder burada ki önemli husus kaydedilen paketin isminde "_" karakterinin olmaması ve dosya adının bitişik olmasıdır.

```bash
themis --makepackage <directory>
```

- --localinstall, localinstall, --lokalyükle, lokalyükle, -li
lokalyükle argümanı ile sıkıştırdığınız themis paketi dosyalarını sisteme kurabilirsiniz bu argüman root yetkileri ile çalıştırılmalıdır ancak themisin kendine ait bir paket derleme sistemi yoktur içerisinde ki bash betiklerinin fonksyonları ile prosedürü tespit eder buna göre paket(leriniz)'i kurar.

```bash
sudo themis --localinstall <package>.tar.gz
```

- --install, install, --yükle, yükle, -i
yükle argümanı root hakları ile kullanılmalıdır temelinde lokalyükle'nin fonksyonlarını kullanır katalog mantığı ile çalışır depolarınızın indexleri /usr/share/themis/index.sh dosyasında yer alır bu dosyadan istediğiniz depoları ekleyip kaldırabilirsiniz bu işlemi nasıl yapacağınızı Depo oluşturma, ekleme ve kaldırma kısmından ulaşabilirsiniz.
