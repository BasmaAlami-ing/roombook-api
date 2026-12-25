# RoomBook API

Reservation des salles de l'ecole. Java 17, Maven, JUnit 5.

```bash
./mvnw clean verify
java -jar target/roombook-api-1.0.0-SNAPSHOT.jar
```

Le rapport de couverture est dans `target/site/jacoco/index.html`.

Le pipeline publie la couverture et le JAR.

Integration continue : GitHub Actions (.github/workflows/ci.yml).
