Zadanie 6.1 - własne testy

Nowe testy sprawdzają, że skrót pisany na zmianę małymi i wielkimi literami jest rozpoznawany jako wyciek, skrót otoczony spacjami i liczba zamiast tekstu są odrzucane (400), a /health zwraca {"status": "ok"}. Po dopisaniu testów usunąłem tymczasowo .lower() z app.py, uruchomiłem testy i przywróciłem plik.

```text
[mateusz@FERDYNAND breach-checker]$ docker compose exec backend pytest -v
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collecting ... collected 8 items

tests/test_check.py::test_leaked_hash_is_found PASSED                    [ 12%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED               [ 25%]
tests/test_check.py::test_missing_hash_field PASSED                      [ 37%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED          [ 50%]
tests/test_check.py::test_mixed_case_hash_is_found PASSED                [ 62%]
tests/test_check.py::test_hash_with_spaces_is_rejected PASSED            [ 75%]
tests/test_check.py::test_hash_as_number_is_rejected PASSED              [ 87%]
tests/test_check.py::test_health_returns_ok PASSED                       [100%]

============================== 8 passed in 0.08s ===============================
[mateusz@FERDYNAND breach-checker]$ grep -n 'data\["hash"\]' backend/app.py
34:    h = str(data["hash"])
[mateusz@FERDYNAND breach-checker]$ docker compose exec backend pytest
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items

tests/test_check.py ....F...                                             [100%]

=================================== FAILURES ===================================
________________________ test_mixed_case_hash_is_found _________________________

client = <FlaskClient <Flask 'app'>>

    def test_mixed_case_hash_is_found(client):
        # Co druga litera wielka - backend musi znormalizować skrót przez .lower()
        mixed = "".join(c.upper() if i % 2 else c for i, c in enumerate(LEAKED))
        response = client.post("/check", json={"hash": mixed})
>       assert response.status_code == 200
E       assert 400 == 200
E        +  where 400 = <WrapperTestResponse streamed [400 BAD REQUEST]>.status_code

tests/test_check.py:34: AssertionError
=========================== short test summary info ============================
FAILED tests/test_check.py::test_mixed_case_hash_is_found - assert 400 == 200
========================= 1 failed, 7 passed in 0.08s ==========================
[mateusz@FERDYNAND breach-checker]$ git checkout backend/app.py
Zaktualizowano 1 ścieżkę z indeksu
[mateusz@FERDYNAND breach-checker]$ docker compose exec backend pytest
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items

tests/test_check.py ........                                             [100%]

============================== 8 passed in 0.07s ===============================
```

Testy z zajęć nie wykryły usunięcia .lower(), bo wysyłały tylko skróty zapisane małymi literami, hasło 123456 (bez liter) albo żądanie bez pola hash, a dla takich danych .lower() niczego nie zmienia. Wykrywa to dopiero test_mixed_case_hash_is_found: bez .lower() skrót z wielkimi literami nie pasuje do wzorca [0-9a-f]{40}, więc backend zwraca 400 zamiast 200.

Zadanie 6.2 - awaria a blokada

