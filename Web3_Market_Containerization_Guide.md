This guide provides a complete step-by-step process to containerize your
Web3 Market project using Docker and Docker Compose. The environment
includes Node.js with Yarn, PostgreSQL, and Redis for a reliable and
reproducible development setup.

------------------------------------------------------------------------

1.  Prerequisites Ensure the following are installed: docker --version
    \# Docker Engine docker-compose version \# Docker Compose

------------------------------------------------------------------------

2.  Create Project Directory mkdir web3-market cd web3-market

------------------------------------------------------------------------

3.  Project Structure web3-market/ ├── backend/ \# Node.js + Yarn App │
    ├── Dockerfile │ ├── package.json │ └── ... \# your app code ├──
    docker-compose.yml \# Orchestration for all services └── .env \#
    Shared environment variables

------------------------------------------------------------------------

4.  backend/Dockerfile FROM node:18 WORKDIR /app COPY package.json
    yarn.lock ./ RUN yarn install COPY . . EXPOSE 3000 CMD \["yarn",
    "start"\]

------------------------------------------------------------------------

5.  docker-compose.yml version: "3.9" services: app: build: context:
    ./backend container_name: web3-app restart: always ports: -
    "3000:3000" env_file: - .env depends_on: - db - redis volumes: -
    ./backend:/app db: image: postgres:14 container_name: web3-postgres
    restart: always ports: - "5432:5432" volumes: -
    pgdata:/var/lib/postgresql/data environment: POSTGRES_USER:
    \${POSTGRES_USER} POSTGRES_PASSWORD: \${POSTGRES_PASSWORD}
    POSTGRES_DB: \${POSTGRES_DB} redis: image: redis:7 container_name:
    web3-redis restart: always ports: - "6379:6379" volumes: pgdata:

------------------------------------------------------------------------

6.  .env File POSTGRES_USER=web3_user POSTGRES_PASSWORD=securepassword
    POSTGRES_DB=web3_db

------------------------------------------------------------------------

7.  Sample package.json (backend/) { "name": "web3-backend", "version":
    "1.0.0", "main": "index.js", "scripts": { "start": "node index.js",
    "dev": "nodemon index.js" }, "dependencies": { "express":
    "\^4.18.2", "pg": "\^8.7.3", "redis": "\^4.6.5" },
    "devDependencies": { "nodemon": "\^2.0.22" } }

------------------------------------------------------------------------

8.  Start Your App docker-compose up --build

------------------------------------------------------------------------

9.  Useful Docker Commands docker-compose up --build \# Build & start
    containers docker-compose down \# Stop all docker-compose up --build
    app \# Rebuild only app docker-compose logs -f \# View logs docker
    exec -it web3-app sh \# Shell inside app docker exec -it
    web3-postgres psql -U web3_user -d web3_db \# PostgreSQL shell

------------------------------------------------------------------------

10. Enable Hot Reloading (Optional)
    -   Install nodemon
    -   Change CMD in Dockerfile to: CMD \["yarn", "dev"\]
    -   Add nodemon.json: { "watch": \["."\] "ext": "js,json", "ignore":
        \["node_modules"\] }

------------------------------------------------------------------------

Final Tips: - Commit yarn.lock to lock dependencies. - Use .env for
secrets. - Add frontend or other Web3 services like Geth/IPFS as needed.
