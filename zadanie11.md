11.1

Zużycie pamięci kontenerów przed ustawieniem limitów (linie k8s\_... pięciu komponentów):

[mateusz@FERDYNAND breach-checker]$ docker stats --no-stream --format "{{.Name}} {{.MemUsage}}" | grep -E "^k8s*(backend|db|frontend|log|redis)*"
k8s_db_db-9c8d7b548-nx6xr_default_6a8f8662-67c2-4e28-9533-8a3bb6c93484_0 21.19MiB / 7.513GiB
k8s_backend_backend-6486f476f-78vn5_default_4be2d3af-1d25-46d5-ba40-ae9e9faa9de6_0 76.26MiB / 7.513GiB
k8s_backend_backend-6486f476f-h5lhr_default_c479045f-aac9-47fd-a3f4-6cc463ce37b5_0 76.56MiB / 7.513GiB
k8s_redis_redis-64b9d7575c-q978k_default_b4d4c498-d807-4980-a09d-394aed88a698_0 10.85MiB / 7.513GiB
k8s_log_log-78b58c4586-9lfkb_default_38cef7d5-3ada-458a-aea7-e85ce5de1ace_0 36.76MiB / 7.513GiB
k8s_frontend_frontend-58c86c6476-9xgr5_default_2903fe1c-6f08-4a05-8d5b-5dfe1c5902b0_0 26.33MiB / 7.513GiB

Na tej podstawie wszystkie pięć Deploymentów dostało sekcję resources (requests / limits):

- backend: cpu 100m / 500m, pamięć 96Mi / 128Mi (zmierzone ok. 76 MiB),
- db: cpu 100m / 500m, pamięć 64Mi / 256Mi (zmierzone ok. 21 MiB),
- log: cpu 50m / 200m, pamięć 48Mi / 64Mi (zmierzone ok. 37 MiB),
- redis: cpu 50m / 200m, pamięć 32Mi / 64Mi (zmierzone ok. 11 MiB),
- frontend: cpu 50m / 200m, pamięć 32Mi / 64Mi (zmierzone ok. 26 MiB - przykładowe 32Mi z instrukcji dawałoby tylko ok. 20% zapasu, więc limit to 64Mi).

[mateusz@FERDYNAND breach-checker]$ kubectl apply -f k8s/
deployment.apps/backend configured
service/backend unchanged
configmap/backend-config unchanged
persistentvolumeclaim/pgdata unchanged
deployment.apps/db configured
service/db unchanged
deployment.apps/frontend configured
service/frontend unchanged
deployment.apps/log configured
service/log unchanged
deployment.apps/redis configured
service/redis unchanged
[mateusz@FERDYNAND breach-checker]$ kubectl get pods
NAME READY STATUS RESTARTS AGE
backend-6486f476f-h5lhr 0/1 Completed 0 29m
backend-7889fb7cc-6ww76 1/1 Running 0 10s
backend-7889fb7cc-wmk2h 1/1 Running 0 5s
db-f4bb995b5-zwp7n 1/1 Running 0 9s
frontend-59686b6dd5-226wk 1/1 Running 0 10s
log-6d8d6b9958-mnzs2 1/1 Running 0 10s
redis-6bdd5575d-z4n7b 1/1 Running 0 10s
[mateusz@FERDYNAND breach-checker]$ curl -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}'
{"found":true}

[mateusz@FERDYNAND breach-checker]$ kubectl get pods
NAME READY STATUS RESTARTS AGE
backend-7889fb7cc-6ww76 1/1 Running 0 23s
backend-7889fb7cc-wmk2h 1/1 Running 0 18s
db-f4bb995b5-zwp7n 1/1 Running 0 22s
frontend-59686b6dd5-226wk 1/1 Running 0 23s
log-6d8d6b9958-mnzs2 1/1 Running 0 23s
redis-6bdd5575d-z4n7b 1/1 Running 0 23s

Usługa log z limitem pamięci 16Mi (requests i limits 16Mi), status Podów, sekcja Last State i sprawdzenie hasła:

