Ik heb ervoor gekozen om custom properties toe te passen op de Living Styleguide van de OBA op de typografie pagina (http://oba-styleguide.student.fdnd.nl/). Omdat ik de typografie opdracht samen met Amber heb gemaakt, had zij op het begin al wat custom properties toegepast dus ik heb er nog meer toegevoegd. Eerst heb ik een variabele aangemaakt en daaraan een bijbehorende waarde aan gegeven.  De custom properties heb ik toegevoegd met de DRY methode met de kleuren en font-sizes.

```css
:root {
  --title-color: #8b8b8b;
  --content-background: rgb(255, 255, 255);
  --content-text: #302B27;
  --fs-content: 1.1rem;
  --main-heading: 2.5rem;
  --mid-heading: 2rem;
}

body {
  background-color: var(--content-background);
  color: var(--content-text);
  font-family: 'Avenir', Arial, Helvetica, sans-serif;
  margin: 5em;
  max-width: 60em;
  font-size: var(--fs-content);
  line-height: 2rem;
}

h1 {
  font-family: AvenirBlack;
  font-size: var(--main-heading);
}

h2 {
  font-family: AvenirBlack;
  font-size: var(--mid-heading);
}
```

# Media queries

```css
@media only screen and (max-width: 767px){

  body {
    --fs-content: 0.9rem;
  }

  h1 {
   --main-heading: 2rem;
 }
 
 h2 {
   --mid-heading: 1.5rem;
 }
}
```

Met behulp van custom media queries heb ik de font-size van de body en headings aangepast als de width van de browser minder dan 767px is. Dus als voorbeeld verandert de ``<h1>`` lettergrootte van 2.5rem naar 2rem.

## Structuur

```css
 /* Typografie tekst */
 @font-face {
  font-family: AvenirRoman;
  src: url(../font/Avenir-roman.ttf);
}

@font-face {
  font-family: AvenirMedium;
  src: url(../font/Avenir-medium.ttf);
}

@font-face {
  font-family: AvenirBlack;
  src: url(../font/Avenir\ -black.ttf);
}
```
Verder heb ik ook comments toegevoegd voor een betere structuur.