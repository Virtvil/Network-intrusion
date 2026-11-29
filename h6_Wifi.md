# h6 Wifi
- Kurssi: Verkkoon tunkeutuminen ja tiedustelu (Karvinen 2026)
- Opettaja: Tero Karvinen & Lari Iso-Anttila
- Raportin kirjoittaja: Vili Virtanen
## Introduction Recon-01
_00. What is the contents of the file /root/flag.txt on the VM?_

_01. What is the channel that the wifi-global Access Point is currently using?_

Aloitin tehtävän nopeuttamalla omaa toimintaani korottamalla ittelleni sudo-oikeudet käyttämällä komentoa ```sudo su```. Tämän jälkeen lähdin suuntaamaan laitteen _etc_-kansioon, mutta huomasinkin näppäimistön olevan englanninkielisessä layoutissa. Vaihdoin näppäimistön suomalaiseen asetelmaan komennolla ```setxkbmap fi``` ja suuntasin _etc_-hakemistoon komennolla ```cd etc``` ja tarkistin kansion sisällön ```ls```-komennolla ja halutun ensimmäisen lipun ```cat flag.txt```-komennolla.

<img width="725" height="202" alt="VirtualBox_WiFiChallenge Lab v2 5 1_29_11_2026_18_19_34" src="https://github.com/user-attachments/assets/9ff1045b-c506-45d9-b771-91b580309c59" />

## Recon-01
Siirrytään tutkimaan kohdettamme. Aloitetaan tarkistamalla ip-osoitteet tähän asti tutuksi tulleella ```ip a```-komennolla.

<img width="804" height="791" alt="VirtualBox_WiFiChallenge Lab v2 5 1_29_11_2026_18_37_26" src="https://github.com/user-attachments/assets/0c090859-d7d6-46bf-887d-0b792ed10a6d" />

Kaikki WLAN yhteytemme näyttävät olevan poist päältä.
## Lähteet:
Karvinen 2026: Verkkoon tunkeutuminen ja tiedustelu. Luettavissa: https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/ Luettu 29.11.2026

WiFi Challenge Lab: Challenges. Luettavissa: https://lab.wifichallenge.com/challenges Luettu 29.11.2026
