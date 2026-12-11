Zadanie 5.1 - healthcheck backendu

[mateusz@FERDYNAND breach-checker]$ docker compose down
Container breach-checker-frontend-1 Stopping
Container breach-checker-frontend-1 Stopped
Container breach-checker-frontend-1 Removing
Container breach-checker-frontend-1 Removed
Container breach-checker-backend-1 Stopping
Container breach-checker-backend-1 Stopped
Container breach-checker-backend-1 Removing
Container breach-checker-backend-1 Removed
Container breach-checker-db-1 Stopping
Container breach-checker-db-1 Stopped
Container breach-checker-db-1 Removing
Container breach-checker-db-1 Removed
Network breach-checker_default Removing
Network breach-checker_default Removed
[mateusz@FERDYNAND breach-checker]$ docker compose up -d --build
Image breach-checker-frontend Building
Image breach-checker-backend Building
(... log budowania obrazów pominięty ...)
Image breach-checker-backend Built
Image breach-checker-frontend Built
Network breach-checker_default Creating
Network breach-checker_default Created
Container breach-checker-db-1 Creating
Container breach-checker-db-1 Created
Container breach-checker-backend-1 Creating
Container breach-checker-backend-1 Created
Container breach-checker-frontend-1 Creating
Container breach-checker-frontend-1 Created
Container breach-checker-db-1 Starting
Container breach-checker-db-1 Started
Container breach-checker-db-1 Waiting
Container breach-checker-db-1 Healthy
Container breach-checker-backend-1 Starting
Container breach-checker-backend-1 Started
Container breach-checker-backend-1 Waiting
Container breach-checker-backend-1 Healthy
Container breach-checker-frontend-1 Starting
Container breach-checker-frontend-1 Started

[mateusz@FERDYNAND breach-checker]$ docker compose ps
NAME IMAGE COMMAND SERVICE CREATED STATUS PORTS
breach-checker-backend-1 breach-checker-backend "python app.py" backend 12 seconds ago Up 6 seconds (healthy) 5000/tcp
breach-checker-db-1 postgres:16-alpine "docker-entrypoint.s…" db 13 seconds ago Up 11 seconds (healthy) 5432/tcp
breach-checker-frontend-1 breach-checker-frontend "/docker-entrypoint.…" frontend 12 seconds ago Up Less than a second 0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

Backend dostał healthcheck, który co 5 sekund odpytuje /health. Robi to Pythonem, bo w obrazie python:3.12-slim nie ma curla. Frontend ma teraz condition: service_healthy, więc startuje dopiero wtedy, gdy backend jest healthy, a nie od razu po jego uruchomieniu. Widać to w wyniku up: frontend startuje dopiero po linii Container breach-checker-backend-1 Healthy.

Zadanie 5.2 - trwałość bazy

[mateusz@FERDYNAND breach-checker]$ docker compose exec db psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
INSERT 0 1
[mateusz@FERDYNAND breach-checker]$ curl -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}'
{"found":true}
[mateusz@FERDYNAND breach-checker]$ docker compose down
Container breach-checker-frontend-1 Stopping
Container breach-checker-frontend-1 Stopped
Container breach-checker-frontend-1 Removing
Container breach-checker-frontend-1 Removed
Container breach-checker-backend-1 Stopping
Container breach-checker-backend-1 Stopped
Container breach-checker-backend-1 Removing
Container breach-checker-backend-1 Removed
Container breach-checker-db-1 Stopping
Container breach-checker-db-1 Stopped
Container breach-checker-db-1 Removing
Container breach-checker-db-1 Removed
Network breach-checker_default Removing
Network breach-checker_default Removed
[mateusz@FERDYNAND breach-checker]$ docker compose up -d --wait
Network breach-checker_default Creating
Network breach-checker_default Created
Container breach-checker-db-1 Creating
Container breach-checker-db-1 Created
Container breach-checker-backend-1 Creating
Container breach-checker-backend-1 Created
Container breach-checker-frontend-1 Creating
Container breach-checker-frontend-1 Created
Container breach-checker-db-1 Starting
Container breach-checker-db-1 Started
Container breach-checker-db-1 Waiting
Container breach-checker-db-1 Healthy
Container breach-checker-backend-1 Starting
Container breach-checker-backend-1 Started
Container breach-checker-backend-1 Waiting
Container breach-checker-backend-1 Healthy
Container breach-checker-frontend-1 Starting
Container breach-checker-frontend-1 Started
Container breach-checker-frontend-1 Waiting
Container breach-checker-backend-1 Waiting
Container breach-checker-db-1 Waiting
Container breach-checker-backend-1 Healthy
Container breach-checker-frontend-1 Healthy
Container breach-checker-db-1 Healthy
[mateusz@FERDYNAND breach-checker]$ curl -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}'
{"found":true}
[mateusz@FERDYNAND breach-checker]$ docker compose down -v
Container breach-checker-frontend-1 Stopping
Container breach-checker-frontend-1 Stopped
Container breach-checker-frontend-1 Removing
Container breach-checker-frontend-1 Removed
Container breach-checker-backend-1 Stopping
Container breach-checker-backend-1 Stopped
Container breach-checker-backend-1 Removing
Container breach-checker-backend-1 Removed
Container breach-checker-db-1 Stopping
Container breach-checker-db-1 Stopped
Container breach-checker-db-1 Removing
Container breach-checker-db-1 Removed
Volume breach-checker_pgdata Removing
Network breach-checker_default Removing
Volume breach-checker_pgdata Removed
Network breach-checker_default Removed
[mateusz@FERDYNAND breach-checker]$ docker compose up -d --wait
Volume breach-checker_pgdata Creating
Network breach-checker_default Creating
Volume breach-checker_pgdata Created
Network breach-checker_default Created
Container breach-checker-db-1 Creating
Container breach-checker-db-1 Created
Container breach-checker-backend-1 Creating
Container breach-checker-backend-1 Created
Container breach-checker-frontend-1 Creating
Container breach-checker-frontend-1 Created
Container breach-checker-db-1 Starting
Container breach-checker-db-1 Started
Container breach-checker-db-1 Waiting
Container breach-checker-db-1 Healthy
Container breach-checker-backend-1 Starting
Container breach-checker-backend-1 Started
Container breach-checker-backend-1 Waiting
Container breach-checker-backend-1 Healthy
Container breach-checker-frontend-1 Starting
Container breach-checker-frontend-1 Started
Container breach-checker-backend-1 Waiting
Container breach-checker-db-1 Waiting
Container breach-checker-frontend-1 Waiting
Container breach-checker-backend-1 Healthy
Container breach-checker-db-1 Healthy
Container breach-checker-frontend-1 Healthy

