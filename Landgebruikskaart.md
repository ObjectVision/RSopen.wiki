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

Vertaal tabel LGN naar Modeltypen
| LGN-klasse | ModelType |
| - | - |
| agrarisch gras |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

