# How to install and use JeDI on Ubuntu 26.04
Oneliner for a virgin _Ubuntu 26.04_ install:
```
wget -qO- https://raw.githubusercontent.com/llogar/JeDI/refs/heads/main/tools/build_JeDI.sh | bash
```
Or do it yourself, step by step:
<br><br>
First install required packages:
```
sudo apt install -y git curl build-essential maven ant automake libtool-bin pkg-config \
     pcscd pcsc-tools help2man openjdk-17-jdk-headless opensc libengine-pkcs11-openssl \
     libpcsclite-dev libssl-dev libeac-dev
```
Add _engines_ section to `/etc/ssl/openssl.cnf`:
```
--- a/etc/ssl/openssl.cnf
+++ b/etc/ssl/openssl.cnf
@@ -52,6 +52,7 @@
 
 [openssl_init]
 providers = provider_sect
+engines = engine_sect
 
 # List of providers to load
 [provider_sect]
@@ -60,6 +61,9 @@
 # included fipsmodule.cnf.
 # fips = fips_sect
 
+[engine_sect]
+pkcs11 = pkcs11_sect
+
 # If no providers are activated explicitly, the default one is activated implicitly.
 # See man 7 OSSL_PROVIDER-default for more details.
 #
@@ -71,6 +75,11 @@
 [default_sect]
 # activate = 1
 
+[pkcs11_sect]
+engine_id = pkcs11
+dynamic_path = /usr/lib/x86_64-linux-gnu/engines-3/pkcs11.so
+MODULE_PATH = /usr/lib/x86_64-linux-gnu/opensc-pkcs11.so
+init = 0
 
 ####################################################################
 [ ca ]
```
_vpcd_ doesn't like _pcscd_'s **auto-exit**, so disable it:
```
--- a/usr/lib/systemd/system/pcscd.service
+++ b/usr/lib/systemd/system/pcscd.service
@@ -5,7 +5,7 @@
 Documentation=man:pcscd(8)
 
 [Service]
-ExecStart=/usr/sbin/pcscd --foreground --auto-exit $PCSCD_ARGS
+ExecStart=/usr/sbin/pcscd --foreground $PCSCD_ARGS
 ExecReload=/usr/sbin/pcscd --hotplug
 EnvironmentFile=-/etc/default/pcscd
 User=pcscd
```
Here is a oneliner to do it:
```
curl -fsSL https://raw.githubusercontent.com/llogar/JeDI/refs/heads/main/patches/ubuntu_sysconf.patch | sudo patch -d / -p 1
```
Reload _systemd_ configuration
```
sudo systemctl daemon-reload
```
Fetch, compile and install _vpcd_ - a virtual smartcard reader driver:
```
cd
rm -rf vsmartcard
git clone -b JeDI https://github.com/llogar/vsmartcard.git
cd vsmartcard/virtualsmartcard
autoreconf -vis
./configure --prefix=/usr --enable-serialdropdir=/usr/lib/pcsc/drivers/vpcd --enable-serialconfdir=/etc/reader.conf.d
make 
sudo make install
```
Once a _vpcd_ is installed, restart _pcscd_:
```
sudo systemctl restart pcscd.service
```
Check if virtual reader has been created:
```
opensc-tool --list-readers
```
```
# Detected readers (pcsc)
Nr.  Card  Features  Name
0    No              Virtual PCD 00 00
```
For the next steps java will be needed, so export some variables:
```
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export JC_CLASSIC_HOME=$HOME/JeDI/tools/oracle_javacard_sdks/jc305u3_kit
```
Fetch and compile _JeDI_ - an **eOI** javacard applet:
```
cd
rm -rf JeDI
git clone https://github.com/llogar/JeDI.git
cd JeDI
ant
```
Fetch and compile _JCardSim_ - a javacard simulator framework:
```
cd
rm -rf jcardsim
git clone -b JeDI-jcardsim https://github.com/llogar/jcardsim.git
cd jcardsim
mvn initialize
mvn install
```
You can start the simulator now:
```
~/JeDI/tools/JeDI-vsmartcard.sh start
```
After a couple of seconds you should see something like this:
```
VSmartCard running as PID 13810; config: /home/jedi/JeDI/build/jcardsim/jcardsim_JeDI.cfg; log: /home/jedi/JeDI/build/jcardsim/jcardsim.log
# Detected readers (pcsc)
Nr.  Card  Features  Name
0    Yes             Virtual PCD 00 00
Creating applet instance E828BD080F014E585030
Using reader with a card: Virtual PCD 00 00
Sending: 80 B8 00 00 33 0A E8 28 BD 08 0F 01 4E 58 50 30 00 26 C9 24 E1 0A E8 28 BD 08 0F 01 4E 58 50 30 E0 01 31 31 32 32 33 33 31 32 33 34 35 36 39 38 37 36 35 34 33 32 31 30 00 
Received (SW1=0x90, SW2=0x00):
E8 28 BD 08 0F 01 4E 58 50 30 .(....NXP0
Creating applet instance E828BD080F014E585031
Using reader with a card: Virtual PCD 00 00
Sending: 80 B8 00 00 33 0A E8 28 BD 08 0F 01 4E 58 50 31 00 26 C9 24 E1 0A E8 28 BD 08 0F 01 4E 58 50 31 E0 01 31 31 32 32 33 33 31 32 33 34 35 36 39 38 37 36 35 34 33 32 31 30 00 
Received (SW1=0x90, SW2=0x00):
E8 28 BD 08 0F 01 4E 58 50 31 .(....NXP1
Creating applet instance A0000002471001
Using reader with a card: Virtual PCD 00 00
Sending: 80 B8 00 00 30 0A E8 28 BD 08 0F 01 4E 58 50 30 00 23 C9 21 E1 07 A0 00 00 02 47 10 01 E0 01 31 31 32 32 33 33 31 32 33 34 35 36 39 38 37 36 35 34 33 32 31 30 00 
Received (SW1=0x90, SW2=0x00):
E8 28 BD 08 0F 01 4E 58 50 30 .(....NXP0
JeDI applet instances are installed. Stop the simulator with: /home/c7vpn/JeDI/tools/JeDI-vsmartcard.sh stop
ATR: 3B8580018073C821100E (contactless)
Trust the Force. Verify the Signature.
```
Before testing the virtual card, if wireless reader is simulated (you can change reader type by editing `JeDI-vsmartcard.sh`), do not forget to set the CAN (initial PIN is **123456** and PUK is **9876543210**):
```
export EOI_CAN=112233
```
Check if card and reader are recognized:
```
opensc-tool --atr
```
```
Using reader with a card: Virtual PCD 00 00
3b:85:80:01:80:73:c8:21:10:0e
```
Now you can use the card as you would a real one:
```
pkcs11-tool --list-slots
```
```
Available slots:
Slot 0 (0x0): Virtual PCD 00 00
  token label        : Prijava brez PIN-a
  token manufacturer : NXP
  token model        : ChipDocLite
  token flags        : login required, token initialized, PIN initialized, readonly
  hardware version   : 0.0
  firmware version   : 0.0
  serial num         : e0dcaa537596b205
  pin min/max        : 6/6
  uri                : pkcs11:model=ChipDocLite;manufacturer=NXP;serial=e0dcaa537596b205;token=Prijava%20brez%20PIN-a
Slot 1 (0x1): Virtual PCD 00 00
  token label        : Podpis in prijava (Norm PIN)
  token manufacturer : NXP
  token model        : ChipDocLite
  token flags        : login required, token initialized, PIN initialized
  hardware version   : 0.0
  firmware version   : 0.0
  serial num         : e0dcaa537596b205
  pin min/max        : 6/6
  uri                : pkcs11:model=ChipDocLite;manufacturer=NXP;serial=e0dcaa537596b205;token=Podpis%20in%20prijava%20%28Norm%20PIN%29
Slot 2 (0x2): Virtual PCD 00 00
  token label        : Podpis in prijava (Sig PIN)
  token manufacturer : NXP
  token model        : ChipDocLite
  token flags        : login required, token initialized, PIN initialized
  hardware version   : 0.0
  firmware version   : 0.0
  serial num         : e0dcaa537596b205
  pin min/max        : 6/6
  uri                : pkcs11:model=ChipDocLite;manufacturer=NXP;serial=e0dcaa537596b205;token=Podpis%20in%20prijava%20%28Sig%20PIN%29
```
...use the _Fran Novak (eOI - prijava)_ certificate for client certificate _TLS_ authentication:
```
printf 'GET /mtls HTTP/1.0\r\nHost: www.mtls.local\r\n\r\n' | openssl s_client -connect www.mtls.local:443 -servername www.mtls.local -engine pkcs11 -keyform ENGINE \
   -key "pkcs11:token=Podpis in prijava (Norm PIN)?pin-value=123456" -cert "$HOME/JeDI/certs/Podpis in prijava/Fran Novak (eOI - prijava).crt" -quiet  -verify_quiet
```
```
engine "pkcs11" set.
Connecting to 127.0.0.1
HTTP/1.1 200 OK
Date: Wed, 09 Dec 2026 22:31:57 GMT
Server: Apache/2.4.25 (Raspbian)
Cache-Control: no-store
Vary: Accept-Encoding
Connection: close
Content-Type: text/plain; charset=utf-8

Chain: verified
SI-TRUST eID Root
    SI-TRUST eID Visoka raven
        Fran Novak (eOI - prijava)
```

