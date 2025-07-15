# Summer Workshop 2025
## Workshop: „Jak dostat data do repozitáře“

**Délka:** 120 min  

### Cílové repozitáře
* Sandbox Zenodo @ CERN: [sandbox.zenodo.org](https://sandbox.zenodo.org)
* ~~DSpace Demo ([https://demo.dspace.org](https://demo.dspace.org))~~
* ~~Islandora Sandbox ([https://sandbox.islandora.ca](https://sandbox.islandora.ca))~~

**Potřebné prostředí a nástroje (vše web-based):**
* Prohlížeč Brave / Firefox / Chrome
* Webový API klient **Hoppscotch**: [https://hoppscotch.io](https://hoppscotch.io)
* **JupyterHub server** běžící v Metacentru-INFRA.CZ 
---

## Časový harmonogram a aktivity

* Jdeme krok za krokem, máma na to dvě hodiny
---

### Detaily aktivit

1. [**Úvod k API**](1.-Úvod-k-REST-API)

   * Metody: GET, POST, PUT, DELETE
   * Hlavičky: `Content-Type: application/json`, `Authorization: Bearer <token>`

2. [**GET /api/records**](2.-GET-api-records)

   * Načtení záznamů, různé metadatové standardy

3. [**Sandbox Zenodo**](3.-Sandbox-Zenodo)

   * Založení účtu, vytvoření osobního tokenu, vložení záznamu přes UI

4. [**POST /api/records**](4.-POST-api-records)

   * Vytvoření záznamu v sandboxu Zenodo přes REST API, vč. nahrání souboru