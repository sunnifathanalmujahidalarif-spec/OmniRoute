# Account-Ban / Banned-Keyword Detection (Türkçe)

🌐 **Languages:** 🇺🇸 [English](../../../../security/BAN_DETECTION.md) · 🇪🇹 [am](../../../am/docs/security/BAN_DETECTION.md) · 🇸🇦 [ar](../../../ar/docs/security/BAN_DETECTION.md) · 🇦🇿 [az](../../../az/docs/security/BAN_DETECTION.md) · 🇧🇬 [bg](../../../bg/docs/security/BAN_DETECTION.md) · 🇧🇩 [bn](../../../bn/docs/security/BAN_DETECTION.md) · 🇧🇦 [bs](../../../bs/docs/security/BAN_DETECTION.md) · 🇨🇿 [cs](../../../cs/docs/security/BAN_DETECTION.md) · 🇩🇰 [da](../../../da/docs/security/BAN_DETECTION.md) · 🇩🇪 [de](../../../de/docs/security/BAN_DETECTION.md) · 🇬🇷 [el](../../../el/docs/security/BAN_DETECTION.md) · 🇪🇸 [es](../../../es/docs/security/BAN_DETECTION.md) · 🇪🇪 [et](../../../et/docs/security/BAN_DETECTION.md) · 🇮🇷 [fa](../../../fa/docs/security/BAN_DETECTION.md) · 🇫🇮 [fi](../../../fi/docs/security/BAN_DETECTION.md) · 🇫🇷 [fr](../../../fr/docs/security/BAN_DETECTION.md) · 🇮🇪 [ga](../../../ga/docs/security/BAN_DETECTION.md) · 🇮🇳 [gu](../../../gu/docs/security/BAN_DETECTION.md) · 🇳🇬 [ha](../../../ha/docs/security/BAN_DETECTION.md) · 🇮🇱 [he](../../../he/docs/security/BAN_DETECTION.md) · 🇮🇳 [hi](../../../hi/docs/security/BAN_DETECTION.md) · 🇭🇷 [hr](../../../hr/docs/security/BAN_DETECTION.md) · 🇭🇺 [hu](../../../hu/docs/security/BAN_DETECTION.md) · 🇦🇲 [hy](../../../hy/docs/security/BAN_DETECTION.md) · 🇮🇩 [id](../../../id/docs/security/BAN_DETECTION.md) · 🇳🇬 [ig](../../../ig/docs/security/BAN_DETECTION.md) · 🇮🇹 [it](../../../it/docs/security/BAN_DETECTION.md) · 🇯🇵 [ja](../../../ja/docs/security/BAN_DETECTION.md) · 🇬🇪 [ka](../../../ka/docs/security/BAN_DETECTION.md) · 🇰🇭 [km](../../../km/docs/security/BAN_DETECTION.md) · 🇮🇳 [kn](../../../kn/docs/security/BAN_DETECTION.md) · 🇰🇷 [ko](../../../ko/docs/security/BAN_DETECTION.md) · 🇱🇹 [lt](../../../lt/docs/security/BAN_DETECTION.md) · 🇱🇻 [lv](../../../lv/docs/security/BAN_DETECTION.md) · 🇮🇳 [ml](../../../ml/docs/security/BAN_DETECTION.md) · 🇮🇳 [mr](../../../mr/docs/security/BAN_DETECTION.md) · 🇲🇾 [ms](../../../ms/docs/security/BAN_DETECTION.md) · 🇲🇹 [mt](../../../mt/docs/security/BAN_DETECTION.md) · 🇲🇲 [my](../../../my/docs/security/BAN_DETECTION.md) · 🇳🇵 [ne](../../../ne/docs/security/BAN_DETECTION.md) · 🇳🇱 [nl](../../../nl/docs/security/BAN_DETECTION.md) · 🇳🇴 [no](../../../no/docs/security/BAN_DETECTION.md) · 🇮🇳 [or](../../../or/docs/security/BAN_DETECTION.md) · 🇮🇳 [pa](../../../pa/docs/security/BAN_DETECTION.md) · 🇵🇭 [phi](../../../phi/docs/security/BAN_DETECTION.md) · 🇵🇱 [pl](../../../pl/docs/security/BAN_DETECTION.md) · 🇵🇹 [pt](../../../pt/docs/security/BAN_DETECTION.md) · 🇧🇷 [pt-BR](../../../pt-BR/docs/security/BAN_DETECTION.md) · 🇷🇴 [ro](../../../ro/docs/security/BAN_DETECTION.md) · 🇷🇺 [ru](../../../ru/docs/security/BAN_DETECTION.md) · 🇱🇰 [si](../../../si/docs/security/BAN_DETECTION.md) · 🇸🇰 [sk](../../../sk/docs/security/BAN_DETECTION.md) · 🇸🇮 [sl](../../../sl/docs/security/BAN_DETECTION.md) · 🇷🇸 [sr](../../../sr/docs/security/BAN_DETECTION.md) · 🇸🇪 [sv](../../../sv/docs/security/BAN_DETECTION.md) · 🇰🇪 [sw](../../../sw/docs/security/BAN_DETECTION.md) · 🇮🇳 [ta](../../../ta/docs/security/BAN_DETECTION.md) · 🇮🇳 [te](../../../te/docs/security/BAN_DETECTION.md) · 🇹🇭 [th](../../../th/docs/security/BAN_DETECTION.md) · 🇺🇦 [uk-UA](../../../uk-UA/docs/security/BAN_DETECTION.md) · 🇵🇰 [ur](../../../ur/docs/security/BAN_DETECTION.md) · 🇺🇿 [uz](../../../uz/docs/security/BAN_DETECTION.md) · 🇻🇳 [vi](../../../vi/docs/security/BAN_DETECTION.md) · 🇳🇬 [yo](../../../yo/docs/security/BAN_DETECTION.md) · 🇨🇳 [zh-CN](../../../zh-CN/docs/security/BAN_DETECTION.md) · 🇹🇼 [zh-TW](../../../zh-TW/docs/security/BAN_DETECTION.md)

