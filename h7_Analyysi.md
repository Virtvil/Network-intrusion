# h7 Analyysi
- Kurssi: Verkkoon tunkeutuminen ja tiedustelu (Karvinen 2026)
- Opettaja: Tero Karvinen & Lari Iso-Anttila
- Raportin kirjoittaja: Vili Virtanen
## x) Luntti
Tämä lunttilappu kokoaa aikaisempien harjoitusten tärkeimmät työkalut, komennot ja menetelmät yhteen paikkaan.

Alkuperäiset raportit löytyvät GitHub-repositoriosta: https://github.com/Virtvil/Network-intrusion

Perusperiaate Capture The Flag tehtävään: Tutki ensin, kerää tietoa, tunnista protokolla ja valitse vasta sitten sopiva työkalu.

### 1. Linux ja Kali – peruskomennot

| Komento  | Selitys |
| ------------- | ------------- |
| pwd |	Näyttää nykyisen hakemiston |
| ls | Listaa hakemiston sisällön |
| ls -la | Näyttää myös piilotetut tiedostot |
| cd <kansio> | Siirtyy hakemistoon |
| cd .. | Siirtyy yhden hakemiston ylöspäin |
| cat <tiedosto>.txt | Tulostaa tiedoston sisällön |
| less tiedosto.txt | Avaa tiedoston luettavaksi |
| grep "teksti" <tiedosto> | Etsii tekstiä tiedostosta |
| find . -name "*.pcap" | Etsii PCAP-tiedostoja |
| ip a | Näyttää verkkoliittymät ja IP-osoitteet |
| ip route | Näyttää reititystaulun |
| ping 1.1.1.1 | Testaa verkkoyhteyttä |
| clear | Tyhjentää terminaalin |
| sudo apt update | Päivittää pakettiluettelon |
| sudo apt upgrade | Päivittää asennetut ohjelmat |
| sudo apt install <ohjelma> | Asentaa ohjelman |


### Verkkoliittymien tunnistaminen
```
ip a
ip route
iw dev
```

Yleisimmät verkkoliittymien nimien alkuosat:
```
en = Ethernet eli langallinen verkkoyhteys
wl = WLAN eli langaton verkkoyhteys
lo = Loopback eli koneen sisäinen verkkoliittymä
```

### 2. Wireshark – verkkoliikenteen analysointi

Milloin käytetään?

- Kun tehtävässä annetaan PCAP-tiedosto tai pitää selvittää, mitä verkkoliikenteessä tapahtuu.

Wiresharkilla voidaan kaapata ja analysoida verkkopaketteja.

Käynnistys
```
wireshark
```

**PCAP-tiedoston tutkiminen**

```
Avaa Wireshark.
Valitse File > Open.
Valitse tehtävänannossa annettu .pcap-tiedosto.
Tarkastele pakettien sisältöä.
Valitse yksittäinen paketti ja avaa sen protokollatiedot.
Käytä "Display Filter"-kenttää kiinnostavan liikenteen rajaamiseen.
```

Tärkeimmät Wireshark-filtterit

| Filtteri | Mitä näyttää? |
| ------------- | ------------- |
| dns | DNS-liikenne |
| http | HTTP-liikenne |
| tcp | TCP-paketit |
| udp |UDP-paketit |
| arp | ARP-liikenne |
| icmp | ICMP-liikenne |
| ip.addr == 192.168.1.1 | Tietty IP-osoite |
| ip.src == 192.168.1.1 | Tietystä IP-osoitteesta lähtevät paketit |
| ip.dst == 192.168.1.1 | Tiettyyn IP-osoitteeseen menevät paketit |
| tcp.port == 80 | TCP-portin 80 liikenne |

TCP/IP-mallin neljä kerrosta 

Kun tehtävässä pyydetään tunnistamaan TCP/IP-mallin kerrokset paketista, etsi seuraavat tiedot:

| Kerros | Esimerkki | Mitä tarkoittaa? |
| ------------- | ------------- | ------------- |
| Linkkikerros | Ethernet | Laitteiden välinen lähiverkkoliikenne |
| Internet-kerros | IPv4 / IPv6 | IP-osoitteet ja reititys |
| Kuljetuskerros | TCP / UDP | Tiedonsiirto laitteiden välillä |
| Sovelluskerros | DNS / HTTP | Sovellusten käyttämät protokollat |

Wireshark-vinkki:

Valitse Statistics > Protocol Hierarchy, kun haluat nähdä nopeasti mitä protokollia kaappaus sisältää.

