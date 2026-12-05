# FoodAssistent

## Om projektet
FoodAssistent är ett grupparbete från skolan, utvecklat tillsammans med [Nordstromjerrie](https://github.com/Nordstromjerrie).

## Teknik
- Java 21 (LTS)
- Spring Boot 3.5.x
- MySQL (Docker)
- Flyway (databasmigrationer)
- Maven Wrapper
- Next.js och TypeScript (frontend)

## Mitt bidrag
Projektet utvecklades i grupp. Jag arbetade främst med backend:
- REST-API:er i Spring Boot för recept och användare (controllers, services, repositories och DTO:er)
- Databasmodellering med MySQL och Flyway-migrationer
- Funktionalitet för registrering och inloggning
- Sökfunktion kopplad till kalorier
- Arbete med en receptsida i frontend (Next.js)

## Starta projektet (Windows)

```
git clone https://github.com/Luckysnowwolf/FoodAssistent.git
cd FoodAssistent
docker compose up -d
cd backend
.\mvnw.cmd spring-boot:run