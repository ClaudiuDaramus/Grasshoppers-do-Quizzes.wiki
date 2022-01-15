Welcome to the Grasshoppers-do-Quizzes wiki!
Scop:
Crearea, customizarea sicompletarea si distribuirea de quizuri.
Oferirea de analize asupra rezultatelor.
"Game-ificarea" experientei prin premii(achievement-uri).

# Tipuri de intrebari dintr-un quiz:
1. Intrebare are mai multe optiuni din care trebuie sa alegi una;
2. Intrebare are mai multe optiuni din care trebuie sa alegi mai multe;
3. Intrebare are un camp de text.

# Tipuri de quiz-uri:
1. Quiz cu rezulat din alegeri;
2. Trivia cu scor de corectitudine din raspunsuri.


# Requirements Verificare Partiala
* Migratii, seeederi, modele cu relatii intre ele - 1 one to many, 1 many to many
* Autentificare cu JWT
* API Graphql cu o mutatie cu input type si un query cu nested types
* Pus pe GitHub
* Sa porneasca

# Entitati
* Quiz - Quizul in sine ce contine mai multe intrebari, o lista de rezultate posibile, si user-ul care la creat
* Question - Modeleaza o intrebare de quiz, aceasta contine mai multe raspunsuri posibile
* Response - Raspunsul unui user, apartine unei intrebari, contine o referinta catre rezultatul final favorabil acestui raspuns (gen political compass)
* Result - Rezultatul final al unui quiz ("Iubitor de pisici", "Linux nerd", etc.)
* Category - Categorii posibile ale unui quiz
* Tag - Pot fi asignate unui quiz
# Structura Proiectului
![](https://cdn.discordapp.com/attachments/900378385883226187/914501168561000528/Grass1.png)