[mateusz@FERDYNAND breach-checker]$ kubectl apply -f k8s/log.yaml
deployment.apps/log configured
service/log unchanged
[mateusz@FERDYNAND breach-checker]$ timeout 75 kubectl get pods -l app=log -w
NAME READY STATUS RESTARTS AGE
log-6d8d6b9958-mnzs2 1/1 Running 0 27s
log-79f6b84b8-bmxnk 0/1 ContainerCreating 0 0s
log-79f6b84b8-bmxnk 0/1 ContainerCreating 0 1s
log-79f6b84b8-bmxnk 1/1 Running 0 1s
log-6d8d6b9958-mnzs2 1/1 Terminating 0 28s
log-6d8d6b9958-mnzs2 1/1 Terminating 0 28s
log-6d8d6b9958-mnzs2 0/1 Completed 0 29s
log-6d8d6b9958-mnzs2 0/1 Completed 0 30s
log-6d8d6b9958-mnzs2 0/1 Completed 0 30s
log-6d8d6b9958-mnzs2 0/1 Completed 0 30s
log-79f6b84b8-bmxnk 0/1 OOMKilled 0 3s
log-79f6b84b8-bmxnk 1/1 Running 1 (1s ago) 3s
log-79f6b84b8-bmxnk 0/1 OOMKilled 1 (3s ago) 5s
log-79f6b84b8-bmxnk 0/1 CrashLoopBackOff 1 (15s ago) 19s
log-79f6b84b8-bmxnk 1/1 Running 2 (15s ago) 19s
log-79f6b84b8-bmxnk 0/1 OOMKilled 2 (17s ago) 21s
log-79f6b84b8-bmxnk 0/1 CrashLoopBackOff 2 (29s ago) 49s
log-79f6b84b8-bmxnk 1/1 Running 3 (29s ago) 49s
log-79f6b84b8-bmxnk 0/1 OOMKilled 3 (30s ago) 50s
[mateusz@FERDYNAND breach-checker]$ kubectl describe pod -l app=log | grep -A6 "Last State"
Last State: Terminated
Reason: OOMKilled
Exit Code: 137
Started: Fri, 18 Dec 2026 14:23:06 +0100
Finished: Fri, 18 Dec 2026 14:23:07 +0100
Ready: False
Restart Count: 3
[mateusz@FERDYNAND breach-checker]$ kubectl get pods -l app=log
NAME READY STATUS RESTARTS AGE
log-79f6b84b8-bmxnk 0/1 OOMKilled 3 (61s ago) 81s
[mateusz@FERDYNAND breach-checker]$ curl -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}'
{"found":true}

[mateusz@FERDYNAND breach-checker]$ kubectl logs -l app=backend --tail=20 | grep -E "check:|log:"
check: hash=7c4a8... cache=miss
check: hash=7c4a8... cache=hit
log: usługa niedostępna - odpowiadam bez zapisu próby

Przywrócenie właściwego limitu (64Mi):

[mateusz@FERDYNAND breach-checker]$ kubectl apply -f k8s/log.yaml
deployment.apps/log configured
service/log unchanged
[mateusz@FERDYNAND breach-checker]$ kubectl get pods -l app=log
NAME READY STATUS RESTARTS AGE
log-6d8d6b9958-b748c 1/1 Running 0 4s

requests to ilość zasobów, którą scheduler rezerwuje dla kontenera i według której wybiera węzeł, a limits to twarda górna granica, której kontener nie może przekroczyć. Kod wyjścia 137 to 128 + 9, czyli proces zabity sygnałem SIGKILL - tu przez jądro (OOM killer), bo usługa log przekroczyła 16Mi już przy starcie (Started i Finished w tej samej sekundzie), dlatego Kubernetes pokazuje Reason: OOMKilled i restartuje kontener z coraz dłuższą przerwą (CrashLoopBackOff). Przekroczenie limitu procesora nie zabija procesu - jądro go dławi (throttling), więc działa wolniej, ale dalej działa. Strona działała, bo usługa log jest tylko pomocnicza: backend wysyła do niej zapis z timeout=1 i łapie wyjątek (w logu backendu "log: usługa niedostępna - odpowiadam bez zapisu próby"), a odpowiedź dla użytkownika zależy tylko od bazy i Redisa.

