# Container Queries

Om te oefenen met container queries heb ik hier gebruik van gemaakt om de namaak elementen responsive te maken. Deze functionaliteit bestond niet op de originele pagina dus heb ik deze niet nagemaakt, maar met gebruik van container queries heb ik deze gemakkelijk responsive gemaakt zoals ik met media queries zou kunnen doen. Normaal zou ik elementen van grootte laten veranderen om deze echt responsive te maken maar omdat hier sprake was van een voorbeeld en experimentatie heb ik dit anders gedaan. Bij bepaalde beeldgroottes waar de elementen niet volledig meer op het scherm passen zullen nu de meest rechter elementen 1 voor 1 verdwijnen.

![image](https://user-images.githubusercontent.com/45001009/204759932-0a331b8c-a5c9-4819-8497-fab0cadce2b9.png)

Om gebruik te maken van de container queries moest ik eerst een container aanmaken op een bestaand element. Mijn HTML structuur zorgde ervoor dat deze elementen al bestonden en dus heb ik `container-type: inline-size;` en `container-name: name;` gebruikt om deze te veranderen naar een container. Vervolgens heb ik deze aangesproken met `@container container-name (max-width: max-width){}` Hier heb ik vervolgens de veranderingen gemaakt zoals ik dit ook zou doen bij een media query.

![image](https://user-images.githubusercontent.com/45001009/204760747-d82ab2c3-584f-4823-a78b-5326a252f745.png)