[mateusz@FERDYNAND breach-checker]$ curl -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}'
{"found":false}

[mateusz@FERDYNAND breach-checker]$ docker compose exec db psql -U breach -d breachdb -tAc 'SELECT count(\*) FROM leaked_hashes;'
89

Skrót przetrwał docker compose down, ponieważ dane bazy są w wolumenie pgdata, a down usuwa tylko kontenery i sieć. Nie przetrwał docker compose down -v, bo ta opcja usuwa też wolumen, a razem z nim całą bazę. Przy kolejnym starcie katalog danych był pusty, więc postgres wykonał init.sql i wczytał od nowa 89 skrótów z pliku data/leaked-sha1.txt, ale już bez skrótu dopisanego ręcznie.

Zadanie 5.3
[mateusz@FERDYNAND breach-checker]$ docker compose up -d --scale backend=3 --wait
Container breach-checker-backend-1 Running
Container breach-checker-db-1 Running
Container breach-checker-frontend-1 Running
Container breach-checker-backend-3 Creating
Container breach-checker-backend-2 Creating
Container breach-checker-backend-2 Created
Container breach-checker-backend-3 Created
Container breach-checker-db-1 Waiting
Container breach-checker-db-1 Healthy
Container breach-checker-backend-2 Starting
Container breach-checker-backend-2 Started
Container breach-checker-backend-3 Starting
Container breach-checker-backend-3 Started
Container breach-checker-backend-1 Waiting
Container breach-checker-backend-3 Waiting
Container breach-checker-backend-2 Waiting
Container breach-checker-backend-1 Healthy
Container breach-checker-backend-3 Healthy
Container breach-checker-backend-2 Healthy
Container breach-checker-frontend-1 Waiting
Container breach-checker-backend-3 Waiting
Container breach-checker-backend-2 Waiting
Container breach-checker-backend-1 Waiting
Container breach-checker-db-1 Waiting
Container breach-checker-frontend-1 Healthy
Container breach-checker-db-1 Healthy
Container breach-checker-backend-3 Healthy
Container breach-checker-backend-2 Healthy
Container breach-checker-backend-1 Healthy

[mateusz@FERDYNAND breach-checker]$ docker compose ps
NAME IMAGE COMMAND SERVICE CREATED STATUS PORTS
breach-checker-backend-1 breach-checker-backend "python app.py" backend 33 seconds ago Up 27 seconds (healthy) 5000/tcp
breach-checker-backend-2 breach-checker-backend "python app.py" backend 7 seconds ago Up 6 seconds (healthy) 5000/tcp
breach-checker-backend-3 breach-checker-backend "python app.py" backend 7 seconds ago Up 6 seconds (healthy) 5000/tcp
breach-checker-db-1 postgres:16-alpine "docker-entrypoint.s…" db 33 seconds ago Up 33 seconds (healthy) 5432/tcp
breach-checker-frontend-1 breach-checker-frontend "/docker-entrypoint.…" frontend 33 seconds ago Up 21 seconds 0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

