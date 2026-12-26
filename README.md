# Mini-platform-for-consulting-and-booking-cinema-sessions

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Mini platform for consulting and booking cinema sessions

Details:
Un cinéma souhaite créer un site permettant d’afficher la liste des séances de films qu’il programme. Il est
caractérisé par son nom, son adresse et les salles qu’il comporte. Chacune de ses salles dispose d’un numéro,
d’une capacité (nombre de places), une liste de séances programmées. Une séance est identifiée par un
numéro, une date, une heure de début et une heure, un tarif ainsi que le film projeté. En consultant le site, on
peut connaitre le titre du film l’année de sa production, le nom de son réalisateur la liste des acteurs qui y
jouent etson synopsis(un bref récit qui résume l’intrigue). En plus de la consultation, le site offre la possibilité
aux clients fidèles de réserver une place pour regarder un film. Pour cela le client saisit dans un formulaire
son numéro client et le numéro de la séance à laquelle il désire assister. Le logiciel vérifie l’existence du
numéro dans la liste des clients fidèles ainsi que la disponibilité des places et confirme la réservation et le
tarif de du billet au client qui le règlera le jour de la projection. Pour les clients ayant assisté à plus de 25
séances de films, une réduction de 5% est offerte sur le prix du billet.

1. Proposez une modélisation Orientée Objet en identifiant les classes, leurs attributs et leurs méthodes. Tracer
   un schéma des classes indiquant les relations entre elles.
2. Implémentez votre solution en java et testez la fonctionnalité de consultation pour un cinéma comportant
   trois salles, chacune projetant un film durant deux séances, une en début d’après-midi et l’autre en début de
   soirée.
3. Testez la fonctionnalité de réservation pour un client ordinaire et un client fidèle ayant assisté à 30 séances.

## Usage

```bash
javac -encoding UTF-8 -d out src/*.java
java -cp out Main
```

| Class | Role |
|---|---|
| `Site` | Entry point of the platform |
| `Cinema`, `Salle`, `Seance`, `Film` | Cinema, rooms, sessions and movies |
| `Clien` | Regular and loyal customers |

## License

[MIT](LICENSE) © [Achraf Abdelkebir](https://github.com/aachraf94)
