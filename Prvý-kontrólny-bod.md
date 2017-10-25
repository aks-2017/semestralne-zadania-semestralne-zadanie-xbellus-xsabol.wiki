# Náš članok
Link Failure Analysis in SDN Datacenter Using RipL-POX Controller
http://ieeexplore.ieee.org/document/7440462/

* ## RipL-POX  - https://github.com/brandonheller/riplpox
Je to jednoduchý data center controller postevený na Ripl. Je to OpenFlow controler, ktorý používa statický popis siete na to aby prepojil jednotlive komponenty. RipL-POX poskytuje multipath switching.

Ripcord-Lite (RipL) - je to Python knižnica na zjednodušenie vytvorenia "kódu" v dátových centrách, ako sú OpenFlow kontrolery, simulácie a miminet topológie.
https://github.com/brandonheller/ripl

* ## Fat Tree topologia 
Fat tree je univerzálna topológia pre poskytovanie výkonnej, spoľahlivej, robustnejšej komunikácií v sieti. Bola vytvorená v roku 1985 Charlsom E. Leisersonom z Massachusetts Institute of Technology. Na rozdiel od Tree topológie kde každá vetva má rovnako hrubé vetvy, bez ohľadu na jej pozíciu v hierarchií, majú vo Fet tree topológií vetvy bližšie ku ku rootu (koreňu stromu) hrubšie vetvy. Hrúbku vetiev, respektíve šírka prenosového pásma v sieti sa teda zväčšuje každým stupňom hierarchie stromu až ku najširšiemu pásmu pri koreni stromu.

* ## OpenFlow 1.0
Je otvorený štandard, protokol, ktorý sa implementuje do sieťových prvkov ako sú prepínače, smerovače a bezdrôtové prístupové body. Tento protokol definuje správy a ich spracúvanie v komunikácií medzi OpenFlow sieťovými prvkami a kontrolérom. V riešení opísanom v článku bol využitý OpenFlow verzie 1.0.

# Čo chceme overiť
Cieľom nášho semestrálneho projektu je overiť vysledky článku. Výsledok článku je tabuľka výkonov siete v jednotlivých scenároch (obrazky nižšie) v pomere s výkonom v základnej Fat tree sieti. Výkon siete je charakterizovaný ako šírka pásma. Vzorec na výpočet výkonu v jednotlivých scenároch je šírka pásma v scenáry/ celková šírka pásma. Šírka prenosového pásma sa bude meriať pomocou nástroja iPref.

# Návrh
Jednotlivé scenáre, ktoré budu implementované a budeme na nich overovať výsledky článku. Rozdiel medzi článkovou verziou a nami testovanom je počet hostov na jeden access switch. V článkových testoch sú 2 host počítače. V nami implementovaných scenároch bude iba jeden host.

## Scenár 1 - 1 Aggregation down
![](https://imgur.com/OW4KOGk.jpg)

## Scenár 2 - 2 Aggregation down
![](https://imgur.com/QPrGQtd.jpg)

## Scenár 3 - 3 Aggregation down
![](https://imgur.com/VRCgjf1.jpg)

## Scenár 4 - 1 Core down
![](https://imgur.com/ywIIDNw.jpg)

## Scenár 5 - 1 Core & Aggregation down
![](https://imgur.com/XZQhufL.jpg)

## Scenár 6 - 2 Core down
![](https://imgur.com/YSk6mHn.jpg)

## Performance
h_x a h_y predstavuju vsetky dvojice hostov
![](https://i.imgur.com/wRJgWvg.png)

## Overovaný výsledok
Táto tabúľka reprzentuje jednotlivé výkony v scenároch. Našou semestrálnou úlohou je overiť výsledky z článku.

![](https://imgur.com/hRUftcm.jpg) 