```text
[mateusz@FERDYNAND breach-checker]$ docker compose stop db
 Container breach-checker-db-1 Stopping
 Container breach-checker-db-1 Stopped
[mateusz@FERDYNAND breach-checker]$ curl -s -o blad.html -w "HTTP %{http_code} po %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}'
HTTP 500 po 4.813038s
[mateusz@FERDYNAND breach-checker]$ docker compose ps --format '{{.Service}}: {{.Status}}'
backend: Up 41 minutes (healthy)
frontend: Up 9 minutes
[mateusz@FERDYNAND breach-checker]$ docker compose logs --tail 20 backend
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 919, in full_dispatch_request
backend-1  |     rv = self.handle_user_exception(e)
backend-1  |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 917, in full_dispatch_request
backend-1  |     rv = self.dispatch_request()
backend-1  |          ^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/flask/app.py", line 902, in dispatch_request
backend-1  |     return self.ensure_sync(self.view_functions[rule.endpoint])(**view_args)  # type: ignore[no-any-return]
backend-1  |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  |   File "/app/app.py", line 41, in check
backend-1  |     conn = connect()
backend-1  |            ^^^^^^^^^
backend-1  |   File "/app/app.py", line 12, in connect
backend-1  |     return psycopg2.connect(
backend-1  |            ^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/psycopg2/__init__.py", line 122, in connect
backend-1  |     conn = _connect(dsn, connection_factory=connection_factory, **kwasync)
backend-1  |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  | psycopg2.OperationalError: could not translate host name "db" to address: Name or service not known
backend-1  |
[mateusz@FERDYNAND breach-checker]$ docker compose restart backend
 Container breach-checker-backend-1 Restarting
 Container breach-checker-backend-1 Started
[mateusz@FERDYNAND breach-checker]$ sleep 10
[mateusz@FERDYNAND breach-checker]$ docker compose ps -a
NAME                        IMAGE                     COMMAND                  SERVICE    CREATED             STATUS                      PORTS
breach-checker-backend-1    breach-checker-backend    "flask --app app run…"   backend    41 minutes ago      Exited (1) 10 seconds ago
breach-checker-db-1         postgres:16-alpine        "docker-entrypoint.s…"   db         About an hour ago   Exited (0) 23 seconds ago
breach-checker-frontend-1   breach-checker-frontend   "/docker-entrypoint.…"   frontend   10 minutes ago      Up 9 minutes                0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
[mateusz@FERDYNAND breach-checker]$ docker inspect --format '{{.State.Status}} {{.State.ExitCode}}' breach-checker-backend-1
exited 1
[mateusz@FERDYNAND breach-checker]$ docker stats --no-stream
CONTAINER ID   NAME                        CPU %     MEM USAGE / LIMIT   MEM %     NET I/O           BLOCK I/O   PIDS
0acbf5d6a842   breach-checker-frontend-1   0.00%     17MiB / 30.8GiB     0.05%     30.6kB / 22.3kB   0B / 0B     23
[mateusz@FERDYNAND breach-checker]$ docker compose logs --tail 12 backend
backend-1  |     __import__(module_name)
backend-1  |   File "/app/app.py", line 21, in <module>
backend-1  |     conn = connect()
backend-1  |            ^^^^^^^^^
backend-1  |   File "/app/app.py", line 12, in connect
backend-1  |     return psycopg2.connect(
backend-1  |            ^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/psycopg2/__init__.py", line 122, in connect
backend-1  |     conn = _connect(dsn, connection_factory=connection_factory, **kwasync)
backend-1  |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  | psycopg2.OperationalError: could not translate host name "db" to address: Name or service not known
backend-1  |
[mateusz@FERDYNAND breach-checker]$ docker compose up -d --wait
 Container breach-checker-frontend-1 Running
 Container breach-checker-db-1 Starting
 Container breach-checker-db-1 Started
 Container breach-checker-db-1 Waiting
 Container breach-checker-db-1 Healthy
 Container breach-checker-backend-1 Starting
 Container breach-checker-backend-1 Started
 Container breach-checker-backend-1 Waiting
 Container breach-checker-backend-1 Healthy
 Container breach-checker-frontend-1 Waiting
 Container breach-checker-backend-1 Waiting
 Container breach-checker-db-1 Waiting
 Container breach-checker-backend-1 Healthy
 Container breach-checker-db-1 Healthy
 Container breach-checker-frontend-1 Healthy
[mateusz@FERDYNAND breach-checker]$ rm blad.html
```

| | Awaria (baza zatrzymana) | Blokada (LOCK TABLE z kroku 4) |
|---|---|---|
| status w docker compose ps | do restartu Up (healthy), po restarcie Exited (1) | Up (healthy) |
| CPU w docker stats | brak, kontenera nie ma na liście, bo nie działa | ok. 0% (0.19%) |
| ostatnie linie logów | traceback psycopg2.OperationalError: could not translate host name "db" to address, po restarcie ten sam błąd już przy starcie (app.py, linia 21) | check: hash=7c4a8... bez linii POST /check ... 200, a GET /health ... 200 dalej co 5 s |
| co dostał klient | 500 i strona debuggera Werkzeug ze śladem stosu | 504 Gateway Time-out od nginx |
| po jakim czasie | po 4,8 s | po 60 s (limit czasu nginx) |

Do restartu backend był w docker compose ps healthy mimo zatrzymanej bazy, bo /health nie łączy się z bazą. Odpowiedź 500 przyszła dopiero po 4,8 s, bo zatrzymany kontener znika z DNS Dockera i zapytanie o nazwę db idzie dalej, do serwerów DNS hosta, a backend czeka na ich odpowiedź, że takiej nazwy nie ma.

blad.html zawierał stronę debuggera Werkzeug: wyjątek psycopg2.OperationalError z nazwą hosta bazy (db), pełny ślad stosu ze ścieżkami plików w kontenerze (/app/app.py, /usr/local/lib/python3.12/site-packages/...) i fragmenty kodu źródłowego, w tym całą funkcję connect() z nazwami zmiennych DB_HOST i DB_PASSWORD. Na serwerze produkcyjnym każdy użytkownik zobaczyłby w ten sposób budowę aplikacji, wersję Pythona, użyte biblioteki i sposób łączenia z bazą, co ułatwia przygotowanie ataku. Debugger ma też konsolę Pythona, która wykonuje kod na serwerze i jest chroniona tylko PIN-em; przy zapytaniu przez nginx była wyłączona (EVALEX = false, bo nagłówek Host backend:5000 nie jest zaufany), ale dla zapytań wysłanych na localhost się włącza.

