## Projet Home Trainer

Le montage développé (**capteurs ECG, oxymètre, MPU6050, GSR, buzzer**) peut s’intégrer au projet global **Home Trainer** pour suivre en temps réel les paramètres physiologiques et la posture de l’utilisateur pendant l’entraînement.  

Les données peuvent être envoyées à un **dashboard central** pour analyser les performances, détecter la fatigue, le stress ou une mauvaise posture.  

Pour une intégration complète, le système devra être adapté pour :  
- s’interfacer avec le module principal du Home Trainer,  
- synchroniser les mesures avec les séances,  
- éventuellement gérer plusieurs utilisateurs simultanément.  

## Ouverture

Plusieurs améliorations sont possibles :  
- Ajouter des **capteurs supplémentaires** (pression sanguine, saturation en oxygène plus précise) pour enrichir l’analyse de la santé.  
- Exploiter le **gyroscope** déjà utilisé pour détecter les mouvements et travailler sur la **détection des chutes**, particulièrement utile pour les utilisateurs âgés.  
- Intégrer une carte RFID afin de permettre l’identification de l’utilisateur ou l’authentification du cycliste avant l’utilisation du Home Trainer. Cette fonctionnalité pourrait servir, par exemple :
     - à associer chaque entraînement à un profil utilisateur spécifique,
     - à sécuriser l’accès à l’équipement,
     - à charger automatiquement des paramètres personnalisés (intensité, seuils d’alertes, historique, etc.).
- Centraliser toutes ces fonctionnalités dans une **application mobile**, permettant de suivre les paramètres, recevoir des alertes et gérer les données depuis un smartphone.  

## Critique

Le système présente certaines limites :  
- Les mesures peuvent être influencées par le **positionnement des capteurs** et le **bruit du signal**, notamment pour l’ECG et le GSR.  
- L’usage d’un seul **nœud central** pour traiter toutes les données rend le code plus simple mais moins modulable. Une séparation par type de capteur via **JSON** aurait facilité l’évolution du projet.  
- Le **buzzer** est actuellement contrôlé uniquement depuis le dashboard Node-RED, alors qu’il devrait idéalement se déclencher **automatiquement en cas de chute**.
