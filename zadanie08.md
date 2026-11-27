1.

Nieudane uruchomienie (build-frontend): https://github.com/is-finite/breach-checker/actions/runs/44745896498
Błąd htmlhint z logu:

```
#13 0.196    /site/index.html
#13 0.196       L14 |        <h1>Breach Checker
#13 0.196                    ^ Tag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 14. (tag-pair)
#13 0.196
#13 0.198 Scanned 1 files, found 1 errors in 1 files (16 ms)
#13 ERROR: process "/bin/sh -c htmlhint index.html" did not complete successfully: exit code: 1
------
 > [lint 5/5] RUN htmlhint index.html:
0.183
0.196    /site/index.html
0.196       L14 |        <h1>Breach Checker
0.196                    ^ Tag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 14. (tag-pair)
0.196
```

Udane uruchomienie: https://github.com/is-finite/breach-checker/actions/runs/44746044146

We wcześniejszej wersji pipelineu pobierany był wyłącznie obraz backendu, a frontend był budowany lokalnie przez docker compose dopiero podczas weryfikacji. Teraz oba joby budują i publikują obrazy produkcyjne do rejestru, a verify przez docker-compose.ci.yml pobiera i uruchamia dokładnie te same obrazy, które trafią na produkcję.

2.

Nieudane uruchomienie (verify): https://github.com/is-finite/breach-checker/actions/runs/45991715511

Udane uruchomienie: https://github.com/is-finite/breach-checker/actions/runs/45992066889

We wcześniejszej wersji pipelineu tag latest był nadawany od razu w jobie build-and-push, więc zepsuty obraz z 127.0.0.1 dostawał latest jeszcze przed weryfikacją. Teraz joby budujące publikują tylko tag skrótu commita, a latest nadaje dopiero promote po udanym verify, więc po nieudanym uruchomieniu latest backendu dalej wskazywał na ostatni działający obraz z commita c1a63ad. Ktoś, kto pobiera obraz bez podawania tagu, dostaje latest, więc pobiera sprawdzoną wersję zamiast zepsutej.

3.

Wynik poleceń po zmianie widoczności obu pakietów na publiczną, bez logowania:

```
mateusz@FERDYNAND:~/Pulpit/breach-checker$ docker logout ghcr.io
Removing login credentials for ghcr.io
mateusz@FERDYNAND:~/Pulpit/breach-checker$ docker pull ghcr.io/is-finite/breach-checker-backend:latest
latest: Pulling from is-finite/breach-checker-backend
02010b712c9a: Pulling fs layer
02010b712c9a: Pull complete
ada94f241023: Pull complete
8cbfcbda105d: Pull complete
83a14706aa6d: Pull complete
1104eb0e3dd4: Pull complete
286d8c291daa: Pull complete
e3e428093f5e: Pull complete
30cf67d7101c: Pull complete
Digest: sha256:43779e55919b52b851d79c8ba80f1ecfa00512ae65bb603cdaaca17ffac5a90d
Status: Downloaded newer image for ghcr.io/is-finite/breach-checker-backend:latest
ghcr.io/is-finite/breach-checker-backend:latest
mateusz@FERDYNAND:~/Pulpit/breach-checker$ docker pull ghcr.io/is-finite/breach-checker-backend:$(git rev-parse HEAD)
ecd5c2ae90695b412dd12ce351efa23c172b52e6: Pulling from is-finite/breach-checker-backend
Digest: sha256:43779e55919b52b851d79c8ba80f1ecfa00512ae65bb603cdaaca17ffac5a90d
Status: Downloaded newer image for ghcr.io/is-finite/breach-checker-backend:ecd5c2ae90695b412dd12ce351efa23c172b52e6
ghcr.io/is-finite/breach-checker-backend:ecd5c2ae90695b412dd12ce351efa23c172b52e6
mateusz@FERDYNAND:~/Pulpit/breach-checker$ docker images --digests ghcr.io/is-finite/breach-checker-backend
REPOSITORY                                 TAG                                        DIGEST                                                                    IMAGE ID       CREATED         SIZE
ghcr.io/is-finite/breach-checker-backend   ecd5c2ae90695b412dd12ce351efa23c172b52e6   sha256:43779e55919b52b851d79c8ba80f1ecfa00512ae65bb603cdaaca17ffac5a90d   43779e55919b   6 minutes ago   210MB
ghcr.io/is-finite/breach-checker-backend   latest                                     sha256:43779e55919b52b851d79c8ba80f1ecfa00512ae65bb603cdaaca17ffac5a90d   43779e55919b   6 minutes ago   210MB
mateusz@FERDYNAND:~/Pulpit/breach-checker$ docker push ghcr.io/is-finite/breach-checker-backend:latest
The push refers to repository [ghcr.io/is-finite/breach-checker-backend]
83a14706aa6d: Layer already exists
30cf67d7101c: Layer already exists
286d8c291daa: Layer already exists
e3e428093f5e: Layer already exists
ada94f241023: Layer already exists
1104eb0e3dd4: Layer already exists
02010b712c9a: Layer already exists
b61b769d3f22: Layer already exists
8cbfcbda105d: Layer already exists
latest: digest: sha256:43779e55919b52b851d79c8ba80f1ecfa00512ae65bb603cdaaca17ffac5a90d size: 2199
```

Push pod tag, którego nie ma jeszcze w rejestrze:

```
mateusz@FERDYNAND:~/Pulpit/breach-checker$ docker tag ghcr.io/is-finite/breach-checker-backend:latest ghcr.io/is-finite/breach-checker-backend:bez-tokenu
mateusz@FERDYNAND:~/Pulpit/breach-checker$ docker push ghcr.io/is-finite/breach-checker-backend:bez-tokenu
The push refers to repository [ghcr.io/is-finite/breach-checker-backend]
286d8c291daa: Layer already exists
83a14706aa6d: Layer already exists
30cf67d7101c: Layer already exists
e3e428093f5e: Layer already exists
ada94f241023: Layer already exists
1104eb0e3dd4: Layer already exists
8cbfcbda105d: Layer already exists
02010b712c9a: Layer already exists
b61b769d3f22: Layer already exists
error from registry: unauthenticated: User cannot be authenticated with the token provided.
```

Oba tagi, latest i skrót commita ecd5c2a, mają ten sam digest sha256:43779e..., więc wskazują na dokładnie ten sam obraz, a tag jest tylko etykietą przypiętą do tej zawartości. Pull zadziałał bez logowania, bo pakiet jest publiczny i odczyt nie wymaga tokenu, natomiast push pod nowy tag bez-tokenu zakończył się błędem unauthenticated, bo zapis do rejestru zawsze wymaga tokenu z zakresem write:packages, do czego służył token w kroku 1. Push latest przeszedł tylko pozornie, bo Docker z magazynem containerd sprawdził w rejestrze, że latest wskazuje już na ten sam digest, i niczego nie wysłał, więc prawo zapisu nie było potrzebne.