```
Mitä PCAP-tiedostosta kannattaa etsiä?
Mitkä IP-osoitteet esiintyvät liikenteessä?
Mitä DNS-kyselyitä tehdään?
Millä verkkosivustoilla käyttäjä on vieraillut?
Mitä protokollia käytetään?
Kuinka monta pakettia kaappaus sisältää?
Näkyykö MAC-osoitteita?
```

Huomaa, että satunnaistettu MAC-osoite ei välttämättä paljasta laitteen valmistajaa.

### 3. SDR – radioliikenteen tutkiminen

Milloin käytetään?
- Kun tehtävässä käsitellään radiotaajuuksia, radiosignaaleja tai langatonta tiedonsiirtoa.

Aiemmissa harjoituksissa käytettyjä työkaluja:

```
WebSDR
rtl_433
Universal Radio Hacker (URH)
HackRF
WebSDR
```

Verkkosivusto: https://websdr.org/

WebSDR mahdollistaa radioliikenteen kuuntelun etänä.

Toimintatapa:

```
Avaa WebSDR-sivusto.
Valitse kartalta radioasema.
Avaa aseman kuuntelusivu.
Valitse kiinnostava taajuus.
Tutki käytössä olevaa modulaatiota.
Kuuntele lähetystä ja tee havaintoja.
```

**Modulaatiot**

| Modulaatio |Selitys |
| ------------- | ------------- |
| AM | Amplitudimodulaatio |
| FM | Taajuusmodulaatio |
| USB | Upper Sideband |
| LSB | Lower Sideband |
| ASK | Amplitude Shift Keying |
| FSK | Frequency Shift Keying |

Muista: eri radiolähetykset käyttävät erilaisia modulaatiotapoja.

**rtl_433**

Ohjelmaa käytetään erityisesti 433 MHz:n alueen laitteiden radiolähetysten tunnistamiseen ja analysointiin.

Ohjelman käynnistys:
```
rtl_433
```

Tallennetun näytteen analysointi:
```
rtl_433 -r tiedosto.cs8
```

**Universal Radio Hacker (URH)**

URH on ohjelma radiotaajuussignaalien tarkempaan tutkimiseen.

Käynnistys:
```
urh
```

URH:n käyttö
```
Avaa URH.
Valitse File > Open.
Avaa tallennettu radiosignaalitiedosto.
Tarkastele signaalin yleiskuvaa.
Käytä Autodetect parameters -toimintoa.
Tutki löydettyä modulaatiota.
Vaihda Signal View > Demodulated.
Tarkastele purettua bittijonoa.
```

Mitä radiosignaalista kannattaa tutkia?
```
Taajuus (MHz).
Signaalin kesto.
Tiedoston koko.
Käytetty modulaatio.
Bittijonon pituus.
Pakettien lukumäärä.
Mahdolliset laite- ja protokollatunnisteet.
```

### 4. NFC ja RFID

Milloin käytetään?

Kun tehtävässä käsitellään kulkukortteja, älykortteja, NFC:tä tai RFID-tunnisteita.

RFID vs. NFC
- RFID = Radio Frequency Identification.
- NFC = Near Field Communication.

RFID on yleisempi radiotaajuinen tunnistustekniikka. NFC on lyhyen kantaman langaton tiedonsiirtotekniikka.

Käyttökohteita:

```
Maksukortit.
Kulkukortit.
Passit.
Henkilökortit.
NFC-maksaminen.
APDU – Application Protocol Data Unit
```

Tehtävässä kannattaa tunnistaa:

```
Mikä on kortin tyyppi?
Käytetäänkö NFC:tä vai muuta RFID-tekniikkaa?
```

### 5. Mininet ja verkkotopologiat

Milloin käytetään?

Kun tehtävässä käsitellään virtuaalisia verkkoja, kytkimiä, verkkolaitteita tai SDN-verkkoja.

Mininet mahdollistaa virtuaalisten verkkojen rakentamisen ja tutkimisen.

Käynnistäessä mininet muista seuraavat:
```
sudo loadkeys fi
sudo ip link set eth1 up
sudo dhclient eth1
```

Esimerkki yksinkertaisesta topologiasta:

```
sudo mn --topo single,3 --mac --switch ovsk --controller remote
```

Komennon osat:

| Osa | Selitys |
| ------------- | ------------- |
| sudo mn | Käynnistää Mininetin pääkäyttäjän oikeuksilla |
| --topo single,3 | Yksi kytkin ja kolme laitetta |
| --mac | Käyttää määriteltyjä MAC-osoitteita |
| --switch ovsk | Open vSwitch -kytkin |
| --controller remote | Käyttää ulkoista ohjainta |

Hyödyllisiä Mininet-komentoja:

| Komento | Selitys |
| ------------- | ------------- |
| pingall | Testaa yhteydet kaikkien laitteiden välillä |
| nodes | Listaa verkon laitteet |
| net | Näyttää verkkoyhteydet |
| dump | Näyttää laitteiden tiedot |
| exit | Poistuu Mininetistä |

