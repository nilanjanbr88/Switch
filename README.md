# Switch
-- Application

services:
  postgres:
    image: postgres:16-alpine
    container_name: switch-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: switchdb
      POSTGRES_USER: switchuser
      POSTGRES_PASSWORD: switchpass
    ports:
      - "5432:5432"
    volumes:
      - switch_pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U switchuser -d switchdb"]
      interval: 5s
      timeout: 5s
      retries: 10

  python-service:
    build: ./service-python
    environment:
      DATABASE_URL: postgresql://switchuser:switchpass@postgres:5432/switchdb
    depends_on:
      postgres:
        condition: service_healthy
    ports:
      - "8000:8000"

  node-api:
    build: ./api-node
    environment:
      PORT: 3000
      DATABASE_URL: postgresql://switchuser:switchpass@postgres:5432/switchdb
      PYTHON_SERVICE_URL: http://python-service:8000
    depends_on:
      postgres:
        condition: service_healthy
      python-service:
        condition: service_started
    ports:
      - "3000:3000"

volumes:
  switch_pgdata:


Start the backend from the project folder with:

docker compose up --build

Stop it with:

docker compose down