11.2

log: readiness httpGet /health na porcie 5001, liveness tcpSocket na porcie 5001. db: readiness exec z pg_isready przez sh -c, liveness tcpSocket na porcie 5432.

[mateusz@FERDYNAND breach-checker]$ kubectl apply -f k8s/
deployment.apps/backend unchanged
service/backend unchanged
configmap/backend-config unchanged
persistentvolumeclaim/pgdata unchanged
deployment.apps/db configured
service/db unchanged
deployment.apps/frontend unchanged
service/frontend unchanged
deployment.apps/log configured
service/log unchanged
deployment.apps/redis unchanged
service/redis unchanged
[mateusz@FERDYNAND breach-checker]$ kubectl describe pod -l app=db | grep -E "Liveness:|Readiness:"
Liveness: tcp-socket :5432 delay=0s timeout=1s period=10s successThreshold=1 failureThreshold=3
Readiness: exec [sh -c pg_isready -h localhost -U "$POSTGRES_USER" -d "$POSTGRES_DB"] delay=0s timeout=1s period=5s successThreshold=1 failureThreshold=3
[mateusz@FERDYNAND breach-checker]$ kubectl describe pod -l app=log | grep -E "Liveness:|Readiness:"
Liveness: tcp-socket :5001 delay=0s timeout=1s period=10s successThreshold=1 failureThreshold=3
Readiness: http-get http://:5001/health delay=0s timeout=1s period=5s successThreshold=1 failureThreshold=3
[mateusz@FERDYNAND breach-checker]$ kubectl get pods
NAME READY STATUS RESTARTS AGE
backend-7889fb7cc-6ww76 1/1 Running 0 2m17s
backend-7889fb7cc-wmk2h 1/1 Running 0 2m12s
db-858456b4f7-6v2j5 1/1 Running 0 6s
frontend-59686b6dd5-226wk 1/1 Running 0 2m17s
log-6d8d6b9958-b748c 0/1 Completed 0 23s
log-77cb494f8d-czcv7 1/1 Running 0 6s
redis-6bdd5575d-z4n7b 1/1 Running 0 2m17s

Usunięcie i ponowne wdrożenie całej aplikacji (przed usunięciem w bazie było 90 skrótów, razem z Kot-w-Kapeluszu-2026 z zajęć):

[mateusz@FERDYNAND breach-checker]$ kubectl exec deploy/db -- sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT count(\*) FROM leaked_hashes"'
count

---

    90

(1 row)