**Ryu Controller**

Ryu on SDN-verkon ohjain.

Esimerkki harjoitusympäristössä:
```
ryu-manager ryu.app.simple_switch_13
```

Tämä käynnistää yksinkertaisen OpenFlow 1.3 -kytkinsovelluksen.

SSH-yhteys Mininet-koneeseen
```
ip a
```
Tarkista Mininet-koneen IP-osoite.

Yhteyden muodostaminen:
```
ssh mininet@192.168.56.105
```
Korvaa IP-osoite oikealla osoitteella!!!!

**Verkkoliikenteen tarkkailu**

Tärkeät työkalut:

```
tcpdump = verkkopakettien kaappaaminen.
Wireshark = kaapattujen pakettien graafinen analysointi.
SSH = etäyhteyden muodostaminen.
Ryu = SDN-verkon ohjaaminen.
```

### 6. Wi-Fi-verkkojen tutkiminen

Milloin käytetään?
- Kun tehtävässä pyydetään tutkimaan tukiasemia, MAC-osoitteita, kanavia tai Wi-Fi-verkon ominaisuuksia.

Tärkeimmät työkalut:
```
airmon-ng
airodump-ng
iw
ip
```

Verkkokorttien tarkistaminen
```
ip a
```

Näyttää verkkoliittymät ja niiden IP-osoitteet.
```
iw dev
```

Näyttää langattomat verkkoliittymät.

**Monitor Mode**

Monitor Mode mahdollistaa langattoman verkkoliikenteen passiivisen tarkkailun tuetulla verkkokortilla.

Aiemmassa harjoituksessa käytetty komento:
```
sudo airmon-ng start wlan0
```

Tarkista tämän jälkeen uudelleen verkkoliittymän nimi:
```
iw dev
```

Huomaa, että monitorointitilan käyttöönotto voi muuttaa verkkoliittymän nimeä.

Wi-Fi-terminologia

| Termi | Selitys |
| ------------- | ------------- |
| SSID | Langattoman verkon nimi |
| BSSID | Tukiaseman MAC-osoite |
| MAC | Verkkolaitteen osoite |
| ESSID | Langattoman verkon tunniste/nimi |
| Channel | Käytetty radiokanava |
| Probe Request | Asiakkaan lähettämä verkon etsintäpyyntö |
| Monitor Mode | Langattoman liikenteen tarkkailutila |

Wi-Fi-tutkimuksen eteneminen
```
Tarkista käytettävissä olevat verkkokortit.
Tunnista langattomat verkkoliittymät.
Tarkista, onko käytettävissä monitorointitila.
Tutki laboratorioympäristön tukiasemia.
Kirjaa SSID, BSSID ja kanava.
Tarkastele asiakkaiden ja tukiasemien välisiä havaintoja.
Vertaa havaintoja tehtävänannossa annettuihin tietoihin.
```

**Wi-Fi-löydösten tulkinta**

Jos tehtävä kysyy tukiaseman kanavaa, etsi kyseisen BSSID:n yhteydessä näkyvä Channel-arvo.

Jos tehtävä kysyy MAC-osoitetta, tarkista, puhutaanko asiakkaan MAC-osoitteesta vai tukiaseman BSSID:stä.

Ne eivät tarkoita samaa asiaa!

### 7. ARP ja verkkoprotokollat

ARP = Address Resolution Protocol.

ARP:n tehtävänä on selvittää IP-osoitetta vastaava MAC-osoite lähiverkossa.

ARP:n toiminta
```
    Laite haluaa lähettää tietoa toiselle IP-osoitteelle.
    Laite tarkistaa, löytyykö kohteen MAC-osoite ARP-välimuistista.
    Jos osoitetta ei löydy, laite lähettää ARP Request -pyynnön.
    Kohde tai verkon oikea laite vastaa ARP Reply -viestillä.
    IP-osoite ja MAC-osoite voidaan yhdistää.
```

ARP vs. DNS

| Protokolla | Tehtävä |
| ------------- | ------------- |
| ARP | IP-osoitteen yhdistäminen MAC-osoitteeseen | 
| DNS | Verkkotunnuksen yhdistäminen IP-osoitteeseen | 
| DHCP | IP-asetusten jakaminen laitteille | 
| ICMP | Verkkoyhteyden ja virhetilanteiden ilmoittaminen | 
| TCP | Luotettava tiedonsiirto |
| UDP | Yhteydetön tiedonsiirto |

**ARP-liikenteen tutkiminen**

Wiresharkissa:

