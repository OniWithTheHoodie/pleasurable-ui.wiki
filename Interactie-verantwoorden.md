## Ratings

Wat is de bedoeling van deze ratings ?

**Het posten van Data naar de database is het de bedoeling dat je een huis kunt beoordelen van 1-5.**

* Je moet kunnen hoveren over de sterren
* klikken op de sterren zodat je ziet welke ster is gedrukt
* Pleasurable effect waar de ratings groter wordt naast het hover
* Na het klikken van de sterren wordt de beoordeling verstuurd naar Directus.

**Is Het duidelijk ?**

Het is duidelijk wat er moet gebeuren maar qua interactie is het niet duidelijk.
Er spelen wat bugs

* Je kunt hoveren
* Als je over de sterren hoverd worden de steren achteraan niet mee gehoverd
* Als een ster geselecteerd is blijft de hover niet staan op de beoordeelde ster
* focus scaling met een kleine pleasurable feel waar de ster groter wordt is te zien
* Posten van de rating werkt

Het is al in al niet helemaal duidelijk qua visuele interactie

**Geselecteerde ster**

![image](https://github.com/OniWithTheHoodie/pleasurable-ui/assets/144009897/09041eee-d1e0-49e9-8501-55ce0111ae32)

**Opgeslagen in de database**

![image](https://github.com/OniWithTheHoodie/pleasurable-ui/assets/144009897/21d65fb6-c158-4bbd-8bb9-99d9869ed5a3)

# Loading & succes state 

Ik heb hiervoor een button gemaakt met loader en succes state voor de ratings van de score pagina van Yu Jing. Als er beoordeeld wordt op de ratings van Yu jing dan krijg je de loading en succes state.

Het is duidelijk wat er moet gebeuren.

* de sterren hoveren mee
* Je kunt zien welke is geselecteerd 
* Met de button verstuur je alle gecategoriseerde ratings
* Je krijgt een loading state
* Een Succes state

**Button om ratings op te slaan**

![image](https://github.com/OniWithTheHoodie/pleasurable-ui/assets/144009897/28b0410c-7638-429b-a967-26804c065451)

**Geselecteerde sterren **

![image](https://github.com/OniWithTheHoodie/pleasurable-ui/assets/144009897/e6fbae48-a3f9-4d7c-a4b4-c846a5a7181a)

**Loading state**

Gebeurd als er een ster is geselecteerd krijg je een draai animatie voor de gebruiker om te laten zien dat er wat gebeurd met de post.

![image](https://github.com/OniWithTheHoodie/pleasurable-ui/assets/144009897/d2f04f2e-bbd9-41ec-b01e-82aa32fb0ac9)

**Succes state**

Nadat de ratings verzonden is krijg je een check dat het verzonden is na de post goed voor de gebruiker om te weten dat het succesvol verlopen is.

![image](https://github.com/OniWithTheHoodie/pleasurable-ui/assets/144009897/1bbac1f5-c7e0-4865-b1a4-7c9802135d3e)

**Opgeslagen in de datebase**

De ingevoerde rating wordt opgeslagen in Directus nadat het verzonden is

![image](https://github.com/OniWithTheHoodie/pleasurable-ui/assets/144009897/e79e302f-45f0-4292-abfe-81735fb7e238)
