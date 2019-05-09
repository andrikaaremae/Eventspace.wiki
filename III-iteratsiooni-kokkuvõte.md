

Kolmanda iteratsiooni lõpuks oleme jõudnud valmis rakenduse prototüübi, millel on olemas põhifunktsionaalsus, kuid mis vajaks veel mõningast arendamist.

**Artjom:**
1. Muudetud testide nimed, http://localhost:8080 viidud confi
2. Riigi ja maakonna kuvamine API'st
3. Autoriseerimise eranditega tegelemine
4. Sisselogimise ja kasutaja autoriseemisega kaasnevate vigadega tegelemine
4. Disain
5. Broneerimise funktsionaalsusega tegelemine
6. Meetod kategooriate/linnade otsimiseks, linna järgi otsimise funktsionaalsuse muutmine
7. Searchi funktsionaalsuse viimine back-end'i

**Andri:**
1. Refaktoorimine, komponentide paigutamine kaustadesse
2. Kuulutuste kategooriate kuvamine eraldi .json failist varasema otse vueJs'ist kuvamise asemel.
3. Disaini muudatused, piltide URL'iga kuulutusele lisamine
4. Sisseloginud kasutaja kuvamine ja vastavalt sellele kuulutuste muutmine/kustutamine. Igal kuulutusel owner.
5. Disain
6. Broneeringute kustutamine
7. Rating oma entity kasutamine

**Reimo:**
1. Testide refaktoorimine
2. Uute service'ite loomine ja kasutamine
3. Broneeringu hinna arvutamine vastavalt broneeringu pikkusele
4. Bookingule lisatud customer, kelle nimele broneering on tehtud
5. Disain
6. Oma kuulutuste lehekülg

**Probleemid:**
1. Pildi lisamine hetkel ainult URL kaudu. Ei ole saanud hakkama pildi otse andmebaasi lisamisega. Hetkel igal kuulutusel ainult üks pilt.
2. Rakenduse käivitamisel admini otse andmebaasi lisamine.
3. Bookingus poolik lahendus kuupäevade järgi broneerimisel (hetkel võimalik samal kuupäeval broneerida)
4. Frontend (https://s3.amazonaws.com/eventspace2/index.html) ja backend (http://3.87.228.148:8080) ei suhtle omavahel (tõenäoliselt puudub SSL serftifikaat)