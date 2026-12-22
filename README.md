# Weather app (RestTemplate)

A Spring Boot service that returns current weather for a latitude and longitude, using the OpenWeather API and storing data in PostgreSQL (PostGIS).
There is also a [WebClient version](https://github.com/MuradHsynv/WeatherAppWebClient).

## Stack
Java 21 · Spring Boot · RestTemplate · PostgreSQL/PostGIS · Micrometer and Prometheus · Maven · Docker Compose

## Run
You need JDK 21, Maven, Docker and an [OpenWeather API key](https://openweathermap.org/api).

```bash
cp .env.example .env        # set DB_PASSWORD and OPENWEATHER_API_KEY
docker compose up -d        # database
set -a; . ./.env; set +a    # load the variables into your shell
mvn spring-boot:run
```

## API
| Method | Path | Purpose |
|---|---|---|
| POST | `/api/weather` | Weather for a location |
| GET | `/api/metrics` | Application metrics |

```bash
curl -X POST http://localhost:8080/api/weather -H "Content-Type: application/json" -d '{"latitude": 40.41, "longitude": 49.87}'
```

Latitude must be between -90 and 90, longitude between -180 and 180.
