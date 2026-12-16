# Repository & Pubblicazione GitHub Pages

<span class="badge badge-blue">Hosting: GitHub Pages</span>
<span class="badge badge-green">CI/CD: GitHub Actions Ready</span>
<span class="badge badge-amber">Motore: Docsify</span>

In questa pagina sono descritti i riferimenti di progetto e le opzioni per la gestione e configurazione del portale su **GitHub Pages**.

---

## Mappa dei Repository

| Componente | Riferimento | Descrizione |
| :--- | :--- | :--- |
| **PyCanGui Desktop App** | [`https://github.com/GalileoEngineering/GE_PyCAN_GUI`](https://github.com/GalileoEngineering/GE_PyCAN_GUI) | Repository applicazione desktop PySide6 con releases e installer |
| **Portale Documentazione (Questo)** | `ge-cvp5-c-docs` | Sito statico Docsify per GitHub Pages con manuali, specifiche e download |

---

## Opzioni per Modificare l'Indirizzo Web (URL)

L'indirizzo predefinito attuale assegnato da GitHub e:
`https://galileoengineering.github.io/ge-cvp5-c-docs/`

E possibile modificare l'URL in tre modi diversi:

### 1. Ridenominazione del Repository
Se si desidera un percorso differente sotto l'organizzazione (ad esempio `https://galileoengineering.github.io/cvp5-docs/` oppure `https://galileoengineering.github.io/cvp5/`):
- Andare su GitHub nel repository &rarr; **Settings** &rarr; **General**.
- Modificare il nome del repository nel campo **Repository name** e premere **Rename**.
- L'URL di GitHub Pages si aggiornera automaticamente.

### 2. Organizzazione Aziendale
Il sito e i repository risiedono gia nell'organizzazione GitHub **GalileoEngineering** (trasferimento del 16/12/2026). Il vecchio indirizzo `https://gbrgnn.github.io/ge-cvp5-c-docs/` non e piu attivo.

### 3. Utilizzo di un Dominio Aziendale Personalizzato (Custom Domain)
Se Galileo Engineering dispone di un dominio web (ad esempio `galileoengineering.com` o `.it`), e possibile pubblicare il sito sotto un terzo livello aziendale, ad esempio:
`https://cvp5.galileoengineering.it` oppure `https://docs.galileoengineering.it`
- Configurazione: nel repository GitHub &rarr; **Settings** &rarr; **Pages** &rarr; **Custom domain**, inserire il dominio desiderato e configurare il record CNAME sul proprio provider DNS.
