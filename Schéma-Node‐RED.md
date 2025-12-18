<img width="500" height="500" alt="diagrammeDescriptif" src="https://github.com/user-attachments/assets/b1b042ae-4321-42cb-9ddd-4125cb6d532f" />
Le schéma **Node-RED** présenté montre l’ensemble du traitement des données provenant des différents capteurs connectés à l’**Arduino**.  

Le **nœud central "Process All"** reçoit toutes les données brutes et les distribue vers plusieurs nœuds spécifiques pour le traitement et l’affichage :  
- signal **ECG**,  
- valeurs **infrarouges et rouges**,  
- **position du corps**,  
- niveau de **stress (GSR)**,  
- et **alertes**.  

L’utilisation d’un seul nœud pour centraliser le traitement permet de **simplifier la lecture et le débogage du flux**, car toutes les données sont consolidées avant d’être envoyées vers les **templates** et les actions **MQTT**.  

Cependant, pour une meilleure **modularité et flexibilité**, il serait également possible d’utiliser plusieurs nœuds de fonction distincts pour chaque capteur et type de données, en utilisant le format **JSON** pour transmettre facilement les informations structurées entre les nœuds.  

Cette approche rend le flux plus clair et facilite l’**extension** ou la **modification** des traitements ultérieurs.
