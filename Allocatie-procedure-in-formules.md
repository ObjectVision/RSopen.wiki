Zichtjaar > Sequenties > SectorAllocRegio > Iters > Subsector

Iteraties
Sequenties
y = year (i.e. Zichtjaren)
s = sequentie
r = AllocRegio (e.g. NVM, COROP, Provincie, NL)
i = land unit index: 1...n (i.e. cell)
j = subsector index: 1...k

- $S_{ij}$ = Suitability of land unit i for subsector j (e.g. potentiele winst van subsector gegeven poentiele dichtheid)
- $D_{ij}$ = Number of objects of subsector j that can be allocated in land unit i (i.e. PotentieleStateNaAllocatie)
- $C_{jr}$ = Claim for subsector j in region r
- $E_{ij}$ = Current number of objects of subsector j in land unit i
- $X_{ij}$ = Allocatie resultaat (tussen 0 en 1, in praktijk 0 of 1)

for each i: max $\sum_{1...k}^j S_{ij} \cdot X_{ij}$  s.t. 
- land unit: $\sum_{0...k}^j X_{ij} = 1$

for each j: max $\sum_{1...n}^i S_{ij} \cdot X_{ij}$  s.t. 
- claim: for each r: $\sum i \in r: X_{ij} \cdot D_{ij} + X_{i_0} \cdot E_{ij} = C_{jr}$

- zaaglijn: X_ij alleen toegewezen als S_ij boven toegewezen grens waarde van S_ij obv C_jr

Er is een greedy heuristiek geimplementeerd om zodanige X_{ij} te vinden, waarbij in iteraties de meest profijtelijke allocatie per land unit i wordt gevonden (i.e. combinatie van subsector j en bijbehorende dichtheid).

Ter referentie, in discrete allocatie:
for each j: max SUM i:= 1...n S_{ij}  \cdot X_{ij}  s.t. zelfde condities als hierboven.

Aannames:
- elke land unit heeft een aparte ontwikkelaar (eigenaar) die een onafhankelijke keuze maakt.



voor elke land unit is de eigenaar voornemens dit te verkopen aan kopersgroepen (subsectoren), zijn investeringskeuze is afhankelijk van de maximale haalbare winst en wat hij dus nog kan verkopen.