Zadanie 6.3 - frontend w trybie deweloperskim

Najpierw override montował cały katalog ./frontend jako /usr/share/nginx/html:ro. Nagłówek h1 zmieniłem w index.html bez przebudowy obrazu, a potem przywróciłem go przez git checkout:

```text
[mateusz@FERDYNAND breach-checker]$ docker compose up -d
 Container breach-checker-db-1 Running
 Container breach-checker-backend-1 Running
 Container breach-checker-frontend-1 Recreate
 Container breach-checker-frontend-1 Recreated
 Container breach-checker-db-1 Waiting
 Container breach-checker-db-1 Healthy
 Container breach-checker-backend-1 Waiting
 Container breach-checker-backend-1 Healthy
 Container breach-checker-frontend-1 Starting
 Container breach-checker-frontend-1 Started
[mateusz@FERDYNAND breach-checker]$ curl -s http://localhost:8080/ | grep "<h1>"
        <h1>Breach Checker - tryb deweloperski</h1>
[mateusz@FERDYNAND breach-checker]$ git checkout frontend/index.html
Zaktualizowano 1 ścieżkę z indeksu
[mateusz@FERDYNAND breach-checker]$ curl -s http://localhost:8080/ | grep "<h1>"
        <h1>Breach Checker</h1>
[mateusz@FERDYNAND breach-checker]$ curl http://localhost:8080/nginx.conf
server {
    listen 80;

    # Pliki strony (index.html, style.css, script.js)
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }

    # Wszystko pod /api/ nginx przekazuje do usługi backend w sieci Compose
    location /api/ {
        proxy_pass http://backend:5000/;
    }
}
[mateusz@FERDYNAND breach-checker]$ curl http://localhost:8080/Dockerfile
FROM nginx:alpine
LABEL maintainer="student.student@student.com"
RUN apk add --no-cache nodejs npm && npm install -g htmlhint
COPY index.html style.css script.js /usr/share/nginx/html/
COPY nginx.conf /etc/nginx/conf.d/default.conf
RUN htmlhint /usr/share/nginx/html/index.html
EXPOSE 80
```

Po poprawce w docker-compose.override.yml do kontenera trafiają tylko index.html, style.css i script.js, każdy jako osobny bind mount :ro:

```text
[mateusz@FERDYNAND breach-checker]$ docker compose up -d
 Container breach-checker-db-1 Running
 Container breach-checker-backend-1 Running
 Container breach-checker-frontend-1 Recreate
 Container breach-checker-frontend-1 Recreated
 Container breach-checker-db-1 Waiting
 Container breach-checker-db-1 Healthy
 Container breach-checker-backend-1 Waiting
 Container breach-checker-backend-1 Healthy
 Container breach-checker-frontend-1 Starting
 Container breach-checker-frontend-1 Started
[mateusz@FERDYNAND breach-checker]$ curl -I http://localhost:8080/nginx.conf
HTTP/1.1 404 Not Found
Server: nginx/1.31.11
Date: Fri, 11 Dec 2026 12:52:21 GMT
Content-Type: text/html
Content-Length: 154
Connection: keep-alive
[mateusz@FERDYNAND breach-checker]$ curl -I http://localhost:8080/Dockerfile
HTTP/1.1 404 Not Found
Server: nginx/1.31.11
Date: Fri, 11 Dec 2026 12:52:21 GMT
Content-Type: text/html
Content-Length: 154
Connection: keep-alive
[mateusz@FERDYNAND breach-checker]$ curl -s http://localhost:8080/ | grep "<h1>"
        <h1>Breach Checker</h1>
```

Obraz produkcyjny frontendu kopiuje do katalogu serwowanego przez nginx tylko trzy pliki strony (COPY index.html style.css script.js /usr/share/nginx/html/), a nginx.conf trafia do /etc/nginx/conf.d/default.conf, poza katalog strony, więc nie da się go pobrać przez HTTP. Zamontowanie całego katalogu w katalogu serwowanym przez serwer WWW wystawia wszystko, co w nim leży: tutaj nginx.conf i Dockerfile, a przy całym katalogu projektu także .env z hasłami do bazy i katalog .git z historią repozytorium.
