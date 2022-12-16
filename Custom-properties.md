Ik heb ervoor gekozen om custom properties toe te passen op de Living Styleguide van de OBA op de typografie pagina. Omdat ik de typografie opdracht samen met Amber heb gemaakt, had zij op het begin al wat custom properties toegepast dus ik heb er nog meer toegevoegd. Eerst heb ik een variabele aangemaakt en daaraan een bijbehorende waarde aan gegeven.  De custom properties heb ik toegevoegd met de DRY methode met de kleuren en font-sizes.

```css
:root {
  --background-color: rgb(255, 255, 255);
  --title-color: #8b8b8b;
  --content-background: rgb(255, 255, 255);
  --content-text: #302B27;
  --fs-body: 1.1rem;
}

body {
  background-color: var(--content-background);
  color: var(--content-text);
  font-family: 'Avenir', Arial, Helvetica, sans-serif;
  margin: 5em;
  max-width: 60em;
  font-size: var(--fs-body);
  line-height: 2rem;
}
```

# Media queries