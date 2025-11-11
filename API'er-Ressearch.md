# API'er Ressearch

Når vi skal hente data fra de forskellige API'er kan vi bruge den samme struktur som i storefront - Med try/catch.

## Kantine API (XML)
Selvom kantine API'en bliver åbnet som "XML", så kan vi faktisk stadig gøre det på samme måde, fordi "type=json". Så vi får rent faktisk noget json data ud via. det, så vi nemt kan bruge det. Hvis der havde stået "type=xml" så skal vi lave det på en anden måde. Med XML skal vi til at bruge en JavaScript function der hedder "DOMParser()", som gør at vi kan "navigere" i dataen.

Vi kan altid snakke sammen om, hvad for en metode vi vil bruge til kantine API'en