---

OmniRoute, bir sağlayıcı **hesabının kalıcı olarak devre dışı** olduğunu (askıya alınmış / devre dışı bırakılmış / hizmet koşulları ihlali nedeniyle yasaklanmış) gösteren sinyalleri tespit etmek için üst sağlayıcılardan gelen hata yanıtlarını tarar ve bir eşleşme bulunduğunda ilgili bağlantıyı **nihai `banned` durumuna** geçirir; böylece bağlantı artık istekler için seçilmez. **Security → Banned Keywords** ayar kartı bunu yapılandırır ("Kalıcı hesap yasağı algılamasını tetikleyen ek anahtar kelimeler. Yerleşik anahtar kelimeler her zaman uygulanır.").

Bu sayfa; yerleşik listeyi, algılama akışını, kapsamını, özel anahtar kelimelerin güvenli şekilde nasıl ekleneceğini ve işaretlenmiş bir bağlantının nasıl kurtarılacağını açıklar. Nihai durumun kendisi dayanıklılık modelinin bir parçasıdır — bkz.
[RESILIENCE_GUIDE](../architecture/RESILIENCE_GUIDE.md) ("Nihai durumlar").

**Doğruluk kaynağı:** `open-sse/services/accountFallback.ts`
(`ACCOUNT_DEACTIVATED_SIGNALS`, `getMergedBannedSignals()`, `isAccountDeactivated()`),
ayrıca nihai olmayan doğrulama sınıfı
(`ACCOUNT_VERIFICATION_REQUIRED_SIGNALS` / `isAccountVerificationRequired()`) ve bunu kullanan 403 dalı için
`open-sse/services/errorClassifier.ts`.

## Yerleşik anahtar kelimeler

Bu 7 alt dize, herhangi bir özel listeden bağımsız olarak her zaman geçerlidir (büyük/küçük harfe duyarlı değildir):

