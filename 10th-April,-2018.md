@Everybody
Vi alle overfladisk gennemgået koden og bestemt navne til de vigtigste klasser: fx blev MapObject navngivet til OSMElement. Vi diskutterede og ændrede også strukturen i systemet. Vi besluttede os bl.a. for at lave en Utility package med klasser der bliver brugt igennem systemet (fx Rect klassen). Vi har også snakket hvilke opgaver gruppemedlemmerne skal lave på kort sigt til næste release.

@emil
@magnus
@simon
@mathias

Møde med Tobias:
- Ift. at tegne hurtigt se på buffered image. Skulle fungere rigtigt hurtigt.
- Se på xmx og xms for at ændre min og max RAM. Undersøg java ram i google.
- Algoritme kun fra bogen
- Lige gyldigt om vi bruger bibliotek eller lang arrayliste til address parsing.
- Lad være lig med ift. float værdier. Double / ram float.

Idag tog vi også en betydningsfuld beslutning:
- I dag har vi valgt at tage udgangspunkt i hand-in fire fra Martin i stedet for at gå videre med både simple framework xml parser til at læse objekter fra xml af og java fx til at tegne kortet med. Det haft vi gjort på følgende beslutningsgrundlag:
  - Vi kan stadigvæk ikke tegne kortet korrekt med javafx: coastlines fungerer ikke optimalt (nogle øer tegnes ikke, nogle stedet opstår der artifakter osv.)
  - Vi kan ikke panne og zoome optimalt: når man panner og zoomer 'hakker' det.
  - Vi skal til at bruge tid på nogle af de fundamentale datastrukturer i projektet, nemlig Dijkstra/A*, samt Tries hvis tiden tillader det (KD træ har vi på plads).
  - For at kunne bruge Martins stitching metode til coastlines kan vi desværre ikke benytte simple framework xml parser. (En god effektivisering ift. dette er at SAX parseren parser danmark på 2 minutter versus 6 minutter for simple framework).

Vi kommer til at tabe på følgende: simple framework tillod simpel kode, 60 fps til tegningen af kort og noget af vores modelleringsarbejde.

Alt i alt har vi ikke meget tid tilbage hvis vi også skal implementerer den anden store vigtige del af projektet: nemlig kortplanlægning. Og vi vurderer det ikke vi tage lang tid at inkorpere koden fra hand in 4 i vores eksisterende arbejde.