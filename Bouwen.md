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

 Ik heb nu alle kleuren geplaatst in de root. Zo zijn de kleuren makkelijk aanpasbaar.

![kleuren_code conveties](https://github.com/latoyaln/look-and-feel-custom-properties/assets/76912011/08473ca0-2bf3-44e3-aa7b-45b57b89ee1c)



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