```
account_deactivated
account has been deactivated
account has been disabled
your account has been suspended
this account is deactivated
this service has been disabled in this account for violation    (Antigravity)
this service has been disabled in this account                  (Antigravity)
```

> Bu liste, sağlayıcılar yasak ifadelerini değiştirdikçe gelişir. Yetkili kopya `open-sse/services/accountFallback.ts` `ACCOUNT_DEACTIVATED_SIGNALS` ; Yukarıdaki bloğu anlık görüntü olarak değerlendirin.

### Yasak değil: operatör tarafından gerçekleştirilebilir doğrulama istemleri

`verify your account to continue`** eskiden** yukarıdaki listede. Bu bir yasaklama sinyali değildir ve artık bağlantıyı sonlandırmak yerine kurtarılabilir `PROJECT_ROUTE_ERROR` olarak sınıflandıran `ACCOUNT_VERIFICATION_REQUIRED_SIGNALS` yaşamaktadır.

Google Bulut Kodu / Antigravity bunu `403 VALIDATION_REQUIRED` olarak döndürür. öyle** geçicidir ve sağlıklı, tam kotalı hesaplarda etkinleşir** canlı dağıtımda ölçülen — (2026-09-25, `proxy_logs`): bir Antigravity bağlantısı 10 dakika içinde bu 403'ten 33'ünü döndürdü ve `active` kaldı; 17 pencerenin tamamında kotasının %100'ünü tutan kardeş bağlantı ise bir kalıcı olarak yasaklandı.** Bekar** bir. Tek fark hangi girişimin gerçekleştirileceğiydi.

