# Lab 6 – Analyse Statique d'APK avec MobSF

## Description

Ce laboratoire porte sur l'analyse statique d'applications Android (APK) à l'aide de **MobSF (Mobile Security Framework)**, un outil open-source d'analyse automatisée de sécurité mobile. L'analyse est réalisée dans un environnement contrôlé (VM Mobexler) et vise à identifier les vulnérabilités potentielles sans exécuter l'application.

## Objectifs Pédagogiques

- Comprendre le processus d'analyse statique d'un APK
- Identifier les composants sensibles d'une application Android
- Interpréter un rapport d'analyse de sécurité mobile
- Reconnaître les vulnérabilités courantes dans les applications Android
- Associer les vulnérabilités aux standards OWASP MASVS
- Formuler des recommandations de sécurité pertinentes
- Produire un mini-rapport d'audit professionnel

## Captures d'écran – Analyse MobSF

### Dashboard & Informations Générales

| Capture | Description |
|---------|-------------|
| ![Screenshot 1](Screenshot%202026-05-20%20223327.png) | Dashboard principal MobSF avec le score de sécurité et le résumé de l'analyse |
| ![Screenshot 2](Screenshot%202026-05-20%20223353.png) | Informations détaillées de l'APK : nom, package, version, SDK |
| ![Screenshot 3](Screenshot%202026-05-20%20223402.png) | Permissions Android déclarées dans le manifeste |
| ![Screenshot 4](Screenshot%202026-05-20%20223408.png) | Analyse des permissions dangereuses et leur justification |

### Analyse de sécurité

| Capture | Description |
|---------|-------------|
| ![Screenshot 5](Screenshot%202026-05-20%20223414.png) | Composants exportés (activities, services, receivers) |
| ![Screenshot 6](Screenshot%202026-05-20%20223419.png) | Analyse du fichier AndroidManifest.xml |
| ![Screenshot 7](Screenshot%202026-05-20%20223424.png) | Détection des API dangereuses et des mauvaises pratiques |
| ![Screenshot 8](Screenshot%202026-05-20%20223429.png) | Analyse des fichiers binaires DEX et des bytecodes |

### Rapport & Recommandations

| Capture | Description |
|---------|-------------|
| ![Screenshot 9](Screenshot%202026-05-20%20223434.png) | Résultat du scan des bibliothèques tierces et dépendances |
| ![Screenshot 10](Screenshot%202026-05-20%20223438.png) | Section des certificats et signatures |
| ![Screenshot 11](Screenshot%202026-05-20%20223442.png) | Analyse du stockage des données et SharedPreferences |
| ![Screenshot 12](Screenshot%202026-05-20%20223448.png) | Recommandations de sécurité OWASP MASVS |

## Règles de Sécurité et Périmètre

**Ce lab s'inscrit dans un cadre STRICTEMENT légal et pédagogique.**

- Analyse uniquement d'APK pédagogiques fournis par l'enseignant
- Objectif exclusivement défensif : identifier les risques et recommander des remédiations
- Travail dans l'environnement isolé de la VM Mobexler
- Utilisation de données fictives uniquement

## Glossaire

| Terme | Définition |
|-------|------------|
| **APK** | Android Package – format d'archive contenant tous les éléments d'une application Android |
| **DEX** | Dalvik Executable – format de bytecode utilisé par la machine virtuelle Android |
| **Manifest** | Fichier XML déclarant les composants, permissions et configurations |
| **Signature** | Mécanisme cryptographique garantissant l'intégrité et l'authenticité d'un APK |
| **Permission** | Autorisation requise pour accéder à certaines fonctionnalités du système |
| **Exported** | Attribut indiquant si un composant Android est accessible depuis d'autres applications |
| **OWASP MASVS** | Mobile Application Security Verification Standard – standard de vérification de sécurité des applications mobiles |
