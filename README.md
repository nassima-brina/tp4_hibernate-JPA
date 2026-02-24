**Description :**

Ce TP a pour objectif de me familiariser avec l’héritage en JPA/Hibernate et d’explorer les différentes stratégies de mapping des classes en base de données. Le projet est réalisé avec Maven, utilise Hibernate comme implémentation JPA et une base de données H2 en mémoire pour les tests.
**Objectifs :**
- Créer un projet Maven avec Hibernate et H2
- Implémenter les trois stratégies d'héritage JPA/Hibernate
- Comprendre les avantages et inconvénients de chaque stratégie
- Tester les opérations CRUD sur des hiérarchies de classes
  
 **Prérequis :**
 
JDK 8 ou supérieur
Maven installé
IntelliJ IDEA
Connaissances de base en JPA/Hibernate

**Diagramme de classe :**

<img width="1665" height="893" alt="image" src="https://github.com/user-attachments/assets/0c3fbaed-32d7-4dd0-bf3e-f1c8d45aaf30" />


**structure du projet :**

<img width="803" height="908" alt="image" src="https://github.com/user-attachments/assets/cbc7d4e8-6ca1-4eff-8d0d-3eeb368014c7" />

**Capture d écran pour l éxecution :**

![WhatsApp Image 2026-02-23 at 23 42 21](https://github.com/user-attachments/assets/96d4ce32-b6e6-4498-942b-2d503e5f06f4)

![WhatsApp Image 2026-02-23 at 23 43 11](https://github.com/user-attachments/assets/052f5c3e-5271-4cbc-abc1-b96a6e31bae6)

![WhatsApp Image 2026-02-23 at 23 43 44](https://github.com/user-attachments/assets/7f36b91f-fbb5-4caa-ba1f-ef6709482f02)

![WhatsApp Image 2026-02-23 at 23 44 18](https://github.com/user-attachments/assets/1bed2e8f-5c10-4193-af3f-6db01172c550)

![WhatsApp Image 2026-02-23 at 23 44 49](https://github.com/user-attachments/assets/3e15e385-6e9e-4231-bc92-d11a43709c7e)

![WhatsApp Image 2026-02-23 at 23 45 31](https://github.com/user-attachments/assets/3bdbfa2e-ab68-4b6d-9242-8c3dfed1039e)

![WhatsApp Image 2026-02-23 at 23 46 06](https://github.com/user-attachments/assets/1efe8be1-92b7-483a-bdd4-371e4d3da357)

![WhatsApp Image 2026-02-23 at 23 46 41](https://github.com/user-attachments/assets/51c48029-2c6f-4f12-88b9-02417de4ef95)

![WhatsApp Image 2026-02-23 at 23 47 13](https://github.com/user-attachments/assets/851576d9-7b16-428e-8b00-ff579266b8a6)

![WhatsApp Image 2026-02-23 at 23 47 59](https://github.com/user-attachments/assets/71ee8b29-befe-4d42-964b-98ec681c515b)

![WhatsApp Image 2026-02-23 at 23 48 42](https://github.com/user-attachments/assets/9d4c3443-1b50-4eb3-acbf-09dbfd7f0219)

![WhatsApp Image 2026-02-23 at 23 49 15](https://github.com/user-attachments/assets/9a5504c5-cab5-46b4-add3-57143c988775)

![WhatsApp Image 2026-02-23 at 23 49 50](https://github.com/user-attachments/assets/9734699d-f5c2-4239-990e-478bec4a5bbc)

![WhatsApp Image 2026-02-23 at 23 51 23](https://github.com/user-attachments/assets/4fa2cae2-f0a7-4148-942c-7b5fa1e73401)

![WhatsApp Image 2026-02-23 at 23 54 02](https://github.com/user-attachments/assets/de099bac-8421-4406-b7b3-f57d6a90f3f7)

![WhatsApp Image 2026-02-23 at 23 54 35](https://github.com/user-attachments/assets/bb480f1e-8f6b-4929-a9c4-ac79beca425c)

![WhatsApp Image 2026-02-23 at 23 55 04](https://github.com/user-attachments/assets/92252fb9-20ac-4406-bca7-a32a0d44daba)

![WhatsApp Image 2026-02-23 at 23 55 40](https://github.com/user-attachments/assets/1ccf5712-62b4-4b35-9ee1-18d4ee8339d9)

![WhatsApp Image 2026-02-23 at 23 56 11](https://github.com/user-attachments/assets/4511ef7a-67d0-44e9-98fc-834b7229f8fb)

**Conclusion :**

Ce TP m’a permis de comprendre concrètement comment JPA/Hibernate gère l’héritage et quelles stratégies choisir selon le contexte :
SINGLE_TABLE : rapide et simple pour des hiérarchies peu complexes.
JOINED : respect de la normalisation et intégrité des données.
TABLE_PER_CLASS : tables totalement indépendantes, utile pour des entités très différentes.
