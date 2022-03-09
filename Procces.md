# Week zero

in de introductie week werden ons de verschillende opdracht cases voorgelegd. Mijn interesse ging direct uit naar het maken van een zen garden css pagina gebaseerd op een poster. Het leek mij interessant om in plaats van een poster een album hoes te gaan uitwerken in CSS, en dan in plaats van een restaurant menu de songteksten van het bij behorende album. Het album dat ik wil gaan is Currents van Tame Impala die er als volgt uitziet;

<img src="https://media.s-bol.com/NxEXrZq0KAq8/550x550.jpg" width=600> 



# Week 1

Ik had gelijk allerlei ideeën voor animaties en interactie dus heb ik de volgende schetsen gemaakt;

Het lastigste zou worden om de paarse stroken te laten uitwijken voor de bal, maar allereerst moest de bal mijn muis gaan volgen. dit heb ik weten te bereiken door een grid van 100! divjes te maken en per div een positie aan de bal te geven. dit was nog best lastig maar uiteindelijk was het mij gelukt. De volgende stap was om de het te laten lijken alsof de bal door de paarse stroken heen bewoog. Dit wist ik te bereiken met de volgende regel code:

```div:hover {
  opacity: 0;
  transition: 0.1s;
  box-shadow: 0px 0px 0px transparent;
}

div:nth-child(10n + 1):hover ~ div:nth-child(10n + 2) {
  transform: translateX(40%);
  transition: 0.5s;
}

div:nth-child(10n + 2):hover ~ div:nth-child(10n + 1) {
  transform: translateX(-40%);
  transition: 0.5s;
}
```

zo zeg ik per kolom dat deze moet verplaatsen als er over een andere kolom word gehoverd.

# Week 2

Nadat de paarse stroken en de bal gelukt waren ben ik samen met Sanne gaan kijken naar hoe ik de letters in 3d om de bal heen kon laten draaien, na flink tweaken lukte dit ook, Ook voegde ik interactie toe met <a> elementen om zo de verschillende songteksten weer te geven. 
daarnaast ben ik ook bezig geweest met het maken van een vinyl plaat, dit heb ik gemaakt met meerdere radial gradients en een beetje hulp van Sanne.

Ik ben verder aan de slag gegaan met de songteksten, zo heb ik randomness toegevoegd en een starwars like animatie gemaakt