Tarkastele:
```
ARP Request -viestejä.
ARP Reply -viestejä.
Lähettäjän IP- ja MAC-osoitteita.
Vastaanottajan IP- ja MAC-osoitteita.
```
ARP-spoofing eli ARP-myrkytys tarkoittaa ARP-tietojen väärentämistä. Se voi mahdollistaa liikenteen ohjaamisen väärälle laitteelle. Tutki ilmiötä vain eristetyssä laboratorioympäristössä.

### 8. Pikaopas – mikä työkalu mihinkin?
| Tehtävänannossa esiintyy | Työkalu |
| ------------- | ------------- |
| PCAP-tiedosto | Wireshark |
| Verkkopakettien analysointi | Wireshark |
| DNS-kyselyt | Wireshark |
| Radiotaajuus | WebSDR / rtl_433 |
| 433 MHz signaali | rtl_433 |
| Radiosignaalin tarkempi tutkiminen | URH |
| ASK / FSK | URH |
| Virtuaalinen verkkotopologia | Mininet |
| SDN | Ryu |
| Verkkoliittymät | ip / iw |
| Wi-Fi-tukiasemat | airodump-ng |
| Monitor Mode | airmon-ng |
| Etäyhteys | SSH |
| Verkkopakettien kaappaus | tcpdump |

## a) Analysoi signaali
Päätin lähteä tutkimaan tehtävässä Bluetooth signaalia käyttäen WireSharkia, sillä koin aiheen kiinnostavaksi, emmekä ole tunneilla aiemmin tutkineet Bluetooth signaaleja! Aloitin siirtymällä WireSharkin SampleCaptures-sivustella ja lataamalla täältä itselleni kaapatun ```l2ping.cap``` Bluetooth-signaalin.

Dokumentaatio kertoo meille signaalista seuraavaa:
- Signaali on kaapattu Linuxin BlueZ-Bluetooth-ohjelmistopinolla.
- Kaappaukseen on käytetty hcidump-työkalua.
- Liikenne on tuotettu Linuxin l2ping-komennolla.

Näemme heti toisen laitteen olevan Motorola-valmistajan laite.

<img width="1302" height="799" alt="VirtualBox_Kali_06_12_2026_22_33_45_MOTOROLA" src="https://github.com/user-attachments/assets/c77de8ce-710c-4d8b-a7b7-4f726a6c3f23" />


Avaamalla ensimmäisen paketin näemme kaappauksen ajankohtana 10.4.2006, klo 12:38.

<img width="1302" height="799" alt="VirtualBox_Kali_06_12_2026_22_33_45_AIKA" src="https://github.com/user-attachments/assets/a20075b2-4b08-4df9-a701-a1a80f42b4ec" />

Käyttämällä ```btl2cap```-seulontaa näemme laitteiden välisen liikenteen, jossa laitteet lähettävät toisilleen echo-pyynnöt ja vastaukset.

<img width="974" height="255" alt="VirtualBox_Kali_06_12_2026_22_46_23" src="https://github.com/user-attachments/assets/d7e39056-e02a-4944-b96e-158656f38a51" />

Vaikuttaa että kyseinen esimerkkikaappaus on lähinnä yhteydenotto Linux-laitteen ja Motorola-laitteen välillä. Tutkimalla paketteja ei näiden välillä vaihdeta salasanoja vaan laitteiden välillä luodaan simppeli linkityksen menettelytapa. 

<img width="1330" height="855" alt="VirtualBox_Kali_06_12_2026_22_58_12" src="https://github.com/user-attachments/assets/764c4672-c6ac-45e8-8ff5-af80c70bac32" />

Host-laite pyytää tässä tapauksessa kirjoittamaan kohteelle:

```
Enable Role Switch: true
Enable Hold Mode: true
Enable Sniff Mode: true
Enable Park Mode: true
```

<img width="861" height="338" alt="VirtualBox_Kali_06_12_2026_23_06_28" src="https://github.com/user-attachments/assets/24647754-9bb6-4c89-8d1d-a80b8f891beb" />


Kaikenkaikkiaan yhteyden luonnissa ja purkamisessa on näyttänyt kestävän vain 10 sadasosasekunttia (aloitusaika aiemmin mainittu 12:38:05, päättymisaika 12:38:15).

## Lähteet: 

Karvinen 2026: Verkkoon tunkeutuminen ja tiedustelu. Luettavissa: https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/ Luettu 6.12.2026

Virtanen 2026: Network Intrusion. Luettavissa: https://github.com/Virtvil/Network-intrusion Luettu 6.12.2026

Wireshark s.a: SampleCaptures Bluetooth. Luettavissa: https://wiki.wireshark.org/samplecaptures#bluetooth Luettu 6.12.2026
