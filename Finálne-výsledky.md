# Vytvorenie prostredia na testovanie

Na overovanie výsledkov sme potrebovali použiť rovnaké prostredie aké bolo použité v článku. V článku sú spomenuté nástroje aké autori pri meraní použili ale nekonkretizujú o aké verzie jednotlivých nástrojov ide. Autori využívajú nástroje s verejnými git repozitármi, takže naše merania sme realizovali na verziách nástrojov nastavených podľa preferencií jednotlivých repozitárov.

## RipL
Ako sme spominali už v  kontrolnom body využivme Ripl, teda python knižnicu. Konkrétne jej najvyššiu verziu, ktorá bola commitnutá 350ff5c  on Jun 21, 2013. 

## RipLPox
Pri RipLPox kontrolery bola tiež použitá posledná commitnutá verzia (commit 9e8eb84) z 21. júna 2013. 

## Pox
V práci používame verziu carp, ktorá bola doporučovaná autormi [ripLpoxu](https://github.com/brandonheller/riplpox/blob/master/INSTALL) ako jediná overená verzia. Tiež ako ripL a ripLpox aj tu je posledný commit z roku 2013. 

## Mininet

Pri verziách mininetu sme riešili viacero problémov. Riešenie bolo používanie verzie 2.0.0. Počas testovania sme zistili, že verzia 2.0.0 nemá implementovaný príkaz switch stop. Tak isto ako 2.1.0. Namiesto samotného vypínania switchov sme sa rozhodli, že budeme vypínať linky medzi switchami.

## Ďalšie riešenia problemov

Prvý error bol pri spustení prikazu pingall. Problem bol v libopenflow.py v pox kontrolery, kde bolo potrebné definovať implicitne buffer_id. 

Line 2311:
    if buffer_id == -1:
        buffer_id = 0

Druhý problem bol v tom, že v mininete po zadani prikazu link sw1 sw2 down sa linka medzi switchmi nevypla a nadalej sa používala. V minite 2.1.0 prikaz link sw1 sw2 down fungoval ale kontroler nedokazal nastavovať novú cestu. Naše riešenie bolo pridať do subore ripl/ripl/dctopo.py if kde bude podľa agg_id switcha rozhodovať či vytvoriť daný switch alebo nevytvoriť.

![](https://imgur.com/wLaIzMS.jpg)

## Konečný problém
Pri zmene topológií, teda vypnutí liniek medzi switchami v mininete kontroler nevedel pracovať s novou topológiou, kdeže bol sušťaný s topológiou 4 fat-tree. ~/pox/pox.py riplpox.riplpox --topo=ft,4 --routing=random --mode=reactive