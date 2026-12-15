# Find Siemens time-current curves

## Check EKX first

1. Search the built-in and workspace catalogues for the exact order code. Verify the returned
   part number, pole count, trip rating and curve. A search for HQR23B100 previously returned
   HQR23B200, a different rating. Reuse a matching reviewed curve when it covers the request.
2. For North American breakers, check [Siemens EasyTCC](https://sandy.compas.siemens-info.com/where-can-i-find-time-current-curves-for-wl-circuit-breakers_4521.html).
   If the workspace already has the library, use `GET /api/v1/catalog-builds/easytcc` with
   `catalog:read` and the required workspace access. See the [EKX import guide](https://joinekx.com/docs/api/catalog-builds)
   for setup and table queries. Check the order code against [SpeedFax section 7, PDF pages 29 and 40](https://support.industry.siemens.com/cs/attachments/110007400/SF-17-Sect-07-ALL-web1.pdf#page=29).
3. Use the browser steps below when a drawing is needed, including when the user requested
   the PDF itself. Raw EasyTCC tables require review before use. These three built-in EasyTCC
   bands establish operating times only. They do not establish total clearing time.

| Three-pole part | Family and style | Trip | EasyTCC S20250402 frame row |
|---|---|---:|---:|
| B390HH | EQ Frame - Rev, HBL 3P | 90 A | 5057 |
| B3100HH | EQ Frame - Rev, HBL 3P | 100 A | 5047 |
| HQR23B100 | QR Frame, HQR2 | 100 A | 5228 |

For example, append `?table=Breaker_TMTFrameCurves&field=FrameSizeID&value=5057` to the
EasyTCC endpoint. The older EQ Frame and the two-pole B290HH00S01 have different applicability.

## Find the original PDF in a browser

On 13 December 2026 a plain server request returned **HTTP 403**. The public Siemens support
search worked in a fresh browser session. Start there even if **Documents & Downloads** on
SiePortal is empty. Skip scripted HTTP retries.

1. Open [Siemens Industry Online Support initialization](https://support.industry.siemens.com/webbackend/api/Initialization/InitializeClient?region=ww&language=en&networks=Internet)
   in a normal browser. Keep the same session for the following links. The responses are JSON.
2. If you know the numeric document ID, skip to step 3. Otherwise open the
   [model search](https://support.industry.siemens.com/webbackend/api/GlobalSearch/SearchDocuments?language=en&region=ca&networks=Internet&%24search=3VA6580&%24top=100).
   Replace `3VA6580` with the model prefix, dropping `US2:`. For manuals also try the quoted
   order code and the US region. Inspect `Documents` for `Type=Characteristic`, `Title` and
   `ForProductsText`. Narrow the query when `HitCount` exceeds the number returned. Distinguish
   tripping drawings from let-through and I²t plots.
3. Open [document metadata](https://support.industry.siemens.com/webbackend/api/DocumentContents/DetailedDocument?localeGroupId=109780078&language=en&networks=Internet&region=ca)
   with the selected `LocaleGroupId`. Resolve `PdfLink` against `https://support.industry.siemens.com`.
   Open that exact HTTPS attachment in the browser. Siemens may redirect to
   `https://cache.industry.siemens.com`. A guessed filename can return 410.
4. Verify the original bytes start with `%PDF-` and match `FileSizeInBytes`. Record the SHA-256,
   parse the page count and inspect the drawing, revision, trip unit, poles, rating and conditions.
   The example above returned [3VA6580 ETU350 800 A DS02](https://support.industry.siemens.com/cs/attachments/109780078/pdf_245aUD_02_I-t_3VA6580_Jim-ETU350_LSI_800A_202304181148219824.pdf),
   document `109780078`, 460,920 bytes. Retrieval alone does not approve a curve.

If the browser also returns 403, a sign-in page or a bot check, stop that request. Keep TLS
verification on and cookies in the browser. Check other public Siemens publications or a
distributor copy with the same title, document number and revision. Ask for an attachment only
if the required original is still missing. State which source and step failed.

## Verified example

Document `109824381`, drawing `L1V30040333880A DS01`, returned:

`/cs/attachments/109824381/880aUD_01_I-t_3VA5235_TM210_LI_35A_3pol_202309131047131146.pdf`

The original was one page, 297,669 bytes, SHA-256
`0490e9afda4c33f31a2ad303958ec55a3965ec5e2f32dcb0ccab27ae62b5ae57`.
It explicitly labels a 35 A rating and 400 A instantaneous pickup with ±20% pickup tolerance.
These are facts for that drawing, not defaults for other Siemens breakers. When discussing a
conflict, distinguish rated current from instantaneous pickup and frame size.

## Verified instantaneous-only example

Searching `3VA5440` returned both document `109773565` (UL amperes-axis plot, drawing
`L1V30040333913ADS01`) and `109770981` (multiplier-axis plot, drawing `L1V30040332913A DS02`) for
`3VA5440- . MH`, TM120M1. The UL PDF explicitly identifies three poles, a 600 A frame, 400 A trip
rating, HLAP/CLAP applicability, and instantaneous pickup 2400–4800 A in 400 A steps with ±20%
tolerance. Its gray instantaneous band distinguishes minimum tripping time from maximum clearing
time. The descending high-time trace is explicitly a **damage curve**, requiring upstream overload
protection; it must not become a thermal trip curve merely because the document title says
tripping characteristics.

The original UL PDF was 332,422 bytes, SHA-256
`9c3ca6c2e93cfc03db55327b281553dea47c7fd571e9dce7b413c61dbdb270ae`, returned as:

`/cs/attachments/109773565/pdf_913rUD_01_I-t_3VA5440_TM120M1_I_400A_201912031332243302.pdf`