[mateusz@FERDYNAND breach-checker]$ kubectl delete -f k8s/
deployment.apps "backend" deleted from default namespace
service "backend" deleted from default namespace
configmap "backend-config" deleted from default namespace
persistentvolumeclaim "pgdata" deleted from default namespace
deployment.apps "db" deleted from default namespace
service "db" deleted from default namespace
deployment.apps "frontend" deleted from default namespace
service "frontend" deleted from default namespace
deployment.apps "log" deleted from default namespace
service "log" deleted from default namespace
deployment.apps "redis" deleted from default namespace
service "redis" deleted from default namespace
[mateusz@FERDYNAND breach-checker]$ kubectl apply -f k8s/
deployment.apps/backend created
service/backend created
configmap/backend-config created
persistentvolumeclaim/pgdata created
deployment.apps/db created
service/db created
deployment.apps/frontend created
service/frontend created
deployment.apps/log created
service/log created
deployment.apps/redis created
service/redis created
[mateusz@FERDYNAND breach-checker]$ timeout 90 kubectl get pods -w
NAME READY STATUS RESTARTS AGE
backend-7889fb7cc-6ww76 0/1 Completed 0 2m30s
backend-7889fb7cc-n7wkn 0/1 ContainerCreating 0 0s
backend-7889fb7cc-xxxbg 0/1 ContainerCreating 0 0s
db-858456b4f7-jfvcx 0/1 ContainerCreating 0 0s
frontend-59686b6dd5-tn6mz 0/1 ContainerCreating 0 0s
log-77cb494f8d-bxl6x 0/1 ContainerCreating 0 0s
log-77cb494f8d-czcv7 0/1 Completed 0 19s
redis-6bdd5575d-w47m7 0/1 ContainerCreating 0 0s
backend-7889fb7cc-6ww76 0/1 Completed 0 2m31s
backend-7889fb7cc-6ww76 0/1 Completed 0 2m31s
backend-7889fb7cc-6ww76 0/1 Completed 0 2m31s
log-77cb494f8d-czcv7 0/1 Completed 0 20s
backend-7889fb7cc-n7wkn 0/1 ContainerCreating 0 1s
log-77cb494f8d-czcv7 0/1 Completed 0 20s
log-77cb494f8d-czcv7 0/1 Completed 0 20s
backend-7889fb7cc-xxxbg 0/1 ContainerCreating 0 1s
db-858456b4f7-jfvcx 0/1 ContainerCreating 0 1s
frontend-59686b6dd5-tn6mz 0/1 ContainerCreating 0 1s
backend-7889fb7cc-n7wkn 0/1 Running 0 1s
log-77cb494f8d-bxl6x 0/1 ContainerCreating 0 1s
backend-7889fb7cc-xxxbg 0/1 Running 0 2s
redis-6bdd5575d-w47m7 0/1 ContainerCreating 0 2s
frontend-59686b6dd5-tn6mz 1/1 Running 0 2s
db-858456b4f7-jfvcx 0/1 Running 0 2s
log-77cb494f8d-bxl6x 0/1 Running 0 2s
redis-6bdd5575d-w47m7 1/1 Running 0 3s
backend-7889fb7cc-n7wkn 0/1 Running 0 3s
backend-7889fb7cc-xxxbg 0/1 Error 0 6s
backend-7889fb7cc-n7wkn 0/1 Error 0 6s
backend-7889fb7cc-xxxbg 0/1 Running 1 (1s ago) 6s
backend-7889fb7cc-n7wkn 0/1 Running 1 (0s ago) 6s
log-77cb494f8d-bxl6x 1/1 Running 0 8s
log-77cb494f8d-bxl6x 1/1 Running 0 8s
db-858456b4f7-jfvcx 1/1 Running 0 9s
db-858456b4f7-jfvcx 1/1 Running 0 9s
backend-7889fb7cc-xxxbg 0/1 Error 1 (5s ago) 10s
backend-7889fb7cc-n7wkn 0/1 Error 1 (4s ago) 10s
backend-7889fb7cc-n7wkn 0/1 CrashLoopBackOff 1 (10s ago) 20s
backend-7889fb7cc-xxxbg 0/1 CrashLoopBackOff 1 (10s ago) 20s
backend-7889fb7cc-n7wkn 0/1 Running 2 (11s ago) 21s
backend-7889fb7cc-xxxbg 0/1 Running 2 (11s ago) 21s
backend-7889fb7cc-xxxbg 1/1 Running 2 (13s ago) 23s
backend-7889fb7cc-n7wkn 1/1 Running 2 (13s ago) 23s
redis-6bdd5575d-w47m7 1/1 Running 0 65s
frontend-59686b6dd5-tn6mz 1/1 Running 0 75s

Po ustabilizowaniu się Podów - liczba skrótów, sprawdzenie skrótu Kot-w-Kapeluszu-2026 (bc45408273d7e1914b741c3407b0b559764f7876), wolumen i przyczyna restartów backendu:

