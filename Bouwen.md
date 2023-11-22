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

![kleuren](https://github.com/latoyaln/look-and-feel-custom-properties/assets/76912011/24d4462b-95c6-4c5e-9951-b2765de22df1)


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