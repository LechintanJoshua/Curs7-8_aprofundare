# Student Directory — proiect initial

Am lucrat proiectul local din arhiva starter si am creat repo-ul de GitHub dupa ce am terminat, am uitat sa fac acel repo.

Proiectul ofera structura initiala a aplicatiei Student Directory si permite obtinerea listei studentilor din exemplul prezentat la curs. Completati cele sase sectiuni marcate `TODO` in cod si raspunsurile din acest fisier, conform enuntului exercitiului si materialelor de curs.

## Instalare si pornire

Utilizati Python 3.10 sau o versiune ulterioara compatibila cu Django 5.2. Verificati versiunea instalata prin comanda `python3 --version` pe macOS/Linux sau `py --version` pe Windows.

Dezarhivati fisierul `student-directory-starter.zip` si deschideti un terminal in directorul care contine folderul extras. Executati comenzile corespunzatoare sistemului de operare. Daca terminalul este deja deschis in folderul `student-directory-starter`, omiteti comanda `cd student-directory-starter`.

macOS / Linux:

```sh
cd student-directory-starter
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py check
python manage.py migrate
python manage.py test students
python manage.py runserver
```

Windows PowerShell:

```powershell
cd student-directory-starter
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py check
python manage.py migrate
python manage.py test students
python manage.py runserver
```

Daca activarea mediului virtual este blocata in PowerShell, omiteti comanda de activare si utilizati `.\.venv\Scripts\python.exe` in loc de `python` in comenzile ulterioare.

Dupa pornirea serverului, deschideti <http://127.0.0.1:8000/api/students/>. Raspunsul trebuie sa contina lista celor doi studenti, in format JSON. Opriti serverul cu Ctrl+C.

Ruta `/` nu este definita in proiect; accesarea adresei <http://127.0.0.1:8000/> returneaza codul HTTP 404.

Datele despre studenti sunt fictive si sunt pastrate in lista Python `STUDENTS`. Comanda `migrate` creeaza tabelele standard Django in baza SQLite. Datele din `STUDENTS` nu sunt salvate in aceasta baza.

Configuratia proiectului si valoarea demonstrativa a parametrului `SECRET_KEY` sunt destinate exclusiv rularii locale.

## Structura proiectului

```text
student-directory-starter/
├── manage.py
├── requirements.txt
├── README.md
├── config/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
└── students/
    ├── __init__.py
    ├── apps.py
    ├── admin.py
    ├── models.py
    ├── migrations/__init__.py
    ├── urls.py
    ├── views.py
    └── tests.py
```

## E1 — Analiza structurii proiectului

Explicati pe scurt, cu propriile cuvinte, rolul fiecarui fisier:

| Fisier | Rol |
| --- | --- |
| `config/settings.py` | Setarile proiectului (aplicatii, baza de date, middleware, DEBUG, ALLOWED_HOSTS). |
| `config/urls.py` | Rutele de baza; tot ce incepe cu `/api/` merge spre `students/urls.py`. |
| `students/urls.py` | Leaga rutele (`students/`, `students/<int:student_id>/`, `health/`) de functiile din `views.py`. |
| `students/views.py` | Functii care raspund la cereri (`student_list`, `student_detail`, `health`) si lista `STUDENTS`. |
| `students/tests.py` | Testele automate care verifica statusurile si JSON-ul returnat. |

Descrieti traseul unei cereri HTTP, de la primirea acesteia de catre aplicatia Django pana la generarea raspunsului:

Cand vine o cerere (ex: `GET /api/students/2/`), trece prin middleware si ajunge in `config/urls.py`. De acolo vede `api/` si trimite in `students/urls.py`, care potriveste `students/<int:student_id>/`, ia `student_id = 2` si cheama `student_detail` din `students/views.py`. Functia cauta studentul si da inapoi un `JsonResponse` (sau `Http404` daca nu il gaseste), iar raspunsul pleaca inapoi la client.

## E2 — Completarea serviciului REST

Completati sectiunile marcate `TODO 1`–`TODO 5` in fisierele `students/views.py` si `students/urls.py`:

| Marcaj | Fisier | Sarcina | Cerinta |
| --- | --- | --- | --- |
| `TODO 1` | `students/views.py` | Permiteti numai cereri GET pentru lista studentilor, folosind decoratorul `require_GET`. | E2.c |
| `TODO 2` | `students/views.py` | Returnati datele studentului solicitat in format JSON, cu codul HTTP 200, sau un raspuns 404 daca studentul nu exista. Utilizati lista `STUDENTS`. | E2.a |
| `TODO 3` | `students/views.py` | Implementati verificarea starii serviciului: codul HTTP 200 si raspunsul JSON `{"status": "ok"}`. | E2.b |
| `TODO 4` | `students/urls.py` | Adaugati ruta pentru obtinerea datelor unui student pe baza identificatorului sau. | E2.d |
| `TODO 5` | `students/urls.py` | Adaugati ruta pentru verificarea starii serviciului, accesibila la `/api/health/`. | E2.d |

In proiectul initial, functiile `student_detail` si `health` returneaza provizoriu codul HTTP 501. Rutele corespunzatoare nu sunt inca definite, astfel incat cererile catre aceste adrese primesc raspunsul 404. Inlocuiti raspunsurile provizorii si adaugati rutele conform cerintelor.

## E3 — Testarea serviciului REST

### Verificarea raspunsurilor HTTP

