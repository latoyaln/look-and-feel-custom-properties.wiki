## Task
Ik ben aan de slag gegaan met deze deeltaak en ik heb custom properties toegepast.

## Tools

Ik heb voornamelijk properties toegepast in CSS maar ik heb ook mijn HTMl aangepast

## Code

Ik ben eerst aan de slag gegaan met de kleuren. Normaal voeg ik de kleur toe per element. Zoals bijvoorbeeld hier:

```
h3 { 
    font-size: 1em;
    color: #000;
    }
```

![kleuren_code conveties](https://github.com/latoyaln/look-and-feel-custom-properties/assets/76912011/08473ca0-2bf3-44e3-aa7b-45b57b89ee1c)

 Ik heb nu alle kleuren geplaatst in de root. Zo zijn de kleuren makkelijk aanpasbaar.
```
  :root {
    /*kleuren*/
    --primary-text-color: #388087;
    --primary-text-dark: #000;
    --background-light: #fff;
    --accent-color-light:#f6f6f2;
    --labels-color: #c2edce;
   }
```

```
  .sidebar a {
    text-decoration: none; 
    color: var(--background-light); 
  }
```

Omdat mijn project eerst was opgebouwd volgens de methode die ik eerst gebruikte ben ik door mijn gehele project gegaan om alles te veranderen. 

Na de kleuren ben ik aan de slag gegaan met de fonts een fallback te geven. Dit omdat niet elke laptop en/ of computer dezelfde fonts heeft. Als je geen fallback geeft wordt er een standaard font geladen waardoor de website er in 1 keer anders uit ziet. Ik heb dit daarom toegevoegd in de root.

```
 :root {
    /*fonts*/
    --font-primary: Helvetica, Arial, sans-serif;
    --font-secondary:'Space Grotesk', Helvetica, Arial, sans-serif;
  }
```
