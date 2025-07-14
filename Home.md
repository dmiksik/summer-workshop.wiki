# Summer Workshop 2025
## Workshop: „Jak dostat data do repozitáře“

**Délka:** 120 min  

### Cílové repozitáře
* Sandbox Zenodo @ CERN: [sandbox.zenodo.org](https://sandbox.zenodo.org)
* DSpace Demo ([https://demo.dspace.org](https://demo.dspace.org))
* Islandora Sandbox ([https://sandbox.islandora.ca](https://sandbox.islandora.ca))

**Potřebné prostředí a nástroje (vše web-based):**
* Prohlížeč Brave / Firefox / Chrome
* Webový API klient **Hoppscotch**: [https://hoppscotch.io](https://hoppscotch.io)
* **JupyterLab** běžící v JupyterHubu e-INFRA.CZ (pro kick-off notebooky a společné demo)

---

## Časový harmonogram a aktivity

| Čas             | Aktivita                                                                                                                  | Nástroje                                     |
| --------------- | ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| **0–10 min**    | **Úvod do REST API a principu token-based autentizace**<br>Krátce vysvětlíme metody HTTP, JSON a OAuth tokeny.            | Prezentace (slides), JupyterLab              |
| **10–25 min**   | **Generování vlastního API tokenu v InvenioRDM**<br>Každý si v UI vygeneruje personal token (běžné UI, žádná CLI).        | InvenioRDM UI                                |
| **25–40 min**   | **První API volání: načtení existujících záznamů (GET)**<br>Otevřeme Swagger UI a Hoppscotch, pošleme `GET /api/records`. | InvenioRDM Swagger UI, Hoppscotch            |
| **40–60 min**   | **Vytvoření nového záznamu (POST)**<br>Sestavíme JSON payload v Hoppscotch pro `POST /api/records`, spustíme volání.      | Hoppscotch, JupyterLab (notebook s ukázkami) |
| **60–80 min**   | **Nahrání souboru k draftu (PUT/POST file upload)**<br>Vyzkoušíme multipart/form-data v Hoppscotch.                       | Hoppscotch                                   |
| **80–95 min**   | **Totéž v DSpace Demo**<br>Projdeme DSpace REST API: generování tokenu (pokud je potřeba), `POST /rest/submit`, `GET`.    | DSpace API Explorer, Hoppscotch              |
| **95–110 min**  | **Totéž v Islandora Sandbox**<br>Ukažme si, jak Islandora přijímá FOXML/C-model nebo JSON-LD přes REST endpoint.          | Islandora API docs, Hoppscotch               |
| **110–120 min** | **Shrnutí & Q\&A**<br>Projdeme, jak pokročit dál s plánováním vlastních skriptů (Python, R, …), kde najít dokumentaci.    | JupyterLab                                   |

---

### Detaily aktivit

1. [**Úvod k API**](1.-Úvod-k-REST-API)

   * Metody: GET, POST, PUT, DELETE
   * Hlavičky: `Content-Type: application/json`, `Authorization: Bearer <token>`
   * Krátká ukázka v Jupyter notebooku, jak vypadá fetch ve `requests` (Python).

2. [**GET /api/records**](2.-GET-api-records)

   * Otevřít Swagger UI ([https://inveniordm.web.cern.ch/api/](https://inveniordm.web.cern.ch/api/)).
   * Vložit token do “Authorize”, spustit `GET /records`.

3. [**InvenioRDM Token**](3.-Sandbox-Zenodo-Token)

   * V UI /account/settings/applications → Create token → vyber jen `user:email`.
   * Kopie tokenu do schránky.

4. [**POST /api/records**](4.-POST-api-records)

   * Vytvoření minimálního JSON payloadu:

     ```json
     {
       "metadata": {
         "title": "Workshop demo",
         "creators": [{
           "person_or_org": {
             "type":"personal", "given_name":"Jana", "family_name":"Novák"
           },
           "role": { "id": "other" }
         }],
         "resource_type": { "id": "dataset" },
         "publication_date":"2025-07-10"
       }
     }
     ```
   * Odeslání v Hoppscotch, ověření odpovědi.

5. **File upload**

   * Načteme `draft` record ID z odpovědi.
   * V Hoppscotch → POST multipart/form-data → soubor `test.txt`.

6. **DSpace Demo**

   * Vytvoření „workspace item“: `POST /rest/submit/<collection-id>`.
   * Přidání metadata: `PUT /rest/items/<item-uuid>/metadata`.
   * Upload bitstream: `POST /rest/items/<item-uuid>/bitstreams?name=test.txt`.

7. **Islandora Sandbox**

   * Create object: `POST /rest/node` s JSON-FEED.
   * File ingest: `POST /rest/file` endpoint.

8. **Shrnutí**

   * Jak napsat jednoduchý Python skript s `requests`.
   * Odkazy na dokumentaci: OpenAPI spec každého repozitáře.

9. **Náhled na RDF metadata (Gemini doc)**

---

## Doporučené předpřipravené materiály

* **Jupyter notebook** s ukázkami `requests.get`, `requests.post`, a jednoduchou funkcí `upload_file()`.
* **Slide deck** s pouhými definicemi API konceptů.
* **Cheat sheet**: základní CURL a Hoppscotch kroky.

Všechno dostupné v e-INFRA.CZ Git repozitáři (web-based Git + JupyterHub), účastníci nemusí nic klonovat ani instalovat.
