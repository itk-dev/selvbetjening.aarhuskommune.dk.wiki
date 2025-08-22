I forbindelse med opgraderingen til [MeMo 1.2](https://digitaliser.dk/digital-post/vejledninger/memo) kræves at alle
actions i MeMo bruger absolutte `https`-url'er, dvs. de skal starte med `https://…`. Derudover er der kommet nye regler for hvilke tegn der må bruges i filnavne.

## Hvad skal testes?

Se [Test af digital post](Test-af-digital-post) for detaljer om test af digital post.

### Filnavne

Der er kommet [nye regler for hvilke tegn der må bruges i
filnavne](https://digitaliser.dk/digital-post/nyhedsarkiv/2024/nov/oeget-validering-i-digital-post). Hvis man i
“Attachment PDF”-elementets filnavn bruger tegn _der ikke er gyldige_, fx `<`, så erstattes de automatisk af `-`.

1. Test at digital post afsendes og kommer frem selvom man bruger ugyldige tegn i “Filnavn“-feltet (fx `hat<og>briller.pdf`).

### Url'er i actions i Digital post-handler

1. Test at man får en fejlbesked hvis indsætter en url der _ikke_ bruger `https`, fx `http://eksempel.dk`, som
   actions-url i Digital post-handleren.
    1. Opret en formular med digital post-handler og tilføj en action. Test med både `https` og ikke-`https` i
       action-url'er.
    2. Tjek at digital post afsendes og modtages som forventet når formularen udfyldes og indsendes (`1705880000` og
       `2611740000` kan bruges som modtager-cpr-numre).
3. Hvis man bruger et token (`[…]`) som action-url eller del af url'en, fx `[site:url]/my-page`, skal man sikre sig at
   den endelige url der genereres når alle tokens erstattes med faktiske værdier også starter med `https://`.
    1. Test at der gives en advarsel om at man skal sikre dette når man gemmer actions der bruger tokens i url'en.
       **Bemærk** at det er ikke muligt at se den endelige url før digital post afsendes efter at en formular er udfyldt
       og indsendt
    2. Opret en formular med digital post-handler og tilføj en action hvis url indeholder et eller flere tokens der
       _ikke resulterer_ i en `https`-url. Udfyld formularen og tjek at der efter (forsøg på) afsendelse af digital post
       ses en fejlbesked i loggen a la “URL … for action … must use the https scheme”
    3. Opret en formular med digital post-handler og tilføj en action hvis url indeholder et eller flere tokens der
       resulterer i en `https`-url. Udfyld formularen og tjek at digital post afsendes (og når frem til modtageren)
