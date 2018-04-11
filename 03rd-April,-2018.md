I dag har vi lavet/diskutteret følgende:

- Diskutteret hvordan vi skulle prøve at håndtere coastlines: det er stadigvæk et problem vi kæmper med, men vi nedprioriterer det problem lige nu og fokuserer på at få koblet kd-træerne til kortet.
- Fundet ud af at vi nok skal have flere KD træer til forskellige zoom-niveauer i kortet. Så når man fx er zoomet helt ud, så er det kun et KD træ der er 'aktivt' og som man bevæger sig ned af træet så bliver flere KD-træer aktive.
- Snakket om problematikken ved blot at holde et gennemsnitpunkt som repræsenterer et OSMElement i kortet (fx vil en meget lang motorvej ikke vises inden for viewport). Løsninger: 1) Opdele det 'lange' objekt til flere objekter og putte disse flere steder i kd-træet. 2) Lave forskellige query rektangel størrelser for hvert kd-træ.
- Vi skal lave vores egen trie til addressparsing! Vi skal ikke hænge os alt for meget på biblioteker.

@Emil
- Fik lavet flere unit tests til KD tree klassen.