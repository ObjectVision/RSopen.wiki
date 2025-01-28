Om diverse indicatoren te kunnen berekenen is er een landsdekkende landgebruikskaart nodig. Echter, het resultaat van de stedelijke sectoren is geen landgebruik maar woningen, banen, etc. Om dit vervolgens te kunnen vertalen is de methode van [Claassens, Koomen & Rijken, 2023](https://hdl.handle.net/1871.1/4c610809-d295-446a-8627-1b257acad3dd) gebruikt om de dominante klasse te bepalen. Echter voor landbouw en natuur gronden is een andere methode ontwikkeld voor deze toepassing.

#### Basisjaar

gg_basis := MakeDefined(gg_basis1, LU_ModelType/v/overig_totaal)
gg_basis1 := IsNull(gg_basis0) && gg_CBS == CBSKlasse/v/overige_agrarisch_gebruik ? LU_ModelType/v/landbouw_gg_vee : gg_basis0;
gg_basis0 := MakeDefined(gg_CBS_MT, gg_Landbouw);
gg_landbouw := MakeDefined(gg_Landbouw_Voedergewas, gg_Landbouw_LGN);


- Voedergewassen, ingedeeld in zes categorieen. Geproduceerd door het LEI op basis van BRP en landbouwtellingen van 2014. 
- [Landelijk Grondgebruiksbestand Nederland (LGN)](https://lgn.nl/over-lgn), ingedeeld in 51 klassen. Geproduceerd door Wageningen Enviromental Research.


| Voedergewassen |
| - | 
| Extensief |
| Niet-melkvee grasland |
| Intensief |
| Standaard |
| Andere boerderijen |
| Geen data |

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


