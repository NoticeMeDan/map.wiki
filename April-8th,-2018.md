@emilbartholdy
- Fik implementeret range search i Forest klassen (som holder på alle kdtræerne) med mulighed for at angive zoom niveau som parameter. Et zoom niveau svarer til et KD træ. Zoom niveauet 0 svarer til det KD træ med de største MapObjekter som fx moterveje, større parker osv. mens zoom niveau N svarer til det KD træ med det mindste detaljeniveau (fx bygninger og andet).
- Lavet unittests ift. range search i Forest klassen. Disse har tilstrækkeligt verificeret at Forest klassens range search fungerer som det skal.

@Magnus
@Simon
@Mathias

Overvejelser:
- Range search er ikke færdig: På nuværende tidspunkt vil range search tage udgangspunkt i gennemsnitspunktet for et objekt. Dette kan dog have visse problemer med lange objekter såsom veje. Hvis det søgeareal som man befinder sig inden for ikke indeholder et elements gennemsnitspunkt vil denne ikke blive returneret også selvom andre dele af elementet befinder sig inden for søgearealet. 
  - En mulig løsning vi skal implementere er en range search som laver flere søgninger i KDtræerne med et søgeareal som bliver mindre og mindre som man når det egentligt efterspurgte areal. For hver søgning skal man så spørge om det enkelte map objects boundingbox stadigvæk er inden for søgearealet og hvis det er det så skal objektet beholdes.