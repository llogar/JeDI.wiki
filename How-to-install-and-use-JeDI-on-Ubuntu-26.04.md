First install required packages:

`sudo apt install git build-essential maven ant automake libtool-bin pkg-config pcscd pcsc-tools help2man openjdk-17-jdk-headless opensc libengine-pkcs11-openssl libpcsclite-dev libssl-dev libeac-dev`
```
-- a/etc/ssl/openssl.cnf
+++ b/etc/ssl/openssl.cnf
@@ -52,6 +52,7 @@
 
 [openssl_init]
 providers = provider_sect
+engines = engine_section
 
 # List of providers to load
 [provider_sect]
@@ -391,3 +392,12 @@
 
 .include /var/lib/crypto-config/profiles/current/openssl.conf.d
 .include /etc/ssl/openssl.conf.d
+
+[engine_section]
+pkcs11 = pkcs11_section
+
+[pkcs11_section]
+engine_id = pkcs11
+dynamic_path = /usr/lib/x86_64-linux-gnu/engines-3/pkcs11.so
+MODULE_PATH = /usr/lib/x86_64-linux-gnu/opensc-pkcs11.so
+init = 0
```



sudo patch -p1 -d / < openssl.cnf.patch
sudo patch -p1 -d / < pcscd.service.patch
sudo cp /usr/share/doc/opensc/examples/opensc.conf.example /etc/opensc/opensc.conf

sudo systemctl daemon-reload

cd
git clone -b JeDI https://github.com/llogar/vsmartcard
cd vsmartcard/virtualsmartcard
autoreconf -vis
./configure --prefix=/usr --enable-serialdropdir=/usr/lib/pcsc/drivers/vpcd --enable-serialconfdir=/etc/reader.conf.d
make 
sudo make install

sudo service pcscd restart

export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64

cd
git clone https://github.com/llogar/JeDI
cd JeDI
ant

export JC_CLASSIC_HOME=$HOME/JeDI/tools/oracle_javacard_sdks/jc305u3_kit

cd
git clone -b JeDI https://github.com/llogar/jcardsim
cd jcardsim
mvn initialize
mvn install

cd
~/JeDI/tools/JeDI-vsmartcard.sh start

export EOI_CAN=112233

opensc-tool --atr

printf 'GET /mtls HTTP/1.0\r\nHost: www.ht2.eu\r\n\r\n' | openssl s_client -connect www.ht2.eu:443 -servername www.ht2.eu -engine pkcs11 -keyform ENGINE \
   -key "pkcs11:token=Podpis in prijava (Norm PIN)?pin-value=123456" -cert "$HOME/JeDI/certs/Podpis in prijava/Fran Novak (eOI - prijava).crt" -quiet -verify_quiet

