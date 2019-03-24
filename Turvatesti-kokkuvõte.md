Oma rakenduse turvalisust testides proovisime teha SQL ja XSS injectione. Testide tulemus oli positiivne. 
# SQL injection
Kuna kasutame oma rakenduses andmebaasiga suhtlemiseks ainult JPA, siis teeb see SQL injectioni meie rakenduses võimatuks. 
# XSS injection
Kaitstud on meie rakendus ka XSS injectioni eest. Käivitada väliseid skripte ei saa, selle eest kannab hoolt Vue.js. 
# Äriloogika
Lisaks injection testile vaatasime turvalisust silmas pidades kogu rakenduse kriitilise pilguga üle. Selgus, et andmebaasis on meie kasutajate paroolid hashitud, kuid ligipääs teiste kasutajate andmetele ei ole veel piiratud. Seega kokkuvõtteks saime teada, et tegeleda tuleb meil sellega, et kasutaja andmed oleksid piiratud nii, et igaüks saaks ligipääsu ainult enda andmetele.