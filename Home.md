# Summer Workshop 2025
## Workshop: „Jak dostat data do repozitáře“

1. **Různé způsoby vkládání dat do repozitáře**
   * vyzkoušet si vložení dat přes webový formulář a pomocí REST API
   * porovnat přístupy, vidět rozdíly, výhody a limity.

2. **Využití služby JupyterHub z e-INFRA.CZ**
   * spustit si Jupyter servery a pracovat s připravenými notebooky.

3. **Spolupráce s jazykovými modely**
   * programový kód nevznikl ručně – produkovaly ho jazykové modely ChatGPT, Claude, Gemini
   * ChatGPT stručný, Claude robustní (umí změnit)

4. **Strojová čitelnost dat**
   * osahat si, jak vypadá ta strojová čitelnost

5. **Sdílení zkušeností a zapojení účastníků**
   * máte různé úrovně znalostí – prosím rovnou vstupujte, jsem jednooký mezi vidoucími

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