# Spring IoC & Dependency Injection (TP)

Application Java démontrant l'inversion de contrôle (IoC) et l'injection de dépendances (DI) avec **Spring Framework** (`spring-context` 6.1.2) via annotations, configuration XML et profils Spring.

## Structure du projet

```text
├── pom.xml
└── src
    ├── main
    │   ├── java
    │   │   ├── dao
    │   │   │   ├── IDao.java
    │   │   │   ├── DaoImpl.java      # @Component("dao"), @Profile("prod") -> 100.0
    │   │   │   └── DaoImpl2.java     # @Component("dao2"), @Profile("dev") -> 150.0
    │   │   ├── metier
    │   │   │   ├── IMetier.java
    │   │   │   └── MetierImpl.java   # @Autowired + @Qualifier("dao2")
    │   │   └── presentation
    │   │       ├── Presentation2.java    # Configuration Java + profil "dev"
    │   │       └── PresentationXML.java  # Configuration XML
    │   └── resources
    │       └── applicationContext.xml
    └── test
        └── java
            └── metier
                └── MetierImplTest.java   # Test unitaire JUnit 4
```

## Prérequis

- JDK 17 ou supérieur
- Maven 3.x

## Exécution

```bash
mvn clean test
mvn exec:java -Dexec.mainClass="presentation.Presentation2"
mvn exec:java -Dexec.mainClass="presentation.PresentationXML"
```
