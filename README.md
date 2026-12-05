# FoodAssistent

## Om projektet
FoodAssistent är ett grupparbete från skolan, utvecklat tillsammans med [Nordstromjerrie](https://github.com/Nordstromjerrie).

## Teknik
- Java 21 (LTS)
- Spring Boot 3.5.x
- MySQL (Docker)
- Flyway (databasmigrationer)
- Maven Wrapper

## Starta projektet (Windows)

```
git clone https://github.com/Luckysnowwolf/FoodAssistent.git
cd FoodAssistent
docker compose up -d
cd backend
.\mvnw.cmd spring-boot:run