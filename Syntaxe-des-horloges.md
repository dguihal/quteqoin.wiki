Les horloges que l'ont retrouve dans les messages pour faire références à d'autres messages doivent avoir une syntaxe bien particulière pour être gérée par les canards.

# L'heure

Elles commencent par une heure au format heures /minutes / secondes avec les secondes facultatives : (H)H:MM(:SS).

Exemples : 23:54, 12:30:37, 00:20

En expression rationnelle (ou régulière) :

 (([01]?[0-9])|(2[0-3])):[0-5][0-9](:[0-5][0-9])? 

Certains canards supportent aussi le format HHMM(SS) et HHhMMm(SSs) mais ces formats sont dépréciés.

# Le rang du post

Puis pour distinguer plusieurs posts à la même heure, on doit suffixer l'horloge du rang de celle-ci dans les horloges identiques. On le fait soit en utilisant les caractères ¹, ² ou ³, ou en faisant suivre l'horloge de ^r, r étant un nombre représentant son rang (Un nombre donc en dessous de 10. En même temps 10 posts à la même seconde c'est rare).

Exemples : 13:45², 15:57:00^4

En expression rationnelle :

 (\^[0-9]|¹|²|³)? 

# La tribune

Pour distinguer la tribune à laquelle l'horloge dont on fait référence appartient, on doit suffixer l'horloge par @ puis le nom de cette tribune. Les caractères autorisés dans le nom des tribunes est encore à préciser. Pour l'instant on considérera que seul les chiffres et les lettres sont autorisés.

Exemples : 23:45@dlfp, 21:15:39@moules

En expression rationnelle :

 (@[0-9A-Za-z]+)? 

L'expression rationnelle entière :

 (([01]?[0-9])|(2[0-3])):[0-5][0-9](:[0-5][0-9])?(\^[0-9]|¹|²|³)?(@[0-9A-Za-z]+)?
