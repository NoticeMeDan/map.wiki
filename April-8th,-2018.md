@emilbartholdy
- Fik implementeret range search i Forest klassen (som holder på alle kdtræerne) med mulighed for at angive zoom niveau som parameter. Et zoom niveau svarer til et KD træ. Zoom niveauet 0 svarer til det KD træ med de største MapObjekter som fx moterveje, større parker osv. mens zoom niveau N svarer til det KD træ med det mindste detaljeniveau (fx bygninger og andet).
- Lavet unittests ift. range search i Forest klassen. Disse har tilstrækkeligt verificeret at Forest klassens range search fungerer som det skal.

@Magnus
- Arbejdet på zoom og panning hele dagen.
- Arbejdet videre på at få det til at søge i kd-træet og tegne derefter (det virker nu).
- Fik fikset panning lagging bug, men der er stadig noget små bugs når man trækker rundt på kortet.
- Har testet en masse forskellige zoom-metoder af.

@Simon
- Har siddet med coastline stitcher hele dagen.
Fik oprettet UnitTest klasse og fik udarbejdet en metode som kunne stitche nogenlunde korrekt.
Der er stadig problemer med metoden, men det kigger jeg tilbage på, på tirsdag.


@Mathias
- Læst op på RadixTree implementering og AddressParseren. Kigget på Drag funktion og Zoom funktion til kortet

Overvejelser:
- Range search er ikke færdig: På nuværende tidspunkt vil range search tage udgangspunkt i gennemsnitspunktet for et objekt. Dette kan dog have visse problemer med lange objekter såsom veje. Hvis det søgeareal som man befinder sig inden for ikke indeholder et elements gennemsnitspunkt vil denne ikke blive returneret også selvom andre dele af elementet befinder sig inden for søgearealet. 
  - En mulig løsning vi skal implementere er en range search som laver flere søgninger i KDtræerne med et søgeareal som bliver mindre og mindre som man når det egentligt efterspurgte areal. For hver søgning skal man så spørge om det enkelte map objects boundingbox stadigvæk er inden for søgearealet og hvis det er det så skal objektet beholdes.

Release notes for Release #2:
- Implementere KDTree og Forest klasse som har ansvaret for at holde på al data, som skal tegnes. Muliggøre søgning i en 'skov' af kd-træer.
- Gjort muligt at tegne selektiv data i map canvas ved at søge i forest af kd-træ ud fra view portens position på kortet.
- Udvidet MapObjekt klassen til at holde en rækker informationer der er nødvendigt for opstilling af det givne objekt i et kd-træ og for at tegne objektet senere hen i canvas.
- Til dels implementeret coastlines (fungerer fx på Bornholm) men stadigvæk problemer med flere øer.