Verificati cele cinci cereri din tabel. Coloana a doua descrie comportamentul proiectului initial, iar coloana a treia indica rezultatele cerute dupa completarea exercitiului.

| Cerere | In proiectul initial | Dupa completarea exercitiului |
| --- | --- | --- |
| GET `/api/students/` | 200, lista celor doi studenti | 200, lista studentilor |
| GET `/api/students/2/` | 404, ruta nedefinita | 200, datele studentului Radu Ionescu |
| GET `/api/students/999/` | 404, ruta nedefinita | 404, student inexistent |
| GET `/api/health/` | 404, ruta nedefinita | 200, `{"status": "ok"}` |
| POST `/api/students/` prin Django Test Client | 200, metoda nu este inca restrictionata | 405, metoda nepermisa |

Mentineti serverul pornit in primul terminal. Daca l-ati oprit, porniti-l din nou prin comanda `python manage.py runserver`, din folderul proiectului, cu mediul virtual activat. Deschideti un al doilea terminal si executati urmatoarele comenzi pentru cererile GET:

```sh
curl -i http://127.0.0.1:8000/api/students/
curl -i http://127.0.0.1:8000/api/students/2/
curl -i http://127.0.0.1:8000/api/students/999/
curl -i http://127.0.0.1:8000/api/health/
```

Pe Windows, utilizati `curl.exe` in loc de `curl`.

Pentru verificarea cererii POST, accesati folderul `student-directory-starter` in al doilea terminal si activati mediul virtual:

macOS / Linux:

```sh
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Apoi deschideti consola Django:

```sh
python manage.py shell
```

Executati in consola:

```python
from django.test import Client, override_settings

with override_settings(ALLOWED_HOSTS=["testserver"]):
    response = Client().post("/api/students/")
    print(response.status_code)
```

In consola interactiva standard, apasati Enter pe o linie goala pentru a executa blocul. Dupa aplicarea decoratorului `require_GET`, rezultatul trebuie sa fie 405. Inchideti consola prin comanda `exit()`.

Django Test Client nu verifica implicit protectia CSRF. O cerere POST trimisa prin curl poate primi codul 403 din cauza acestei protectii, inainte de executarea functiei care trateaza cererea.

### Testul automat

In `students/tests.py`, completati sectiunea `TODO 6` prin adaugarea unui test pentru `/api/health/`. Testul trebuie sa verifice atat codul HTTP 200, cat si continutul JSON `{"status": "ok"}`.

Din folderul proiectului, cu mediul virtual activat, executati:

```sh
python manage.py test students
```

Proiectul initial contine un singur test, pentru lista studentilor. Acest test este deja implementat; executarea sa cu succes nu confirma indeplinirea celorlalte cerinte.

### Rezultatele verificarilor

Versiunile Python si Django utilizate: Python 3.14.4, Django 6.1.3

Rezultatul executarii testelor automate:

```text
Found 2 test(s).
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
..
----------------------------------------------------------------------
Ran 2 tests in 0.012s

OK
Destroying test database for alias 'default'...
```

Dovezi pentru cele cinci cereri din tabel:

```text
GET /api/students/ -> HTTP/1.1 200 OK | {"items": [{"id": 1, "name": "Ana Popescu", "year": 3}, {"id": 2, "name": "Radu Ionescu", "year": 3}]}
GET /api/students/2/ -> HTTP/1.1 200 OK | {"id": 2, "name": "Radu Ionescu", "year": 3}
GET /api/students/999/ -> HTTP/1.1 404 Not Found
GET /api/health/ -> HTTP/1.1 200 OK | {"status": "ok"}
Client().post("/api/students/") -> 405
```

## E4 — Explicarea solutiei

1. De ce este utilizata metoda HTTP GET pentru obtinerea informatiilor despre studenti?

   Pentru ca `GET` doar citeste date, nu modifica nimic pe server.

2. Care este diferenta dintre `HttpResponse` si `JsonResponse` in Django?

   `HttpResponse` intoarce un raspuns simplu (text sau HTML), iar `JsonResponse` transforma automat un dict sau o lista in JSON si seteaza `Content-Type: application/json`.

3. Cum identifica Django functia care trebuie executata pentru un anumit URL?

   Cauta in `urlpatterns` din `config/urls.py`, intra in `students/urls.py` prin `include()`, ia primul `path` care se potriveste cu URL-ul si apeleaza functia din `views.py` cu parametrii extrasi (ex: `student_id`).

4. De ce este potrivit codul HTTP 404 atunci cand studentul solicitat nu exista?

   Pentru ca `404 Not Found` arata direct ca resursa ceruta (studentul cu id-ul ala) nu exista.

## Declararea utilizarii instrumentelor de inteligenta artificiala

Daca ati folosit instrumente de inteligenta artificiala, precizati care au fost acestea, pentru ce le-ati folosit si cum ati verificat rezultatele, conform fisei disciplinei. Daca nu ati folosit astfel de instrumente, mentionati acest lucru.

Am folosit un asistent AI pentru a ma ajuta cu TODO-urile si verificarea testelor, apoi am verificat local cu `manage.py test` si request-urile pe endpoint-uri.

## Predare

Includeti in arhiva cu rezolvarea individuala codul sursa, fisierul `README.md` cu raspunsurile si rezultatele verificarilor, testele si `requirements.txt`.

Inainte de arhivare, excludeti directoarele `.venv` si `__pycache__`, baza locala `db.sqlite3` si fisierele temporare. Nu includeti parole, token-uri sau chei API.