Bu ayrım önemlidir çünkü terminal eşleşmesi `permanent: true` (1 yıllık bekleme süresi, hiçbir zaman otomatik olarak kurtarmaz), oysa operatör bir tarayıcıdaki doğrulama istemini temizler. İfadenin yasak listesinde tutulması aynı zamanda `classifyProviderError` kurtarılabilir bulut kodu 403 dalını da bu ifade için erişilemez hale getirdi, çünkü `accountDeactivated` ilk önce — değerlendirildi, böylece [#868](https://github.com/cheaper-inference/OmniRoute/pull/868) ve [#6452](https://github.com/cheaper-inference/OmniRoute/pull/6452) Gemini Code Assist için eklenen proje rota kurtarma hiçbir zaman çalıştırılamadı.

Üç bitişik,** ayırmak** sinyal tabloları yasaklı anahtar kelime tespitinin bir parçası değildir:

- `CREDITS_EXHAUSTED_SIGNALS` — billing/quota tükendi (`insufficient_quota`, `credit_balance_too_low`, `payment required`, …) → terminali `credits_exhausted`.
- `OAUTH_INVALID_TOKEN_SIGNALS` —** terminal olmayan** ; token yenilemesi kurtarılabilir.
- `ACCOUNT_VERIFICATION_REQUIRED_SIGNALS` —** terminal olmayan** ; operatörün hesabı yukarı yönde yeniden doğrulaması gerekir. `open-sse/services/errorClassifier.ts` yaşıyor (diğer ikisi `accountFallback.ts` yaşıyor). Yukarıdaki bölüme bakın.

Not: gibi yaygın geçici ifadeler**`rate limit`** / `429` hız sınırı / bağlantı soğuma yolu tarafından işlenir ve** Olumsuz** sinyalleri yasakla.

## Algılama akışı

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

- Maç bir** büyük/küçük harfe duyarlı olmayan alt dize** yanıtta arama yapın** vücut** (`isAccountDeactivated`, `accountFallback.ts`).
- A** yerleşik** anahtar kelime yalnızca sağlayıcının kendi kelimelerinde sayılır. Bir HTML sayfası, sağlayıcının önündeki bir proxy veya CDN gelir, dolayısıyla bu bir karar değildir. Hatanın yalnızca tırnak işaretleri arasında tekrarladığı bir anahtar kelime (`Unknown value: '...'`) de bir anahtar kelime değildir.** Gelenek** anahtar kelimelerin de istisnası yoktur.
- Kalıcı `banned` terminalizasyonu, herhangi bir HTTP durumunda yasaklı bir sinyal gövdesine ateşlenir** 408, 429 ve 5xx hariç** (yalnızca bir yasaklama ifadesini alıntılayan geçici bir durum, bir yasaklama değildir), `markAccountUnavailable` → `checkFallbackError` aracılığıyla. Daha dar**`deactivated`** etiket, satır içi `chatCore.ts` yoluyla yazılır**HTTP 401 / 403** ( `classifyProviderError` → `ACCOUNT_DEACTIVATED` aracılığıyla sınıflandırılır) bağlantıda yedek API anahtarı bulunmadığında ve yukarıdaki ayar bağlantıyı kapattığında. Ayar kapalıyken veya kapsamı dışındayken bu yol `banned` yazar ve `isActive` olduğu gibi bırakır. `markAccountUnavailable()` yolunun bir _ Different_ terminal durumu — yazdığını unutmayın**`expired`** Aynı `ACCOUNT_DEACTIVATED` sinyali için — ( `resolveTerminalConnectionStatus` aracılığıyla), böylece aynı yasak, yanıtı hangi yolun işlediğine bağlı olarak `deactivated` veya `expired` olarak ortaya çıkabilir. (Eski kod yorumu "401 gövdesi bu dizeleri içerdiğinde" — diyor ve bu da mevcut davranışı olduğundan az gösteriyor.)
- Bir `banned` bağlantısı, terminal durumlarının filtrelendiği her yerde (`isTerminalConnectionStatus`, kombo `QUOTA_BLOCKING_CONNECTION_STATUSES`) seçimin dışında bırakılır.

## Hangi sağlayıcıların tarandığı kapsam —

**Tüm sağlayıcılar.** Denetim, genel hata işleme hattında, başarısız olan her yukarı akış isteğinin — üzerinden akıp gitmediğini kontrol eder.** Olumsuz** OAuth/subscription kazıyıcılara kapılıdır. Ortaya çıkan terminal durumu başına** bağlantı** , sağlayıcı başına değil.

Bununla birlikte, yerleşik _strings_ gerçek yasaklama riski taşıyan subscription/OAuth sağlayıcılarına yöneliktir (ChatGPT Web Codex, Claude Web, Codex, Muse Spark, Antigravity). Bir API anahtarı sağlayıcısı yalnızca hata gövdesi alt dizilerden birini tam anlamıyla içeriyorsa dedektörü tetikleyecektir.

`autoDisableBannedScope` (`all` | `subscription`, varsayılan `all`), bir eşleşmenin `isActive=false` de çevirip çevirmeyeceğini kontrol eder. `subscription` oturum açma tarzı koltuklar (ücretli abonelikler ve ücretsiz hesaplar, web çerezi oturumları dahil) anlamına gelir. Ön ödemeli API anahtarları için hala `testStatus=banned` kaydediyor ancak bunları yönlendirme havuzunda bırakıyor. Dayanıklı tasarım, sağlayıcı başına ve hesap başına geçersiz kılınır; global numaralandırma ilk kesimdir.

`autoDisableBannedAccounts` kapalıyken (varsayılan) veya kapsam dışındayken reddedilen hesap `isActive=true` tutar. Hala trafik almıyor çünkü `banned` durumu tek başına onu seçimin dışında tutuyor ve periyodik kimlik bilgisi durumu testi bunu atlıyor: başarılı bir kimlik bilgisi testi, yukarı akışın reddi kaldırdığını kanıtlamaz. Yukarı akışı kendi başlarına çağıran arka plan işleri (model senkronizasyonu, model durumu kontrolü, kota pingleri ve uyandırmalar, kredileri sıfırlama, günlük check-in) de bir `banned` hesabını atlar. Belirteç yenileme, başarısız bir bağlantı testi veya yeni bir bekleme süresi, açık bırakılan bir hesabın `banned` durumunun yerini almaz.

## Özel yasaklanma anahtar sözcükleri

**Security → Banned Keywords** bölümünden anahtar sözcük ekleyin veya kaldırın
(`PATCH /api/settings` aracılığıyla global `customBannedSignals` ayarı olarak
kalıcılaştırılır). Bunlar yerleşik listeye **eklenir** — hiçbir zaman listenin
yerine geçmez — ve kaydetme sırasında (ayrıca başlangıçta)
`setCustomBannedSignals()` aracılığıyla anında yeniden yüklenir. Her anahtar
sözcük en fazla 200 karakter olabilir; dizi uzunluğu sınırı yoktur.

**⚠ Yanlış pozitif riski — belirli ifadeler seçin.** Algılama, yanıt gövdesinin
tamamında ham alt dize eşleşmesi yapar ve eşleşme **kalıcıdır** (1 yıllık bekleme
süresi, manuel kurtarma). Fazla genel bir anahtar sözcük, tamamen sağlıklı bir
bağlantının yasaklanmasına neden olabilir:

- **Kötü:** `quota`, `limit`, `error`, `denied` — birçok geçici hatada görülür.
- **İyi:** tam yasaklanma cümleleri; ör. `your account has been suspended for`,
  `account permanently banned`, `violation of our terms`.

Sağlayıcının gerçek bir yasaklanma durumunda döndürdüğü, belirsizlik içermeyen en
uzun ifadeyi tercih edin. Emin değilseniz önce bağlantının `lastError` değerini
izleyin, ardından kullanılan ifadeyi tam olarak ekleyin.

## İşaretli bir bağlantıyı kurtarma

Terminal `banned` / `deactivated` durumları** asla otomatik kurtarma** (proaktif kurtarma işaretinin dışında bırakılırlar — yalnızca `unavailable` bekleme süreleri kendi kendine iyileşir). Operatör bunları açıkça temizlemelidir:

1. **Bağlantıyı yeniden test edin** kontrol paneli —** Test** eylem (`POST /api/providers/{id}/test`); Başarılı bir araştırma `testStatus` `active` sıfırlar ve hata alanlarını temizler.
2. **Kimlik bilgilerini yeniden doğrulayın / düzenleyin** OAuth sağlayıcıları için —, tekrar oturum açın; API anahtarı sağlayıcıları için yeni bir anahtar kaydedin. Sağlayıcı create/import rotaları `isActive = true` ayarladı. Yalnızca token yenileme, açık bırakılan bir hesabı temizlemez.
3. **Bağlantıyı yeniden etkinleştirin** — `isActive = false` ayarını otomatik olarak devre dışı bırakırsanız ( `all` kapsamı veya OAuth/cookie/session bağlantısı için `subscription` ), hesabı düzelttikten sonra tekrar açın. Hesap açık bırakıldıysa kapatıp tekrar açın. Her iki durumda da bir sonraki periyodik kimlik bilgisi testi, hiçbir bağlantı testinin reddedildiği Kimi Kodlama hesapları dışında durumu temizleyebilir.

Ayrı bir "yasaklama bayrağını temizle" düğmesi yoktur. — kurtarma, [RESILIENCE_GUIDE](../architecture/RESILIENCE_GUIDE.md) genel terminal durumu kuralıyla eşleşen yeniden test edilir, yeniden yetkilendirilir veya yeniden etkinleştirilir.

## Yoklama yalıtımı (model test-all)

`runAsProbe` içinde yürütülen model test-all / sağlık kontrolü gönderimlerinden
kaynaklanan bir **yoklama kökenli hata**, bağlantıyı hiçbir zaman havuzdan
çıkarmaz (#9817): hata **görünürlük için kaydedilir** (`last_error`,
`last_error_type`, `error_code`, `last_error_at`) ancak **tüm** yönlendirme
değişiklikleri atlanır — bekleme süreleri, terminal durum (`banned` /
`deactivated` / `credits_exhausted`), model başına kilitlemeler, sağlayıcı devre
kesicisi, 5 dakikalık kota önbelleği, OAuth token yenileme ve otomatik devre dışı
bırakma. Yalnızca gerçek istek yolundaki bir hata devre dışı bırakmaya neden
olur. Kaydedilen hata, işaretlenmiş bir hesabın trafiğe hizmet vermeye devam
ederken panoda görünmesini sağlar.

Tek karar noktası `shouldIsolateProbeFailures()`
(`src/shared/utils/probeOrigin.ts`) olup yoklama kökenli bir hatadan dolayı
yönlendirme durumunu değiştirebilecek **her** noktada buna başvurulur:

- `markAccountUnavailable` (`auth.ts`) — yalnızca kayıt (`lastError` ham metni,
  `lastErrorType`, `errorCode`, `lastErrorAt`; seçim zamanındaki otomatik
  azaltmayı tetikleyip kaydı silecek olan `backoffLevel` özellikle **yoktur**)
- `maybeAutoDisableBannedAccount` — otomatik devre dışı bırakma yok
- `chatCore` — FORBIDDEN, ACCOUNT_DEACTIVATED, QUOTA_EXHAUSTED (yalnızca kayıt,
  terminal `credits_exhausted` yok), GEO_BLOCKED (24 saatlik hariç tutma yok),
  MODEL_NOT_FOUND (`lockModel` yok), codex 429 hesap döndürme yük devri
  (`markCodexScopeRateLimited` yok, kalıcılaştırılan `rate_limited_until` yok,
  oturum yakınlığı temizliği yok), `persistCodexQuotaState` (kota durumu yazımı
  yok, önbellek geçersiz kılma yok), `recordKeyHealthStatus` (anahtar sağlığı
  döndürücüsüne dokunulmaz)
- OAuth yenileme — hem executor tabanındaki proaktif yenileme
  (`base.ts` `execute()`, refresh token döndürmesi tüketilmez) hem de
  `chatCore` içindeki reaktif 401/403 yolu (`expired` devre dışı bırakması yok)
- `chat.ts` — sağlayıcı devre kesicisi ve 5 dakikalık kota önbelleği
  (`markAccountExhaustedFrom429`) hiçbir zaman zayıflatılmaz

Kaydedilen hata, işaretlenmiş bir hesabın trafiğe hizmet vermeye devam ederken
panoda görünmesini sağlar. Not: Yoklama kaydı, gerçek yolun `slice(0,100)`
kısaltmasının aksine **ham** (kesilmemiş) hata metnini saklar.

Test-all özelliğini bakım aracı olarak kullanan operatörler, geçmiş davranışı
(yoklamanın gerçek bir üretim olarak sayılması) aşağıdakilerden biri aracılığıyla
geri yükleyebilir:

- `probeCanDisable` ayarı (`{"probeCanDisable": true}` ile
  `POST /api/settings` veya doğrudan bir `key_value` DB düzenlemesi) ya da
- **`PROBE_CAN_DISABLE=true`** özellik bayrağı (env veya DB geçersiz kılması;
  ayara göre önceliklidir).

Güvenli hata davranışı: Bayrak veya ayar araması hata verirse yalıtım AÇIK kalır.

## Kaynak dosyalar

| Konu                                              | Dosya                                                                                                         |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Sinyal tabloları + eşleşme                        | `open-sse/services/accountFallback.ts`                                                                        |
| Sonlandırma / kalıcılık                           | `src/sse/services/auth.ts` (`markAccountUnavailable`, `resolveTerminalConnectionStatus`, `clearAccountError`) |
| Otomatik devre dışı bırakma kapsamı               | `src/shared/utils/autoDisableBanned.ts`, `src/sse/services/autoDisableBannedAccount.ts`                       |
| Satır içi sınıflandırma                           | `open-sse/handlers/chatCore.ts`, `open-sse/services/errorClassifier.ts`                                       |
| Terminal durum kurtarma dışlaması                 | `src/lib/quota/connectionRecovery.ts`                                                                         |
| Özel anahtar kelimeleri çalışma zamanında yükleme | `src/lib/config/runtimeSettings.ts` (`setCustomBannedSignals`)                                                |
| Ayarlar kullanıcı arayüzü                         | `src/app/(dashboard)/dashboard/settings/components/SecurityTab.tsx`                                           |
