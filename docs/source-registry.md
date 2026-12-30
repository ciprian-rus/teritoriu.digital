# Registrul inițial al surselor

Stare de discovery la 22 iulie 2026. Nicio resursă nu este promovată doar pentru că endpointul răspunde; pipeline-ul reverifică hostul, redirecturile, tipul real, mărimea și checksumul la fiecare snapshot.

## INS — SIRUTA, an de referință 2025

- Instituție: Institutul Național de Statistică
- Rol: sursă autoritativă pentru clasificarea și codurile SIRUTA; nu este tratată automat ca sursă juridică pentru orice limită geografică
- Dataset: <https://data.gov.ro/dataset/siruta_an-2025>
- API CKAN: <https://data.gov.ro/api/3/action/package_show?id=siruta_an-2025>
- ID resursă: `2a9be5d1-f74f-40f1-b549-b6c6cfcda968`
- URL de descărcare observat: <https://data.gov.ro/dataset/06950cb3-41b7-48b8-91bb-4a329786d178/resource/2a9be5d1-f74f-40f1-b549-b6c6cfcda968/download/siruta_an_2025.csv>
- Licență declarată: CC BY 4.0
- Frecvență descrisă în metodologie: semestrială
- Format declarat: CSV; fișierul observat are semnătură XLSX și trebuie detectat după conținut
- Checksum al fișierului observat: `a073cd565f1c2be2de3fb59f4f131dfae8f0c3ecc858610206927fba89469a41`
- Mărime observată: 1.158.236 bytes
- Structură observată: 16.978 înregistrări și 12 coloane

Rezultate calculate din snapshotul observat:

| Nivel SIRUTA | Înregistrări |
|---|---:|
| județe/București | 42 |
| UAT-uri | 3.181 |
| localități | 13.755 |

Limitări și atenționări:

- 215 valori NUTS sunt goale; contextul NUTS se moștenește numai printr-o regulă documentată, nu prin completarea sursei.
- Verificarea literală a cifrei de control semnalează 77 de coduri; acestea rămân valori oficiale și sunt raportate ca avertismente până la clarificarea metodologiei, nu „corectate” automat.
- Câmpul hash al resursei CKAN este gol; Teritoriu.digital calculează și publică propriul SHA-256.
- Când sursa nu răspunde, execuția eșuează închis și release-ul stabil rămâne neschimbat.

## ANCPI — Unități administrative

- Instituție: Agenția Națională de Cadastru și Publicitate Imobiliară
- Rol: sursă oficială complementară pentru geometrii administrative
- Serviciu: <https://services-eu1.arcgis.com/tt6hwS9xmcvnRjQC/arcgis/rest/services/AU_Unit%C4%83%C8%9Bi_administrative/FeatureServer>
- Licență declarată: CC BY 4.0
- Format accesibil: ArcGIS Feature Service / GeoJSON
- CRS sursă declarat: `Romania_double_stereo`; distribuția web va păstra proveniența și va transforma controlat în EPSG:4326

Discovery-ul inițial a identificat 3.186 geometrii cu coduri regăsite în SIRUTA: 3.180 UAT-uri plus cele 6 sectoare. Codul SIRUTA al municipiului București nu are o geometrie directă în stratul observat. Unirea sectoarelor poate produce o geometrie derivată, marcată explicit ca atare; nu este prezentată drept geometrie furnizată direct de ANCPI.

Licența `CC BY 4.0` a fost confirmată direct din câmpul `licenseInfo` al item-ului ArcGIS Online (proprietar `ancpi_admin`, id `466b7199c19f4904831e14bc7f407af9`), nu presupusă. Pipeline-ul de achiziție (`config/sources/ancpi-reluat-geometries.json`, `packages/pipeline/src/geometry/`, `scripts/acquire-geometries.mjs`) face matching determinist SIRUTA→geometrie cu fallback pe nume scopat pe județ, eșuând închis (fără scriere) la ambiguitate sau la un număr de potriviri sub prag. FeatureServer-ul ANCPI e inaccesibil din sandbox-ul interactiv de dezvoltare al acestui proiect, dar accesul din runner-ele GitHub Actions a fost verificat direct.

34 din cele 3.186 poligoane publicate de ANCPI (confirmat direct contra producției, `gis.ST_IsValid`) sunt geometric invalide (auto-intersecții) — un defect al sursei înseși, nu al pipeline-ului de achiziție, care le stochează neschimbate (`geometry_kind: source`). `scripts/correct-source-geometries.mjs` scrie o corecție tehnică separată (`geometry_kind: source_corrected`, `gis.ST_MakeValid`) fără să înlocuiască rândul original — corecția e etichetată explicit ca atare, nu prezentată drept geometria neschimbată a ANCPI (vezi `docs/public-contract-v1.md`).

## RENNS — Registrul Electronic Național al Nomenclaturii Stradale (verificat, neînregistrat ca sursă)

- Instituție: Agenția Națională de Cadastru și Publicitate Imobiliară (ANCPI), temei HG nr. 777/2016
- Rol candidat: componenta națională existentă pe care propunerea legislativă (`docs/adr/0004-conditional-address-registry-extension.md`) cere să fie valorificată pentru registrul de adresare — nomenclator stradal, identificator CUA (Cod Unic de Adresă)

**Nu e înregistrată mai jos ca sursă activă** — verificare directă (workflow de investigare unică `discover-renns-access.yml`, rulat dintr-un runner GitHub Actions de două ori în 2026-08-17/18, apoi re-rulat o dată în plus la 2026-12-30 pentru a nu trata rezultatul inițial ca etern valabil; șters din `.github/workflows` de fiecare dată după — și-a atins scopul, rezultatul rămâne aici) nu a găsit, nici de data asta, niciun mecanism de acces programatic funcțional. Detaliu și schimbările observate între cele două verificări: `docs/adr/0004-conditional-address-registry-extension.md`.

| Endpoint candidat | Rezultat (2026-12-30, cea mai recentă verificare) |
|---|---|
| `renns.ancpi.ro` (portal + aplicație de consultare) | nu se rezolvă în DNS public |
| `ancpi.ro/en/renns/` | redirect (301) direct la rădăcina site-ului — pagina nu mai există deloc, site ANCPI relansat complet |
| `ancpi.ro` (rădăcină) | homepage reală a noului site; nicio mențiune RENNS vizibilă |
| `geoportal.gov.ro` (metadata INSPIRE) | accesibil acum, dar record-ul specific dă 404 |
| Record INSPIRE UE „Adrese RENNS” | domeniul `inspire-geoportal.ec.europa.eu` nu se mai rezolvă deloc (retras) |

Textele descoperite prin căutare web (servicii WSDL/XML, integrare INSPIRE) fie descriu o arhitectură nemaiexpusă public, fie una accesibilă doar unor consumatori instituționali desemnați explicit, nu descoperibilă anonim. Fail-closed: nicio schemă de adresare nu se ingerează cu date reale până la un răspuns direct de la ANCPI (`renns@ancpi.ro`) care confirmă un mecanism real de acces pentru consumatori ca Teritoriu.digital.

## Surse viitoare

Eurostat/GISCO, actele normative și alte nomenclatoare se adaugă numai după documentarea instituției, rolului, licenței, frecvenței, identificatorilor, limitărilor și regulilor de transformare.
