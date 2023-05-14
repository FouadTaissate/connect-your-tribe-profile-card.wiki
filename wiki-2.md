# Analyseren
Voordat ik mag beginnen met het herontwerpen van mijn visitekaartje moet ik eerst mijn gegevens aanvullen in de WHOIS API voordat ik ga bepalen hoe ik te werk ga. Het doel van dit project is het opnieuw ontwerpen en ontwikkelen van mijn visitekaartje.
![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/f8a37fff-482c-4947-bcf8-578906beff08)


# Ontwerpen

Ik ben begonnen met bedenken hoe ik mijn oude visitekaartje kon verbeteren en besloot meteen de kleuren te veranderen die er eerst waren.
Ik besloot de kleuren #5e001f en #00e1d9 te gebruiken omdat ik die kleuren mooi vond.

Daarna heb ik een breakdownschets gemaakt: (de zwarte kleur is waar gegevens uit de api op de visitekaartje komen)
![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/e04465d2-c0b7-4400-ae3c-07ee7a344acb)

# Bouwen
Ik gebruik in mijn code EJS syntax en hiermee kan ik de data uit de API inladen en de partials mee geven in mijn ejs:
![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/f5ad8cad-f3c7-43ce-b3d6-439c9588b6d3)

De code binnen de rode rechthoeken zijn EJS syntax en door middel van de syntax pak ik gegevens uit de API en komen ze hier te staan:

![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/4c7b4f52-6439-4977-847f-52bdb7dde653)

Met de volgende code laad ik partials in. Partials zijn stukken code in een apart bestand waarvan je heel zeker weet dat ze vaker terug komen en hoef je dus niet meerdere keren al je code in de head copy pasten en in meerdere bestanden plakken. Wanneer code in een partial staat hoef je hem enkel alleen aan te roepen en de code is al gelinkt aan het bestand waar je hem hebt aangeroepen.
![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/5ed836a9-107b-4c57-b4ed-9124bcfd4c6a)
![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/4335f336-93c5-4217-abbc-21bdc6b11c15)

Ik heb CSS properties toegepast aan mijn code voor de code die ik vaker gebruik. De custom properties zijn ongeveer hetzelfde als partials. Je schrijft een stukje code en zet deze in een variabele, en vervolgens kan je hem zo vaak aanroepen als je maar wil. Zo houd je ook je code wat beter leesbaar voor de personen die straks naar je code gaat kijken en misschien wat feedback terugkrijgen.
![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/a3972209-11f1-435e-adbe-9cd0616d70cb)
![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/73686e72-1bef-4756-a75e-30de62766e16)
![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/fda49a7a-eb96-4093-8448-ede9e4d3ed0f)

Hier heb ik mijn enige kleur die ik vaker gebruik in een variabele gestopt en roep ik het op.

Om mijn code te verbinden met de server heb ik de volgende code geschreven:
![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/9ff2855d-9d28-436b-95b0-db0db98813c0)

Hier staat ook dat ik de /views map waar mijn EJS bestanden in staan heb doorgegeven en ook dat het de public map moet gebruiken voor statische resources.
![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/54e2d543-475f-4d40-a662-1954e71affce)

Ik heb hier vervolgens een route gemaakt naar '/' en die zoekt dan de index.ejs bestand in de map /views doordat ik EJS ingesteld heb als template engine. Als deze route dus wordt opgeroepen dan moet de index gerendert worden en bij het renderen moet de data van de api meegegeven worden. 

# Integreren
Voor het integreren van het project heb ik gebruik gemaakt van github desktop en de cyclic app. Dankzij de cyclic app heb ik mijn site live kunnen zetten en is deze te vinden via deze link: [https://difficult-elk-garment.cyclic.app/](https://difficult-elk-garment.cyclic.app/).

# Testen
Voor het testen van mijn visitekaartje heb ik een lighthouse test gedaan en html validator gebruikt:
![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/16d80238-7fc7-47da-a4f3-0ca338b3d18d)

Ik heb zo te zien geen alt op mijn img wat dus de site minder toegankelijk maakt en een te lage contrast ratio op mijn knop wat het lezen moeilijker maakt.
![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/f43301ee-c835-4a50-827a-7093d00a65e8)

Bij de html validator krijg ik als enige error dat er geen alt attribuut zit en voor de rest alleen maar info of warnings over me website.
![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/36ebb3ef-d1a9-4e7c-aed4-c41a9d925106)
![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/fdee6964-1024-4666-84b0-6b9b6a946381)

