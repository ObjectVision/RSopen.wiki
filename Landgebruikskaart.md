Terug naar [[Landbouw methode]]

------

Om diverse indicatoren te kunnen berekenen is er een landsdekkende landgebruikskaart nodig. Echter, het resultaat van de stedelijke sectoren is geen landgebruik maar woningen, banen, etc. Om dit vervolgens te kunnen vertalen is de methode van [Claassens, Koomen & Rijken (2023)](https://hdl.handle.net/1871.1/4c610809-d295-446a-8627-1b257acad3dd) gebruikt om de dominante klasse te bepalen. Echter voor landbouw en natuur gronden is een andere methode ontwikkeld voor deze toepassing.

**Gebruikte databronnen:**
- Voedergewassen, ingedeeld in zes categorieen (zie tabel onderaan). Geproduceerd door het LEI op basis van BRP en landbouwtellingen van 2014. 
- [Landelijk Grondgebruiksbestand Nederland (LGN)](https://lgn.nl/over-lgn), ingedeeld in 51 klassen. Geproduceerd door Wageningen Enviromental Research.
- [Bestand Bodemgebruik (BBG)](https://www.cbs.nl/nl-nl/dossier/nederland-regionaal/geografische-data/bestand-bodemgebruik), ingedeeld in 39 klassen. Geproduceerd door het CBS, versie 2017.

### Basisjaar
Om de landgebruikskaart te maken in het basisjaar wordt voor het landelijk gebied eerst de voedergewassenkaart als basis genomen. Waar deze kaart geen data heeft, wordt deze aangevuld met LGN (zie vertaaltabel onderaan). Dit noemen we _gg landbouw_. Vervolgens wordt de BBG-kaart vertaald naar Modeltypen: 'wonen', 'werken', 'infrastructuur', 'verblijfsrecreatie', 'natuur' en 'water'. Alle klassen die niet logisch daar op aansluiten krijgen de categorie 'Overig'. De BBG-klasse 'overig agragrisch gebruik' laten we ongedefinieerd. Deze kaart noemen we _gg CBS_, en deze wordt aangevuld met de eerder gemaakte _gg landbouw_-kaart waar de _gg CBS_ geen data heeft. Vervolgens wordt waar deze kaart geen data heeft en in het BBG de klasse 'overig agragrisch gebruik' is de klasse 'landbouw_gg_vee' toegekend. Als laatste worden aan de dan nog niet gedefinieerde locaties de klasse 'overig_totaal' toegekend. 

![image](https://github.com/user-attachments/assets/c094aa2e-768b-4755-917b-6570890ef503)

### Zichtjaar
Voor de stedelijke sectoren wordt de methode van [Claassens, Koomen & Rijken (2023)](https://hdl.handle.net/1871.1/4c610809-d295-446a-8627-1b257acad3dd) gebruikt om dominantie per cel te bepalen. Hierna wordt voor het landelijk gebied alleen de cellen vervangen met het allocatie resultaat als daar is gealloceerd. Alle cellen die dan nog niet zijn ingevuld krijgen de waarden uit het basisjaar. 

### Vertaaltabellen

_Vertaal tabel Voedergewassen naar Modeltypen._
| Voedergewassen | ModelType |
| - | - | 
| Extensief | Landbouw_gg_vee_extensief |
| Niet-melkvee grasland |  - |
| Intensief | Landbouw_gg_vee_intensief |
| Standaard | Landbouw_gg_vee |
| Andere boerderijen | - |
| Geen data | - |

_Vertaal tabel LGN naar Modeltypen. Alleen gebruikte klassen zijn getoond._
| LGN-klasse | ModelType |
| - | - |
| agrarisch gras | Landbouw_gg_vee_extensief |
| maïs | Landbouw_gg_vee_extensief |
| aardappelen | Landbouw_akkerbouw |
| bieten | Landbouw_akkerbouw |
| granen | Landbouw_akkerbouw |
| boomgaarden | Landbouw_boomgaard |
| loofbos | Natuur_Totaal |
| naaldbos | Natuur_Totaal |
| bos in secundair bebouwd gebied | Natuur_Totaal |
| kwelders | Natuur_Totaal |
| open zand in kustgebied | Natuur_Totaal |
| duinen met lage vegetatie | Natuur_Totaal |
| duinen met hoge vegetatie | Natuur_Totaal |
| duinheide | Natuur_Totaal |
| open stuifzand en/of rivierzand | Natuur_Totaal |
| heide | Natuur_Totaal |
| matig vergraste heide | Natuur_Totaal |
| sterk vergraste heide | Natuur_Totaal |
| hoogveen | Natuur_Totaal |
| bos in hoogveengebied | Natuur_Totaal |
| overige moeras vegetatie | Natuur_Totaal |
| rietvegetatie | Landbouw_rietteelt|
| bos in moerasgebied | Landbouw_moerasbomen |
| natuurlijk beheerde agrarische graslanden | Landbouw_gg_vee_extensief |
| gras in het kustgebied |Natuur_Totaal |
| struikvegetatie in hoogveengebied (laag) | Natuur_Totaal |
| struikvegetatie in moerasgebied (laag) | Natuur_Totaal |
| overige struikvegetatie (laag) | Natuur_Totaal |
| struikvegetatie in hoogveengebied (hoog) | Natuur_Totaal |
| struikvegetatie in moerasgebied (hoog) | Natuur_Totaal |
| overige struikvegetatie (hoog) | Natuur_Totaal|

