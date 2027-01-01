# Account-Ban / Banned-Keyword Detection (Gaeilge)

🌐 **Languages:** 🇺🇸 [English](../../../../security/BAN_DETECTION.md) · 🇪🇹 [am](../../../am/docs/security/BAN_DETECTION.md) · 🇸🇦 [ar](../../../ar/docs/security/BAN_DETECTION.md) · 🇦🇿 [az](../../../az/docs/security/BAN_DETECTION.md) · 🇧🇬 [bg](../../../bg/docs/security/BAN_DETECTION.md) · 🇧🇩 [bn](../../../bn/docs/security/BAN_DETECTION.md) · 🇧🇦 [bs](../../../bs/docs/security/BAN_DETECTION.md) · 🇨🇿 [cs](../../../cs/docs/security/BAN_DETECTION.md) · 🇩🇰 [da](../../../da/docs/security/BAN_DETECTION.md) · 🇩🇪 [de](../../../de/docs/security/BAN_DETECTION.md) · 🇬🇷 [el](../../../el/docs/security/BAN_DETECTION.md) · 🇪🇸 [es](../../../es/docs/security/BAN_DETECTION.md) · 🇪🇪 [et](../../../et/docs/security/BAN_DETECTION.md) · 🇮🇷 [fa](../../../fa/docs/security/BAN_DETECTION.md) · 🇫🇮 [fi](../../../fi/docs/security/BAN_DETECTION.md) · 🇫🇷 [fr](../../../fr/docs/security/BAN_DETECTION.md) · 🇮🇳 [gu](../../../gu/docs/security/BAN_DETECTION.md) · 🇳🇬 [ha](../../../ha/docs/security/BAN_DETECTION.md) · 🇮🇱 [he](../../../he/docs/security/BAN_DETECTION.md) · 🇮🇳 [hi](../../../hi/docs/security/BAN_DETECTION.md) · 🇭🇷 [hr](../../../hr/docs/security/BAN_DETECTION.md) · 🇭🇺 [hu](../../../hu/docs/security/BAN_DETECTION.md) · 🇦🇲 [hy](../../../hy/docs/security/BAN_DETECTION.md) · 🇮🇩 [id](../../../id/docs/security/BAN_DETECTION.md) · 🇳🇬 [ig](../../../ig/docs/security/BAN_DETECTION.md) · 🇮🇹 [it](../../../it/docs/security/BAN_DETECTION.md) · 🇯🇵 [ja](../../../ja/docs/security/BAN_DETECTION.md) · 🇬🇪 [ka](../../../ka/docs/security/BAN_DETECTION.md) · 🇰🇭 [km](../../../km/docs/security/BAN_DETECTION.md) · 🇮🇳 [kn](../../../kn/docs/security/BAN_DETECTION.md) · 🇰🇷 [ko](../../../ko/docs/security/BAN_DETECTION.md) · 🇱🇹 [lt](../../../lt/docs/security/BAN_DETECTION.md) · 🇱🇻 [lv](../../../lv/docs/security/BAN_DETECTION.md) · 🇮🇳 [ml](../../../ml/docs/security/BAN_DETECTION.md) · 🇮🇳 [mr](../../../mr/docs/security/BAN_DETECTION.md) · 🇲🇾 [ms](../../../ms/docs/security/BAN_DETECTION.md) · 🇲🇹 [mt](../../../mt/docs/security/BAN_DETECTION.md) · 🇲🇲 [my](../../../my/docs/security/BAN_DETECTION.md) · 🇳🇵 [ne](../../../ne/docs/security/BAN_DETECTION.md) · 🇳🇱 [nl](../../../nl/docs/security/BAN_DETECTION.md) · 🇳🇴 [no](../../../no/docs/security/BAN_DETECTION.md) · 🇮🇳 [or](../../../or/docs/security/BAN_DETECTION.md) · 🇮🇳 [pa](../../../pa/docs/security/BAN_DETECTION.md) · 🇵🇭 [phi](../../../phi/docs/security/BAN_DETECTION.md) · 🇵🇱 [pl](../../../pl/docs/security/BAN_DETECTION.md) · 🇵🇹 [pt](../../../pt/docs/security/BAN_DETECTION.md) · 🇧🇷 [pt-BR](../../../pt-BR/docs/security/BAN_DETECTION.md) · 🇷🇴 [ro](../../../ro/docs/security/BAN_DETECTION.md) · 🇷🇺 [ru](../../../ru/docs/security/BAN_DETECTION.md) · 🇱🇰 [si](../../../si/docs/security/BAN_DETECTION.md) · 🇸🇰 [sk](../../../sk/docs/security/BAN_DETECTION.md) · 🇸🇮 [sl](../../../sl/docs/security/BAN_DETECTION.md) · 🇷🇸 [sr](../../../sr/docs/security/BAN_DETECTION.md) · 🇸🇪 [sv](../../../sv/docs/security/BAN_DETECTION.md) · 🇰🇪 [sw](../../../sw/docs/security/BAN_DETECTION.md) · 🇮🇳 [ta](../../../ta/docs/security/BAN_DETECTION.md) · 🇮🇳 [te](../../../te/docs/security/BAN_DETECTION.md) · 🇹🇭 [th](../../../th/docs/security/BAN_DETECTION.md) · 🇹🇷 [tr](../../../tr/docs/security/BAN_DETECTION.md) · 🇺🇦 [uk-UA](../../../uk-UA/docs/security/BAN_DETECTION.md) · 🇵🇰 [ur](../../../ur/docs/security/BAN_DETECTION.md) · 🇺🇿 [uz](../../../uz/docs/security/BAN_DETECTION.md) · 🇻🇳 [vi](../../../vi/docs/security/BAN_DETECTION.md) · 🇳🇬 [yo](../../../yo/docs/security/BAN_DETECTION.md) · 🇨🇳 [zh-CN](../../../zh-CN/docs/security/BAN_DETECTION.md) · 🇹🇼 [zh-TW](../../../zh-TW/docs/security/BAN_DETECTION.md)

