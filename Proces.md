# Week zero

in de introductie week werden ons de verschillende opdracht cases voorgelegd. Mijn interesse ging direct uit naar het maken van een zen garden css pagina gebaseerd op een poster. Het leek mij interessant om in plaats van een poster een album hoes te gaan uitwerken in CSS, en dan in plaats van een restaurant menu de songteksten van het bij behorende album. Het album dat ik wil gaan is Currents van Tame Impala die er als volgt uitziet;

<img src="https://media.s-bol.com/NxEXrZq0KAq8/550x550.jpg" width=600> 



# Week 1

Ik had gelijk allerlei ideeën voor animaties en interactie dus heb ik de volgende schetsen gemaakt;

<img src="https://raw.githubusercontent.com/joeriBouwman25/Currents/main/images/schets%201.png" height="600"> <img src="https://raw.githubusercontent.com/joeriBouwman25/Currents/main/images/schets%202.png" height="600">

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

Nadat de paarse stroken en de bal gelukt waren ben ik samen met Sanne gaan kijken naar hoe ik de letters in 3d om de bal heen kon laten draaien, na flink tweaken lukte dit ook, ik heb dit voor elkaar gekregen door de letters van het woord te animeren om de bal heen. elke letter heeft een andere animation delay waardoor ze op de manier op de juiste plek gepositioneerd worden. 

```
section > header:first-of-type h1 span {
  position: absolute;
  text-shadow: 0 0.0625em 0.125em #00000088;
  animation: currents 3s infinite linear;
  color: #f5b32d;
}

section > header:first-of-type h1 span:nth-of-type(1) {
  animation-delay: 0s;
}
section > header:first-of-type h1 span:nth-of-type(2) {
  animation-delay: 0.3s;
}
section > header:first-of-type h1 span:nth-of-type(3) {
  animation-delay: 0.7s;
}
section > header:first-of-type h1 span:nth-of-type(4) {
  animation-delay: 1s;
}
section > header:first-of-type h1 span:nth-of-type(5) {
  animation-delay: 1.3s;
}
section > header:first-of-type h1 span:nth-of-type(6) {
  animation-delay: 1.6s;
}
section > header:first-of-type h1 span:nth-of-type(7) {
  animation-delay: 1.9s;
}
section > header:first-of-type h1 span:nth-of-type(8) {
  animation-delay: 2.2s;
}
```

 Ook voegde ik interactie toe met <a> elementen om zo de verschillende songteksten weer te geven. 
daarnaast ben ik ook bezig geweest met het maken van een vinyl plaat, dit heb ik gemaakt met meerdere radial gradients en een beetje hulp van Sanne.

Hierna ben ik verder aan de slag gegaan met radial gradients om de bal meer op een 3d effect te laten lijken, dit is mij gelult door meerdere background images met radial gradient te gebruiken zoals te zien is in de volgende code;

```
background-image: radial-gradient(
      circle at 65% 25%,
      #f5f5f5 1%,
      #595959 10%,
      transparent 20%
    ),
     radial-gradient(
      circle at 77% 40%, 
      #f5f5f5 1%, 
      #595959 6%, 
      transparent 20%
    ),
    radial-gradient(
      ellipse at 70% 30%,
      #eeeded 10%,
      #5e5f5f 20%,
      transparent 50%
    ),
    radial-gradient(
      circle at 80% 40%, 
      #646463, 
      #000 60%, 
      #646463 88%
    )
  );
```

Tot slot ben ik verder aan de slag gegaan met de songteksten, zo heb ik randomness toegevoegd en een starwars style animatie gemaakt

# Week 3 

deze week heb ik helaas minder kunnen doen dan ik had gehoopt door onverwachte ziekte, toch heb ik wel nog wat songteksten uitgewerkt, de randomness in de eerste songtekst lijkt nu meer random, door verschillende animatie lengtes en delays toe te passen op de verschillende <p> elementen.

Ook heb ik de letters op de vinyl plaat "gespanified" waardoor ik ze om de plaat heen kon vouwen, in eerste instantie probeerde ik dit met een svg en text-path maar na wat advies ben ik toch met spans aan de slag gegaan omdat dit efficienter werkt.

Uiteindelijk heb ik nog twee songteksten bewerkt met css, ik heb hierbij gekeken naar verschillende transform types.

# bronnen

* https://css-tricks.com/how-to-map-mouse-position-in-css/

* https://css-tricks.com/radial-gradient-recipes/

* https://fontsgeek.com/fonts/Microgramma-D-Extended-Bold

* https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Backgrounds_and_Borders/Using_multiple_backgrounds

* https://css-tricks.com/the-state-of-changing-gradients-with-css-transitions-and-animations/

* https://codepen.io/shooft

* https://developer.mozilla.org/en-US/docs/Web/CSS/animation-iteration-count?retiredLocale=nl
 
* https://css-tricks.com/snippets/css/star-wars-crawl-text/

* https://codepen.io/joeribouwman25/pen/yLPGZMa?editors=1100

* https://stackoverflow.com/questions/5978239/anyway-to-have-a-label-respond-to-focus-css

* https://www.w3schools.com/cssref/pr_background-blend-mode.asp

* https://stackoverflow.com/questions/4801181/vertically-and-horizontally-centering-text-in-circle-in-css-like-iphone-notific

