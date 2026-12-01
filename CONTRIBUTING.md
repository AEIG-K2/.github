# 🤝 Guia de col·laboració · AEiG K-2

Gràcies per donar un cop de mà! Aquesta guia val per a tots els repos de l'organització.

## 1. Abans de començar

- Totes les tasques viuen al **Project [Web K-2](https://github.com/orgs/AEIG-K2/projects/1)**.
- Si no hi ha tasca, obre un **issue** amb la plantilla que toqui.
- Assigna't l'issue perquè tothom sàpiga que hi estàs treballant.

## 2. Branques

`main` és sempre la versió bona. Mai es treballa directament a `main`.

| Prefix | Quan | Exemple |
|---|---|---|
| `feat/` | Funcionalitat o pàgina nova | `feat/pagina-unitats` |
| `fix/` | Arreglar un error | `fix/enllac-documents` |
| `contingut/` | Textos, fotos, documents | `contingut/faq-families` |
| `disseny/` | Colors, estils, maquetes | `disseny/paleta-v2` |
| `docs/` | Documentació | `docs/guia-desplegament` |

## 3. Commits

Fem servir [Conventional Commits](https://www.conventionalcommits.org/ca/) en català:

```
feat: afegeix la pàgina de les unitats
fix: corregeix l'enllaç a l'autorització d'imatge
contingut: actualitza les dates del campament
docs: explica com publicar la web
```

## 4. Pull Requests

1. Omple la plantilla de PR (què canvia, com provar-ho, captures si és visual).
2. Enllaça l'issue amb `Tanca #12`.
3. Cal **1 revisió aprovada** per fer merge.
4. Fem **squash and merge** perquè l'historial quedi net.

## 5. Normes d'or

- 🔐 **Cap foto d'infants ni dades personals** als repos. Mai.
- 🌍 Tot en **català**: codi comentat, textos i documentació.
- 🧹 Noms de fitxers en minúscules i amb guions: `fitxa-salut.pdf`.
- 💬 Dubtes al grup de WhatsApp o en un comentari a l'issue.
