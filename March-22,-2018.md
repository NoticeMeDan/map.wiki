I dag lavede vi vores første pull reqeust og mergede to branches.

Dagens arbejde:
@Simon 
- Tegne paths korrekt i JavaFX graphics. Giver forsat nogle problemer.  

@Elias 
- Indlæse data fra en zipped OSM fil (udover blot at læse den rå XML fil)  

@Magnus  
- Integrering af nye tegne metode (optimering af måden der tegnes og navigeres i kort på)
- Refaktoreret kode (især navngivet variabelnavne).  

@Emil 
- Undersøgt muligheden for håndkode GUI i fxml. Konkluderede at dette ville være ambitiøst og at det ville være langt nemmere at definere brugergrænsefladen i Scene Builder (og evt. ændre i den generede kode i stedet.)
- Lavet skitser/wireframes af brugergrænsefladen og designet interaktionsmønster med kort.  


@Elias arbejder fortsat på at optimere XML-Parser  
@Emil er gået i gang med overordnet GUI wireframing  
@Magnus arbejde på at tegne kort  
@Simon arbejde på at bygge OSM objekter fra XML POJO's  

@Simon, @Magnus, @Emil på ITU igen lørdag.

Diskussion: abstrahere metode med mange parametre (som strider imod princippet fra Clean Code.) men så kort kode vs. at opdele metoderne så det fylder flere linjers kode og måske er mindre vedligholdelsesvenligt men måske også mindre forståeligt?