[mateusz@FERDYNAND breach-checker]$ kubectl get pods
NAME READY STATUS RESTARTS AGE
backend-7889fb7cc-n7wkn 1/1 Running 2 (87s ago) 97s
backend-7889fb7cc-xxxbg 1/1 Running 2 (87s ago) 97s
db-858456b4f7-jfvcx 1/1 Running 0 97s
frontend-59686b6dd5-tn6mz 1/1 Running 0 97s
log-77cb494f8d-bxl6x 1/1 Running 0 97s
redis-6bdd5575d-w47m7 1/1 Running 0 97s
[mateusz@FERDYNAND breach-checker]$ kubectl exec deploy/db -- sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT count(\*) FROM leaked_hashes"'
count

---

    89

(1 row)

[mateusz@FERDYNAND breach-checker]$ curl -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}'
{"found":false}

[mateusz@FERDYNAND breach-checker]$ kubectl get pvc,pv
NAME STATUS VOLUME CAPACITY ACCESS MODES STORAGECLASS VOLUMEATTRIBUTESCLASS AGE
persistentvolumeclaim/pgdata Bound pvc-df11138f-c778-40cd-9511-2d9e510e8b3a 1Gi RWO hostpath <unset> 98s

NAME CAPACITY ACCESS MODES RECLAIM POLICY STATUS CLAIM STORAGECLASS VOLUMEATTRIBUTESCLASS REASON AGE
persistentvolume/pvc-df11138f-c778-40cd-9511-2d9e510e8b3a 1Gi RWO Delete Bound default/pgdata hostpath <unset> 98s
[mateusz@FERDYNAND breach-checker]$ kubectl logs backend-7889fb7cc-n7wkn --previous | grep -E 'psycopg2|line [0-9]+, in <module>|conn = connect' | tail -4
conn = connect()
return psycopg2.connect(
File "/usr/local/lib/python3.12/site-packages/psycopg2/**init**.py", line 122, in connect
psycopg2.OperationalError: connection to server at "db" (10.110.177.198), port 5432 failed: Connection refused

Backend był restartowany, bo już przy starcie łączy się z bazą, a baza w tym czasie jeszcze nie przyjmowała połączeń - proces kończył się błędem i kubelet go restartował, aż baza była gotowa. Sonda readiness bazy nie sprawia, że backend czeka: decyduje tylko o tym, czy Service db kieruje ruch do Poda bazy, a Kubernetes nie ma odpowiednika depends_on z Compose - Pody wszystkich Deploymentów startują równolegle i czekać musiałby sam backend (np. ponawiając połączenie albo przez initContainer). Dane zniknęły, bo PVC pgdata jest zapisany w k8s/db.yaml, więc kubectl delete -f k8s/ usunął także PVC, a StorageClass hostpath ma politykę Delete - razem z PVC zniknął PV z plikami bazy, a apply utworzył nowy, pusty wolumen i init.sql wczytał samą próbkę. Ochrona przed tym: trzymać PVC w osobnym manifeście poza katalogiem k8s/, tworzonym raz i nieusuwanym razem z aplikacją, ustawić na PV politykę Retain (kubectl patch pv ... persistentVolumeReclaimPolicy: Retain albo StorageClass z reclaimPolicy: Retain), żeby po usunięciu PVC dysk z danymi został w klastrze.

11.3

Czas odpowiedzi przy poprawnym LOG_URL (dla porównania):

[mateusz@FERDYNAND breach-checker]$ curl -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' -w " czas: %{time_total}s\n"
{"found":true}
czas: 0.013639s
[mateusz@FERDYNAND breach-checker]$ curl -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' -w " czas: %{time_total}s\n"
{"found":true}
czas: 0.013179s

W k8s/config.yaml LOG_URL zmieniony na http://log:5999/log, wdrożony sam ConfigMap, printenv przed i po rollout restart, czas odpowiedzi i logi backendu:

[mateusz@FERDYNAND breach-checker]$ kubectl apply -f k8s/config.yaml
configmap/backend-config configured
[mateusz@FERDYNAND breach-checker]$ kubectl exec deploy/backend -- printenv LOG_URL
http://log:5001/log
[mateusz@FERDYNAND breach-checker]$ kubectl rollout history deployment/backend
deployment.apps/backend
REVISION CHANGE-CAUSE
1 <none>

[mateusz@FERDYNAND breach-checker]$ kubectl rollout restart deployment/backend
deployment.apps/backend restarted
[mateusz@FERDYNAND breach-checker]$ kubectl rollout status deployment/backend
Waiting for deployment "backend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
deployment "backend" successfully rolled out
[mateusz@FERDYNAND breach-checker]$ kubectl exec deploy/backend -- printenv LOG_URL
http://log:5999/log
[mateusz@FERDYNAND breach-checker]$ curl -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' -w " czas: %{time_total}s\n"
{"found":true}
czas: 1.016816s
[mateusz@FERDYNAND breach-checker]$ curl -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' -w " czas: %{time_total}s\n"
{"found":true}
czas: 1.018379s
[mateusz@FERDYNAND breach-checker]$ kubectl logs -l app=backend --tail=5 | grep "log:"
log: usługa niedostępna - odpowiadam bez zapisu próby
log: usługa niedostępna - odpowiadam bez zapisu próby
[mateusz@FERDYNAND breach-checker]$ kubectl rollout history deployment/backend
deployment.apps/backend
REVISION CHANGE-CAUSE
1 <none>
2 <none>

[mateusz@FERDYNAND breach-checker]$ kubectl get deploy backend -o jsonpath='{.spec.template.spec.containers[0].image} {.spec.template.metadata.annotations}{"\n"}'
breach-checker-backend:lab11 {"kubectl.kubernetes.io/restartedAt":"2026-12-18T14:26:50+01:00"}
[mateusz@FERDYNAND breach-checker]$ kubectl exec deploy/backend -- python -c "import requests; requests.post('http://log:5999/log', timeout=1)" 2>&1 | grep '^requests.exceptions'
requests.exceptions.ConnectTimeout: HTTPConnectionPool(host='log', port=5999): Max retries exceeded with url: /log (Caused by ConnectTimeoutError(<HTTPConnection(host='log', port=5999) at 0x7f45caf7e9c0>, 'Connection to log timed out. (connect timeout=1)'))

Przywrócenie poprawnego LOG_URL (http://log:5001/log) i ponowny restart backendu:

[mateusz@FERDYNAND breach-checker]$ kubectl apply -f k8s/config.yaml
configmap/backend-config configured
[mateusz@FERDYNAND breach-checker]$ kubectl rollout restart deployment/backend
deployment.apps/backend restarted
[mateusz@FERDYNAND breach-checker]$ kubectl rollout status deployment/backend
Waiting for deployment "backend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
deployment "backend" successfully rolled out
[mateusz@FERDYNAND breach-checker]$ kubectl exec deploy/backend -- printenv LOG_URL
http://log:5001/log
[mateusz@FERDYNAND breach-checker]$ curl -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' -w " czas: %{time_total}s\n"
{"found":true}
czas: 0.020313s
[mateusz@FERDYNAND breach-checker]$ kubectl logs -l app=log --tail=1
log: {'time': '2026-12-18T13:27:29+00:00', 'hash_prefix': '7c4a8', 'found': True}

Po apply ConfigMap backend miał nadal starą wartość, bo envFrom zamienia klucze ConfigMap na zmienne środowiskowe tylko przy starcie kontenera - działający proces nie dostaje nowych wartości. kubectl rollout restart nie zmienia obrazu, tylko dopisuje do wzoru Poda adnotację kubectl.kubernetes.io/restartedAt; zmiana wzoru tworzy nowy ReplicaSet i nową rewizję, a Pody są wymieniane przez rolling update, bez przerwy w działaniu, i nowe kontenery czytają aktualny ConfigMap. Odpowiedź trwała ok. 1,02 s zamiast ok. 0,013 s, bo backend przy każdym sprawdzeniu wysyła zapis do usługi log z timeout=1: Service log wystawia tylko port 5001, więc połączenie na port 5999 nie jest odrzucane, tylko czeka bez odpowiedzi aż do limitu 1 s, po czym backend łapie wyjątek i odpowiada bez zapisu próby.