---

Scanann OmniRoute freagraí earráide ó sholáthraithe réamhtheachtacha le haghaidh comharthaí a léiríonn go bhfuil
**cuntas marbh go buan** (curtha ar fionraí / díghníomhachtaithe / toirmiscthe de bharr shárú na dTéarmaí Seirbhíse) agus, nuair a
aimsítear meaitseáil, bogann sé an nasc sin isteach i **staid chríochfoirt `banned`** ionas nach
roghnaítear é a thuilleadh le haghaidh iarratas. Seo é a chumraíonn an cárta socruithe
**Slándáil → Eochairfhocail Toirmiscthe** ("Eochairfhocail bhreise a ghníomhaíonn brath
ar chosc buan cuntais. Bíonn na heochairfhocail ionsuite i bhfeidhm i gcónaí.").

Déantar cur síos ar an leathanach seo ar an liosta ionsuite, ar an sreabhadh braite, ar a raon feidhme, ar conas
eochairfhocail shaincheaptha a chur leis go sábháilte, agus ar conas nasc a bhfuil bratach curtha air a athshlánú. Tá an staid
chríochfoirt féin mar chuid den tsamhail athléimneachta — féach
[RESILIENCE_GUIDE](../architecture/RESILIENCE_GUIDE.md) ("Staideanna críochfoirt").

**Foinse na fírinne:** `open-sse/services/accountFallback.ts`
(`ACCOUNT_DEACTIVATED_SIGNALS`, `getMergedBannedSignals()`, `isAccountDeactivated()`),
chomh maith le `open-sse/services/errorClassifier.ts` don aicme fíoraithe neamhchríochfoirt
(`ACCOUNT_VERIFICATION_REQUIRED_SIGNALS` / `isAccountVerificationRequired()`) agus don
bhrainse 403 a úsáideann í.

## Insuite i eochairfhocail

Bíonn feidhm i gcónaí ag na 7 bhfotheaghrán seo (cás-íogair), beag beann ar aon liosta saincheaptha:

```
account_deactivated
account has been deactivated
account has been disabled
your account has been suspended
this account is deactivated
this service has been disabled in this account for violation    (Antigravity)
this service has been disabled in this account                  (Antigravity)
```

> Forbraíonn an liosta seo de réir mar a athraíonn soláthraithe foclaíocht an toirmisc. Is é `ACCOUNT_DEACTIVATED_SIGNALS` in `open-sse/services/accountFallback.ts` an chóip údarásach; déan an bloc thuas mar léargas.

### Ní toirmeasc: leideanna fíorúcháin inghníomhaithe ag an oibreoir

`verify your account to continue`** a bhíodh** sa liosta thuas. Ní comhartha toirmisc é agus tá cónaí air anois i `ACCOUNT_VERIFICATION_REQUIRED_SIGNALS`, a aicmítear mar `PROJECT_ROUTE_ERROR` in-aisghabhála seachas an nasc a chríochnú.

Google Cloud Code / Antigravity cuir ar ais mar `403 VALIDATION_REQUIRED`. Tá sé** neamhbhuan agus tinte ar chuntais shláintiúla, lánchuóta** — tomhaiste ar imscaradh beo (2026-09-25, `proxy_logs`): chuir nasc Antigravity amháin 33 de na 403anna seo ar ais taobh istigh de 10 nóiméad agus d'fhan sé `active`, agus cuireadh cosc buan ar nasc siblín a raibh 100 % dá chuóta ar na 17 bhfuinneog aige ar fad ag a** singil** aon. Ba é an t-aon difríocht a bhí ann ná an iarracht a tharla le freastal.

Tá tábhacht leis an idirdhealú toisc go bhfuil meaitseáil teirminéil `permanent: true` (fuascailt 1 bliana, ní aisghabhann go huathoibríoch), ach glanann an t-oibreoir leid fíoraithe i mbrabhsálaí. Agus an frása ar an liosta toirmisc á choinneáil, rinne an brainse néalchód in-aisghabhála 403 i `classifyProviderError` dosroichte don fhoclaíocht seo, toisc go ndéantar `accountDeactivated` a mheas ar dtús — agus mar sin níorbh fhéidir an t-aisghabháil bealach tionscadail a cuireadh leis le haghaidh Gemini Code Assist in [#868](https://github.com/cheaper-inference/OmniRoute/pull/868) agus [#6452](https://github.com/cheaper-inference/OmniRoute/pull/6452) a rith.

Trí in aice,** leithleach** tá táblaí comharthaí _not_ mar chuid de bhrath toirmiscthe eochairfhocail:

- `CREDITS_EXHAUSTED_SIGNALS` — billing/quota laghdaithe (`insufficient_quota`, `credit_balance_too_low`, `payment required`, … ) críochfort → `credits_exhausted`.
- `OAUTH_INVALID_TOKEN_SIGNALS` —** neamh-teirminéal** ; is féidir athnuachan comhartha a ghnóthú.
- `ACCOUNT_VERIFICATION_REQUIRED_SIGNALS` —** neamh-teirminéal** ; ní mór don oibreoir an cuntas a athfhíorú in aghaidh an tsrutha. Cónaíonn sé i `open-sse/services/errorClassifier.ts` (cónaíonn an bheirt eile i `accountFallback.ts`). Féach an chuid thuas.

Nóta: frásaí coitianta neamhbhuan cosúil le**`rate limit`** / `429` láimhseálann an cosán ráta-teorainn / nasc-fuaraithe agus tá siad** nach bhfuil** comharthaí toirmeasc.

## Sreabhadh braite

```
upstream error response
  → body stringified + lowercased
  → isAccountDeactivated(body):
      a custom keyword anywhere in the body   [substring match]
      or a built-in keyword outside quotes, in a body that is not an HTML page
  → match?
      → connection testStatus = "banned"      (permanent — 1-year cooldown, never auto-recovers)
      → if setting `autoDisableBannedAccounts` is on and `autoDisableBannedScope`
        includes this connection (`all`, or `subscription` for OAuth/cookie/session)
        → also isActive = false. Prepaid API keys stay active when scope is
        `subscription`.
      → connection is skipped during account selection (combo QUOTA_BLOCKING statuses)
```

- Is é an cluiche a** fotheaghrán cás-íogair** cuardach ar an bhfreagra** comhlacht** (`isAccountDeactivated`, `accountFallback.ts`).
- A** ionsuite** ní áirítear eochairfhocal ach i bhfocail an tsoláthraí féin. Tagann leathanach HTML ó seachfhreastalaí nó CDN os comhair an tsoláthraí, mar sin ní fíorasc é. Níl eochairfhocal nach ndéanann an earráid ach athuair idir comharthaí athfhriotail (`Unknown value: '...'`) ná ceann amháin ach an oiread.** Saincheaptha** níl aon eisceacht ag eochairfhocail.
- Tinte an críochfort buan `banned` ar chomhlacht comharthaí toirmisc ag aon stádas HTTP** seachas 408, 429 agus 5xx** (ní cosc é stádas neamhbhuan a luann ach frása toirmeasc), via `markAccountUnavailable` → `checkFallbackError`. An níos cúinge**`deactivated`** lipéad scríofa ag an cosán inlíne `chatCore.ts` ar**HTTP 401/403** (rangaithe trí `classifyProviderError` → `ACCOUNT_DEACTIVATED`) nuair nach bhfuil aon eochracha API spártha ag an nasc agus nuair a mhúchtar an socrú thuas é. Agus é á leagan amach, nó lasmuigh dá scóip, scríobhann an cosán sin `banned` agus fágann sé `isActive` mar atá sé. Tabhair faoi deara go scríobhann an cosán `markAccountUnavailable()` stádas teirminéil _different_ —**`expired`** — don chomhartha `ACCOUNT_DEACTIVATED` céanna (trí `resolveTerminalConnectionStatus`), agus mar sin is féidir leis an gcosc céanna dromchla mar `deactivated` nó `expired` ag brath ar an gcosán a láimhseáil an freagra. (Deir an trácht cód níos sine "nuair a bhíonn na teaghráin seo i gcorp 401" — a thugann béim ar an iompar reatha.)
- Tá nasc `banned` eisiata ón roghnú gach áit a ndéantar stádas teirminéil a scagadh (`isTerminalConnectionStatus`, teaglama `QUOTA_BLOCKING_CONNECTION_STATUSES`).

## Is é an raon — atá ag na soláthraithe a scanadh

**Gach soláthraí.** Ritheann an tseiceáil sa phíblíne láimhseála earráidí cineálach go sreabhann gach iarratas in aghaidh an tsrutha ar theip air trí — atá sé** nach bhfuil** gated to OAuth/subscription scríobairí. Is é an staid chríochfoirt mar thoradh air in aghaidh** nasc** , ní in aghaidh an tsoláthraí.

É sin ráite, tá na _strings_ ionsuite dírithe i dtreo soláthraithe subscription/OAuth a bhfuil fíor-riosca toirmisc acu (ChatGPT Web Codex, Claude Web, Codex, Muse Spark, Antigravity). Ní dhéanfaidh soláthraí eochair-API an brathadóir a thurais ach amháin má tá ceann de na fotheaghráin ina chorp earráide.

rialaíonn `autoDisableBannedScope` (`all` | `subscription`, `all` réamhshocraithe ) cibé an iompaíonn meaitseáil `isActive=false` freisin . Ciallaíonn `subscription` suíocháin ar nós logáil isteach (síntiúis íoctha agus cuntais in aisce, lena n-áirítear seisiúin fianán gréasáin). Taifeadann sé `testStatus=banned` fós le haghaidh eochracha API réamhíoctha ach fágtar sa linn ródaithe iad. Tá an dearadh durable sáraithe in aghaidh an tsoláthraí agus in aghaidh an chuntais; is é an enum domhanda an chéad ghearradh.

Le `autoDisableBannedAccounts` as (an réamhshocrú), nó lasmuigh den raon feidhme, coinníonn cuntas diúltaithe `isActive=true`. Ní fhaigheann sé trácht ar bith go fóill, toisc go n-eisiann an stádas `banned` amháin é ón roghnú, agus ní dhéanann an tástáil dintiúr-shláinte thréimhsiúil é a scipeáil: ní chruthaíonn tástáil inchreidte pasála gur ardaigh an in aghaidh an tsrutha an diúltú. Na poist chúlra a ghlaonn an réamhtheachtacha ar a gcuid féin (sionc múnla, seiceáil sláinte múnla, pings cuóta agus wakeups, creidmheasanna athshocrú, seiceáil laethúil-i) skip cuntas `banned` chomh maith. Ní thagann athnuachan chomhartha, tástáil nasctha ar theip air nó fuarú nua in ionad an stádais `banned` do chuntais a fágadh air.

## Eochairfhocail shaincheaptha coisc

Cuir eochairfhocail leis nó bain iad faoi **Slándáil → Eochairfhocail Choisc**
(coinnítear iad mar an socrú domhanda `customBannedSignals` trí
`PATCH /api/settings`). **Cuirtear leis** an liosta ionsuite iad — ní chuirtear
ina ionad é riamh — agus athlódáiltear iad gan atosú nuair a shábháiltear iad
(agus ag am tosaithe) trí `setCustomBannedSignals()`. Tá teorainn 200 carachtar
le gach eochairfhocal; níl aon teorainn le fad an eagair.

**⚠ Baol deimhneach bréagach — roghnaigh frásaí sonracha.** Is meaitseáil
amhfhothéacs é an brath ar chorp iomlán an fhreagra, agus tá meaitseáil
**buan** (tréimhse mharana 1 bhliain, aisghabháil láimhe). D’fhéadfadh
eochairfhocal leathan nasc atá breá sláintiúil a chosc:

- **Dona:** `quota`, `limit`, `error`, `denied` — bíonn siad le feiceáil i mórán
  earráidí sealadacha.
- **Maith:** abairtí iomlána coisc, m.sh. `your account has been suspended for`,
  `account permanently banned`, `violation of our terms`.

Roghnaigh an frása gan débhrí is faide a sheolann an soláthraí ar ais i gcás
fíorchoisc. Mura bhfuil tú cinnte, breathnaigh ar `lastError` an naisc ar dtús,
ansin cuir an fhoclaíocht chruinn leis.

## Nasc bratach á aisghabháil

Deir críochfoirt `banned` / `deactivated`** riamh auto-ghnóthú** (tá siad eisiata ón tic réamhghníomhach-aisghabhála — ní fhaigheann ach fuaraitheoirí `unavailable` ina n-aonar). Caithfidh oibreoir iad a ghlanadh go sainráite:

1. **Déan an nasc a thástáil arís** — an painéal** Tástáil** gníomh (`POST /api/providers/{id}/test`); athshocraíonn taiscéalaí rathúil `testStatus` go `active` agus glanann sé na réimsí earráide.
2. **Dintiúir a athfhíordheimhniú / a chur in eagar** — do sholáthraithe OAuth, sínigh isteach arís; do sholáthraithe API-eochair, sábháil eochair nua. Soláthraí create/import bealaí socraithe `isActive = true`. Ní ghlanann athnuachan chomhartha amháin cuntas a fágadh ar siúl.
3. **Athchumasaigh an nasc** — má dhíchumasaítear go huathoibríoch tacar `isActive = false` (scope `all`, nó `subscription` le haghaidh nasc OAuth/cookie/session ), scoránaigh ar ais air tar éis duit an cuntas a shocrú. Má fágadh an cuntas ar siúl, scoránaigh de agus air arís. Ar bhealach nó dhó, féadfaidh an chéad tástáil inchreidte thréimhsiúil eile an stádas a ghlanadh, ach amháin ar chuntais Chódála Kimi, nach nglanann aon tástáil nasctha a ndiúltuithe.

Níl aon chnaipe ar leith "bratach cosc soiléir" — Is é an aisghabháil a ath-thástáil, a ath-údarú, nó a ath-chumasú, ag teacht leis an riail ghinearálta críochfoirt-stáit i [RESILIENCE_GUIDE](../architecture/RESILIENCE_GUIDE.md).

## Leithlisiú promhaidh (tástáil uile samhlacha)

Ní bhaineann **teip de bhunadh promhaidh** (seoltaí tástála uile samhlacha /
seiceála sláinte a ritheann laistigh de `runAsProbe`) nasc den linn riamh
(#9817): **taifeadtar ar mhaithe le hinfheictheacht í** (`last_error`,
`last_error_type`, `error_code`, `last_error_at`) ach seachnaítear **gach**
athrú ródaithe — tréimhsí marana, stádas teirminéil (`banned` / `deactivated` /
`credits_exhausted`), frithdhúnadh de réir samhla, scoradán ciorcaid an
tsoláthraí, taisce cuóta 5 nóiméad, athnuachan comhartha OAuth agus díchumasú
uathoibríoch. Ní dhíghníomhachtaíonn ach teip ar chonair fíoriarratais. Is í an
earráid thaifeadta a chuireann cuntas marcáilte in iúl ar an deais agus é fós
ag freastal tráchta.

Is é `shouldIsolateProbeFailures()` an t-aon phointe cinnteoireachta
(`src/shared/utils/probeOrigin.ts`), agus téann **gach** láthair i gcomhairle
leis a d’fhéadfadh staid ródaithe a athrú mar gheall ar theip de bhunadh
promhaidh:

- `markAccountUnavailable` (`auth.ts`) — taifead amháin (`lastError` mar
  amhthéacs, `lastErrorType`, `errorCode`, `lastErrorAt`; **gan**
  `backoffLevel` d’aon ghnó, mar spreagfadh sé sin an meath uathoibríoch ag am
  roghnúcháin agus scriosfadh sé an taifead)
- `maybeAutoDisableBannedAccount` — gan díchumasú uathoibríoch
- `chatCore` — FORBIDDEN, ACCOUNT_DEACTIVATED, QUOTA_EXHAUSTED (taifead amháin,
  gan `credits_exhausted` teirminéil), GEO_BLOCKED (gan eisiamh 24h),
  MODEL_NOT_FOUND (gan `lockModel`), cúltaca uainíochta cuntais codex 429
  (gan `markCodexScopeRateLimited`, gan `rate_limited_until` marthanach, gan
  cleamhnas seisiúin a ghlanadh), `persistCodexQuotaState` (gan staid chuóta a
  scríobh, gan an taisce a neamhbhailíochtú), `recordKeyHealthStatus`
  (ní bhaintear leis an rothlóir sláinte eochrach)
- Athnuachan OAuth — idir an athnuachan réamhghníomhach i mbonn an
  fhorghníomhaitheora (`base.ts` `execute()`, gan uainíocht chomhartha
  athnuachana a ídiú) agus an chonair fhrithghníomhach 401/403 in `chatCore`
  (gan díghníomhachtú `expired`)
- `chat.ts` — ní dhíghrádaítear riamh scoradán ciorcaid an tsoláthraí ná an
  taisce cuóta 5 nóiméad (`markAccountExhaustedFrom429`)

Is í an earráid thaifeadta a chuireann cuntas marcáilte in iúl ar an deais agus
é fós ag freastal tráchta. Tabhair faoi deara: stórálann an taifead promhaidh
an téacs earráide **amh** (gan slisniú), murab ionann agus ciorrú
`slice(0,100)` na fíorchosáin.

Is féidir le hoibreoirí a úsáideann tástáil uile mar uirlis chothabhála an
t-iompar stairiúil a athbhunú (áirítear an promhadh mar fhíorghiniúint) trí
cheachtar díobh seo:

- an socrú `probeCanDisable` (`POST /api/settings` le
  `{"probeCanDisable": true}`, nó eagarthóireacht dhíreach DB ar `key_value`), nó
- bratach ghné **`PROBE_CAN_DISABLE=true`** (sárú env nó DB; tá tosaíocht aige
  ar an socrú).

Slán ar theip: má chaitheann cuardach na brataí nó na socruithe eisceacht,
fanann an leithlisiú AR SIÚL.

## Comhaid foinse

| Ábhar                                        | Comhad                                                                                                        |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Táblaí comharthaí + meaitseáil               | `open-sse/services/accountFallback.ts`                                                                        |
| Críochnú / marthanacht                       | `src/sse/services/auth.ts` (`markAccountUnavailable`, `resolveTerminalConnectionStatus`, `clearAccountError`) |
| Raon an uathdhíchumasaithe                   | `src/shared/utils/autoDisableBanned.ts`, `src/sse/services/autoDisableBannedAccount.ts`                       |
| Aicmiú inlíne                                | `open-sse/handlers/chatCore.ts`, `open-sse/services/errorClassifier.ts`                                       |
| Eisiamh ón athshlánú stáit deiridh           | `src/lib/quota/connectionRecovery.ts`                                                                         |
| Lódáil eochairfhocal saincheaptha ag am rite | `src/lib/config/runtimeSettings.ts` (`setCustomBannedSignals`)                                                |
| Comhéadan úsáideora na socruithe             | `src/app/(dashboard)/dashboard/settings/components/SecurityTab.tsx`                                           |
