Zichtjaar > Sequenties > SectorAllocRegio > Iters > Subsector

Iteraties
Sequenties
y = year (i.e. Zichtjaren)
s = sequentie
r = AllocRegio (e.g. NVM, COROP, Provincie, NL)
i = land unit index: 1...n (i.e. cell)
j = subsector index: 1...k

- $S_{ij}$ = Suitability of land unit i for subsector j
- $D_{ij}$ = Number of objects of subsector j that can be allocated in land unit i (i.e. PotentieleStateNaAllocatie)
- $C_{jr}$ = Claim for subsector j in region r
- $E_{ij}$ = Current number of objects of subsector j in land unit i
- $X_{ij}$ = Allocatie resultaat (tussen 0 en 1, in praktijk 0 of 1)

for each i: max SUM j:= 1...n S_{ij}  \cdot X_{ij}  s.t. 
- claim: for_each j: for each r: SUM i in r: X_ij \cdot D_{ij} + X_i0 \cdot E_{ij} = C_{jr}
- land unit: for each i:=1...n: SUM j:=0...k: X_{ij} = 1

Er is een greedy heuristiek geimplementeerd om zodanige X_{ij} te vinden, waarbij in iteraties de meest profijtelijke allocatie per land unit i wordt gevonden (i.e. combinatie van subsector j en bijbehorende dichtheid).

Ter referentie, in discrete allocatie:
for each j: max SUM i:= 1...n S_{ij}  \cdot X_{ij}  s.t. zelfde condities als hierboven.

Aannames:
- elke land unit heeft een aparte ontwikkelaar (eigenaar) die een onafhankelijke keuze maakt.



voor elke land unit is de eigenaar voornemens dit te verkopen aan kopersgroepen (subsectoren), zijn investeringskeuze is afhankelijk van de maximale haalbare winst en wat hij dus nog kan verkopen.



