## browser testing
Ik heb samen met [Amir](https://github.com/amirdev98) laptop mijn website met allemaal verschillende brouwers getest. Mijn website had 3 kleine fouten die er voor zorgde dat de visuele uitstraling niet klopt. Het waren mijn buttons met een svg er in. In de browsers waar het niet werkte heb ik in de inspecter tool verschillende regels code toevoegen om de fout te vinden. Toen ik de fout fond het ik het meteen in mijn code aangepast zodat het werkt.

Ik heb mijn website's gecontroleerd met de volgende browsers:
* chome
* safari
* firefox
* arc
* orion
* brave

### firefox
In firefox moet ik `aspect-ratio: 1;` toevoegen op de knop om het te laten zien. `aspect-ratio: 1;` zorgt er voor dat de hoogte het zelfde is als de breedte en andersom. Op deze manier kan je mooie vierkanten krijgen of andere vormen zoals telefoon: 16/9.

<img width="49%" alt="image" src="https://user-images.githubusercontent.com/112861160/229113352-434b6d97-c955-405f-9a19-5fed906d9ae9.png">
<img width="49%" alt="image" src="https://user-images.githubusercontent.com/112861160/229113471-25a5ff54-bc98-4468-a019-76a99d9e0116.png">

### safari
In safari waren mijn rondjes van verwijder menu breder. Dit heb ik aangepast door `width: fit-content`. Dit zorgt er wel voor dat aspect ratio geen efect heeft omdat nu hoogte en breedte vaste waardes zijn.

<img width="49%" alt="image" src="https://user-images.githubusercontent.com/112861160/229114820-b0fd4923-9478-44d2-8ded-4f5737c10dc1.png">
<img width="49%" alt="image" src="https://user-images.githubusercontent.com/112861160/229114883-cdf89ed7-032c-47db-8bf1-0cb739e4b5a1.png">

### ouder aparaat
ik heb mijn website op een ouder apparaat willen testen, maar ik kon het niet open omdat het cyclis niet ondersteunde. Ik heb wel een vorige repo van het staties web bekeken. Deze was niet goed omdat helemaal niet werkte, zelfs functies die ondersteund zouden moeten wezen voor de versie van het apparaat. Dit is iets dat ik bij de volgende sprint beter/meer wil gaan doen.