[mateusz@FERDYNAND breach-checker]$ docker compose exec frontend nslookup backend
Server: 127.0.0.11
Address: 127.0.0.11:53

Non-authoritative answer:

Non-authoritative answer:
Name: backend
Address: 172.18.0.6
Name: backend
Address: 172.18.0.3
Name: backend
Address: 172.18.0.5

[mateusz@FERDYNAND breach-checker]$ for i in $(seq 20); do curl -s -o /dev/null -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}'; done
[mateusz@FERDYNAND breach-checker]$ docker compose logs backend | grep "POST /check" | tail -20
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -
backend-1 | 172.18.0.4 - - [11/Dec/2026 11:48:01] "POST /check HTTP/1.1" 200 -

[mateusz@FERDYNAND breach-checker]$ docker compose restart frontend
Container breach-checker-frontend-1 Restarting
Container breach-checker-frontend-1 Started

[mateusz@FERDYNAND breach-checker]$ OD=$(date -u +%Y-%m-%dT%H:%M:%SZ)

[mateusz@FERDYNAND breach-checker]$ for i in $(seq 20); do curl -s -o /dev/null -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}'; done

[mateusz@FERDYNAND breach-checker]$ docker compose logs backend --since "$OD" | grep "POST /check"
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:04] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:04] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:04] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:04] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:04] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:04] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:04] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:04] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:04] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:04] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:04] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:04] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:04] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:04] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:04] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:04] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:05] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:05] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:05] "POST /check HTTP/1.1" 200 -
backend-3 | 172.18.0.4 - - [11/Dec/2026 11:48:05] "POST /check HTTP/1.1" 200 -

[mateusz@FERDYNAND breach-checker]$ for c in 1 2 3; do echo "backend-$c: $(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' breach-checker-backend-$c)"; done
backend-1: 172.18.0.3
backend-2: 172.18.0.5
backend-3: 172.18.0.6

[mateusz@FERDYNAND breach-checker]$ docker compose exec frontend sh -c 'ps' | grep -c 'nginx: worker'
22

[mateusz@FERDYNAND breach-checker]$ docker compose exec frontend nginx -T 2>/dev/null | grep -E '^\s\*worker_processes'
worker_processes auto;

[mateusz@FERDYNAND breach-checker]$ OD2=$(date -u +%Y-%m-%dT%H:%M:%SZ)

[mateusz@FERDYNAND breach-checker]$ for i in $(seq 100); do curl -s -o /dev/null -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}'; done

[mateusz@FERDYNAND breach-checker]$ docker compose logs backend --since "$OD2" | grep "POST /check" | cut -d' ' -f1 | sort | uniq -c
37 backend-1
31 backend-2
32 backend-3

[mateusz@FERDYNAND breach-checker]$ docker compose up -d --scale backend=1
Container breach-checker-frontend-1 Running
Container breach-checker-backend-1 Running
Container breach-checker-db-1 Running
Container breach-checker-backend-3 Stopping
Container breach-checker-backend-2 Stopping
Container breach-checker-backend-3 Stopped
Container breach-checker-backend-3 Removing
Container breach-checker-backend-2 Stopped
Container breach-checker-backend-2 Removing
Container breach-checker-backend-3 Removed
Container breach-checker-backend-2 Removed
Container breach-checker-db-1 Waiting
Container breach-checker-db-1 Healthy
Container breach-checker-backend-1 Waiting
Container breach-checker-backend-1 Healthy

[mateusz@FERDYNAND breach-checker]$ docker compose restart frontend
Container breach-checker-frontend-1 Restarting
Container breach-checker-frontend-1 Started

nslookup zwraca trzy adresy, ponieważ DNS Dockera podaje adresy wszystkich kontenerów usługi backend. Przed restartem wszystkie zapytania trafiały do backend-1, bo nginx sprawdza adresy backendu tylko raz, przy swoim starcie, a wystartował, gdy była tylko jedna replika.

Po restarcie nginx znał już trzy adresy, ale 20 zapytań i tak trafiło do jednej repliki (backend-3). Nginx ma na tym laptopie 22 procesy robocze (worker_processes auto, czyli po jednym na każdy wątek procesora). Każdy z nich ma własny licznik round-robin i swoje pierwsze zapytanie wysyła pod pierwszy adres z listy, czyli 172.18.0.6 (backend-3). Każde z 20 zapytań obsłużył inny proces, dlatego wszystkie poszły do tej samej repliki. Przy 100 zapytaniach ruch rozłożył się na wszystkie trzy repliki.

Gdyby backend miał ports: "5000:5000", skalowanie by się nie udało, bo port 5000 na hoście może zająć tylko jeden kontener. Druga i trzecia replika kończyłyby się błędem port is already allocated.
