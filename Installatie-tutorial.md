Met GeoDMS, de RSopen project scripts, en de geografische brondata, kun je scenario's doorrekenen met betrekking tot voornamelijk stedelijk landgebruik in Nederland in de toekomst.


# Installatie componenten

### GeoDMS software
We raden aan de recente versie [GeoDMS 15.10.2](https://github.com/ObjectVision/GeoDMS/releases/tag/v15.10.2) te gebruiken. 

Voor meer informatie over hoe je GeoDMS moet installeren een configuratie script moet inladen, kijk eens [hier](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-0%2C-Install-GeoDMS-GUI-and-setup-a-configuration).

### RSopen project scripts
Voor het clonen van de RSopen project scripts en andere configuratie bestanden, typ in een git command
```
git clone https://github.com/ObjectVision/2BURP.git
```
Of gebruik een Git browser zoals TortoiseGit en clone de repository gebruikmakend van dezelfde link.
Of download het project in een .zip vanaf [hier](https://github.com/ObjectVision/RSopen/archive/refs/heads/main.zip).

### Brondata
De benodigde geografische brondata kan vanaf [[hier]] worden gedownload. Let op: de data is vrij omvangrijk.

# Model configuratie
Er zijn vele 'knoppen' om aan te draaien in dit model. Model generieke instellingen zijn te vinden in 
Several settings are available in the `/ModelParameters`, such as the study area. The model is usually run per continent, which can be chosen in the `StudyArea_manually` parameter.  

![image](https://github.com/user-attachments/assets/fb1478cb-e39c-4d0b-bc2c-10aa06445a69)

# National projection data.
The 2BURP model can be used to disaggregate built-up area and population projections. It is set up so that projections per functional area, created in the [NetworkModel_World repo](https://github.com/ObjectVision/NetworkModel_World), are read in from a Comma Separated Values (CSV) file, which can be found in `/SourceData/Claims/Read_CSV`.

# How to run the model
1. First, choose your study area in the `ModelParameters`. If changed, reload the configuration (alt + r)
![image](https://github.com/user-attachments/assets/7c76bd4c-b8a9-4f09-82c5-da14757038fd)

2. Generate pre-processed data in `/SourceData/MakeUnlinkedData`; first run b1 and b2, then reload, generate b3, reload, generate b4 and b5, and reload.
![image](https://github.com/user-attachments/assets/a43f6b51-248b-47a3-beed-eaa7b539b3c4)

3. Now you have all the necessary files. And the actual model can be run. Make sure the `ModelParameter/Use_TempTifFiles` is set to FALSE.
![image](https://github.com/user-attachments/assets/b02c5dd7-4a98-49e2-8331-dad03ffb652a)
4. double-click `/Analysis/Future/Indicators/Prep/Generate_All` to generate all model outcome files and write them to tiff files. This will generate population, built-up, and degree of urbanisation grid files for all decades.
![image](https://github.com/user-attachments/assets/b3667a67-3c12-4ada-811d-4597485084e1)

5. When finished, if you want to analyse the different indicators, it would be efficient to set `ModelParameter/Use_TempTifFiles` to TRUE and reload. The generated TIFF files are now used instead of running the model again.
6. The `/Analysis/Future/Indicators` container can assess a range of indicators.

# Hardware requirements
- [GeoDMS 15.10.2](https://github.com/ObjectVision/GeoDMS/releases/tag/v15.10.2) and its models run on Windows 10 or later versions.
- The 2BURP model, when used to project per continent, requires at least 64GB of RAM. 
- To download and keep SourceData and store (intermediate) results, an HDD or SSD with at least 1TB free space is required.
