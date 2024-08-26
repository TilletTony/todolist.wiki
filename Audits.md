# Audit de qualité du code & performance de l'application

## Audit de qualité du code
Plusieurs outils ont été utilisés pour tester la qualité du code. Nous allons présenter des analyses de code réalisées sur Codacy et CodeClimate. Nous avons aussi mis en place des tests unitaires et fonctionnels.

### Codacy & CodeClimate
Au début du projet, le score de maintenabilité était faible avec un D sur Code Climate, et un C sur Codacy, indiquant plusieurs problèmes de qualité du code. Grâce à des efforts constants d'optimisation, de refactorisation, et de mise en place de bonnes pratiques, ces scores ont été progressivement améliorés. À la fin du projet, nous avons atteint un score de A sur Code Climate et un score de A sur Codacy, reflétant une excellente qualité de code et une maintenabilité optimale.

Avant : 
![Untitled](https://github.com/user-attachments/assets/9f078295-411c-4669-adb6-f456b5e87bcf)
![cscscs](https://github.com/user-attachments/assets/455b2416-2cb6-4e6d-87d0-abbc08c0a396)

Après : 
![image](https://github.com/user-attachments/assets/b016c7d2-320a-42c0-bda0-e99318dc5aa3)
![image](https://github.com/user-attachments/assets/659a2a5f-901b-4d58-98a7-16f4a0ea4a74)

### PHPUnit
Des tests unitaires et fonctionnels ont été ajoutés pour vérifier la qualité du code, ainsi que pour détecter les bugs et les dépréciations.
![image](https://github.com/user-attachments/assets/317aae06-0891-4ff7-bab3-3d3c75d40b8e)

### Conclusion

La mise à jour de Symfony 3.3 à 7.1 et de PHP 5.3 à 8.3, combinée à l'ajout de tests unitaires et fonctionnels, a permis d'améliorer la qualité du code. Nous sommes passés de scores D sur Code Climate et C sur Codacy à des scores A sur les deux plateformes, assurant ainsi une base de code plus moderne et maintenable.

## Audit de performance de l'application

### Environnements des tests
Pour comparer les performances entre les versions initiale et finale de l'application, j'ai utilisé le profiler de Symfony et l'outil de performance de Google Chrome. J'ai d'abord mesuré les temps de réponse, les requêtes SQL, et la consommation mémoire avec Symfony 3.3 et PHP 5.3, puis répété ces tests après la mise à jour vers Symfony 7.1 et PHP 8.3. Le cache de Symfony a été vidé entre chaque requête pour garantir des résultats précis. Cette approche a permis une évaluation objective des améliorations de performance.

### Avant / Après - Profiler Symfony & Chrome Dev Tools
1. **Route 'app_home'**

> **Avant optimisation**

> ![image](https://github.com/user-attachments/assets/b7cbefd0-4a8f-4753-910b-ba014fa96068)

> **Après optimisation**

![image](https://github.com/user-attachments/assets/2950397b-d45e-4410-a8b6-76b0799113d9)

2. **Route 'task_list'**

> **Avant optimisation**

> ![image2](https://github.com/user-attachments/assets/54ed542d-b84d-48fa-82ce-b3e69cb79b34)

> **Après optimisation**

![image](https://github.com/user-attachments/assets/23ef7546-b182-4498-b2a0-7cc4e6ac2b4e)

3. **Route 'task_create'**

> **Avant optimisation**

> ![image3](https://github.com/user-attachments/assets/f4e1ef00-84ff-4c8c-8d07-f221abaaafbe)

> **Après optimisation**

![image](https://github.com/user-attachments/assets/c864db40-cb85-4418-a7dc-669a9d5a65b9)

4. **Route 'user_create'**

> **Avant optimisation**

> ![image4](https://github.com/user-attachments/assets/2c757863-090e-4fc3-89a1-03f803862e88)

> **Après optimisation**

![image](https://github.com/user-attachments/assets/813c0b74-2c03-4545-80c0-dda96179f50f)

5. **Route 'task_toggle'**

> **Avant optimisation**

> ![image6](https://github.com/user-attachments/assets/41560834-d5d6-4c61-b3ab-1ae5fb865b95)

> **Après optimisation**

![image](https://github.com/user-attachments/assets/0ce70f3a-f95a-44aa-be5d-04f7e561c362)
