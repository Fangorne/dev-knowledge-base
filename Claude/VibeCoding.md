# Refactoring HandleQuoteAsync : Synchrone + Producer/Consumer

## Contexte

Cette documentation illustre un refactoring en **trois étapes** d'une méthode `HandleQuoteAsync` dans un handler **FIX** (Financial Information eXchange). La méthode reçoit des messages de cotation d'une bourse et doit les traiter sans bloquer le **network thread** FIX — un contexte réseau très contraignant où toute I/O asynchrone peut causer des pertes de messages ou de la **famine de thread** (thread starvation).

---

## ❌ V1 : Version asynchrone problématique

```csharp
private async Task HandleQuoteAsync(Message msg)
{
    LogFullMessage("RECEIVED", msg);
    var quoteReqId = msg.IsSetField(Tags.QuoteReqID) ? msg.GetString(Tags.QuoteReqID) : "N/A";
    var quoteId    = msg.IsSetField(Tags.QuoteID)    ? msg.GetString(Tags.QuoteID)    : "N/A";
    var bid        = msg.IsSetField(Tags.BidPx)      ? msg.GetDecimal(Tags.BidPx)     : 0;
    var offer      = msg.IsSetField(Tags.OfferPx)    ? msg.GetDecimal(Tags.OfferPx)   : 0;
    var bidSpot    = msg.IsSetField(Fix360Tags.SpotBid)   ? msg.GetDecimal(Fix360Tags.SpotBid)   : 0;
    var offerSpot  = msg.IsSetField(Fix360Tags.SpotOffer) ? msg.GetDecimal(Fix360Tags.SpotOffer) : 0;
    var provider   = msg.IsSetField(Fix360Tags.Issuer)    ? msg.GetString(Fix360Tags.Issuer)     : "Unknown";
    var offerPoints = offer > 0 && offerSpot > 0 ? offer - offerSpot : 0;
    var bidPoints   = bid   > 0 && bidSpot   > 0 ? bid   - bidSpot   : 0;
    var maturityDate = msg.IsSetField(Fix360Tags.SettlDate)    ? msg.GetString(Fix360Tags.SettlDate)    : "N/A";
    var spotDate     = msg.IsSetField(Fix360Tags.RefSpotDate)  ? msg.GetString(Fix360Tags.RefSpotDate)  : "N/A";

    var dealId = ExtractDealId(quoteReqId);
    await _monitoringService.OnQuoteReceived(quoteId, dealId, bid, offer, spotDate, maturityDate, provider);
    if (_publishPriceReceived)
        await _publisher.PublishAsync(new { QuoteReqID = dealId, QuoteID = quoteId, Bid = bid, Offer = offer });
}
```

### Problèmes

| Problème | Impact |
| --- | --- |
| `async Task` + `await` sur network thread | Rend le thread disponible au scheduler pendant l'I/O — le message FIX suivant peut arriver sans thread pour le traiter |
| `await _monitoringService...` | Latence HTTP/DB = blocage réception FIX |
| `await _publisher...` | Risque de perte si le broker est lent |
| Extraction FIX dupliquée | `IsSetField ? GetX : default` répété 7 fois |
| Calcul points inline | Ternaires imbriquées, non testables |

> 💡 **Thread starvation** : Avec `async/await` sur un threadpool partagé, chaque `await` libère le thread. Si beaucoup de messages arrivent simultanément, tous les threads sont en attente d'I/O et **aucun n'est disponible pour recevoir les messages FIX entrants**.

---

## ⚠️ V1.5 : Étape intermédiaire — Channel + snapshot

La première correction a introduit le pattern **producer/consumer** via `Channel<FixEntry>`, tout en conservant l'extraction FIX inline :

```csharp
private readonly Channel<FixEntry> _inboundChannel;

#region Message extractors (network thread)

// All methods below only read from the FIX Message object and enqueue a snapshot.
// They must not await I/O and must not escape the Message reference.

private Task HandleQuoteAsync(Message msg)
{
    var rawFix      = msg.ToString().Replace('', '|');
    var quoteReqId  = msg.IsSetField(Tags.QuoteReqID) ? msg.GetString(Tags.QuoteReqID) : "N/A";
    var quoteId     = msg.IsSetField(Tags.QuoteID)    ? msg.GetString(Tags.QuoteID)    : "N/A";
    var bid         = msg.IsSetField(Tags.BidPx)      ? msg.GetDecimal(Tags.BidPx)     : 0;
    var offer       = msg.IsSetField(Tags.OfferPx)    ? msg.GetDecimal(Tags.OfferPx)   : 0;
    var provider    = msg.IsSetField(Fix360TTags.Issuer)    ? msg.GetString(Fix360TTags.Issuer)    : "Unknown";
    var offerSpot   = msg.IsSetField(Fix360TTags.SpotOffer) ? msg.GetDecimal(Fix360TTags.SpotOffer) : 0;
    var bidSpot     = msg.IsSetField(Fix360TTags.SpotBid)   ? msg.GetDecimal(Fix360TTags.SpotBid)   : 0;
    var offerPoints = offer > 0 && offerSpot > 0 ? offer - offerSpot : 0;
    var bidPoints   = bid   > 0 && bidSpot   > 0 ? bid   - bidSpot   : 0;
    var maturityDate = msg.IsSetField(Fix360TTags.SettlDate)   ? msg.GetString(Fix360TTags.SettlDate)   : "N/A";
    var spotDate     = msg.IsSetField(Fix360TTags.RefSpotDate) ? msg.GetString(Fix360TTags.RefSpotDate) : "N/A";

    // RTT measured here while the timestamp is still fresh.
    var rttMs = _quoteRequestTimestamps.TryRemove(quoteReqId, out var sentAt)
        ? Stopwatch.GetElapsedTime(sentAt).TotalMilliseconds
        : (double?)null;

    return Enqueue(new QuoteEntry(
        quoteReqId, quoteId, ExtractDealId(quoteReqId),
        bid, offer, bidSpot, offerSpot, bidPoints, offerPoints,
        spotDate, maturityDate, provider, rttMs, rawFix));
}

/// <summary>
/// Enqueue avec backpressure : si le channel est plein, on drop plutôt que bloquer le network thread.
/// </summary>
private Task Enqueue(FixEntry entry)
{
    if (!_inboundChannel.Writer.TryWrite(entry))
    {
        _logger.LogWarning("[FIX] Inbound channel full — dropping {EntryType} (backpressure)",
            entry.GetType().Name);
    }
    return Task.CompletedTask;
}
```

### Ce que cette étape a apporté

1️⃣ **Élimination du thread starvation** — Plus aucun `await` sur le network thread. `TryWrite` est synchrone et non-bloquant : le thread FIX redevient disponible immédiatement après l'enqueue.

2️⃣ **Pattern Producer/Consumer avec `Channel<T>`** — `System.Threading.Channels.Channel<T>` est la primitive idéale pour ce cas :

- **Producteur** (network thread) : écrit via `TryWrite` — jamais bloquant
- **Consommateur** (background worker) : lit via `ReadAllAsync` sur son propre thread dédié
- **Découplage total** : les deux côtés opèrent à leur propre rythme

```text
Network thread          Channel<FixEntry>       Background worker
    │                         │                        │
    ├──TryWrite(entry)──────► │                        │
    │  (synchrone, <1µs)      │ ◄──ReadAllAsync()──────┤
    │                         │      (async, dédié)    │
    ├──TryWrite(entry)──────► │                        ├── _monitoringService...
    │                         │                        ├── _publisher...
    ├──TryWrite(entry)──────► │                        └── logging, metrics...
```

3️⃣ **Backpressure explicite** — Si le consommateur est trop lent (ex: DB lente), le channel se remplit. Plutôt que de **bloquer le producteur** (= bloquer le network thread FIX = perdre des messages), on **drop avec un warning**. C'est un choix conscient : mieux perdre une cotation que paralyser la réception.

4️⃣ **Capture RTT au bon moment** — `_quoteRequestTimestamps.TryRemove(quoteReqId, ...)` mesure le Round-Trip Time pendant que le timestamp est encore frais, sur le network thread qui a la précision temporelle la plus fine.

5️⃣ **Snapshot immuable `QuoteEntry`** — Le message FIX (`Message msg`) ne doit pas "s'échapper" du network thread (il peut être réutilisé par le framework). On copie toutes les données dans un `record` immuable avant l'enqueue.

### Ce qui reste à améliorer

- L'extraction FIX (`IsSetField ? GetX : default`) est encore dupliquée 7 fois
- Les calculs de points sont toujours des ternaires inline
- → **V2** introduira des méthodes d'extension `GetSafe()` pour finaliser le nettoyage

---

## ✅ V2 : Version finale avec méthodes d'extension

```csharp
private Task HandleQuoteAsync(Message msg)
{
    var quoteReqId = msg.GetSafe(Tags.QuoteReqID, "N/A");
    var bid        = msg.GetSafeDecimal(Tags.BidPx);
    var offer      = msg.GetSafeDecimal(Tags.OfferPx);
    var offerSpot  = msg.GetSafeDecimal(Fix360Tags.SpotOffer);
    var bidSpot    = msg.GetSafeDecimal(Fix360Tags.SpotBid);

    return Enqueue(new QuoteEntry(
        quoteReqId,
        msg.GetSafe(Tags.QuoteID, "N/A"),
        ExtractDealId(quoteReqId),
        bid, offer, bidSpot, offerSpot,
        CalculatePoints(bid, bidSpot),
        CalculatePoints(offer, offerSpot),
        msg.GetSafe(Fix360Tags.RefSpotDate, "N/A"),
        msg.GetSafe(Fix360Tags.SettlDate, "N/A"),
        msg.GetSafe(Fix360Tags.Issuer, "Unknown"),
        msg.ToLoggableFix(),
        msg.GetSafe(Tags.Symbol, ""),
        msg.GetSafe(Tags.Currency)
    ));
}
```

Méthodes d'extension ajoutées :

```csharp
public static string GetSafe(this Message msg, int tag, string defaultValue = "")
    => msg.IsSetField(tag) ? msg.GetString(tag) : defaultValue;

public static decimal GetSafeDecimal(this Message msg, int tag, decimal defaultValue = 0)
    => msg.IsSetField(tag) ? msg.GetDecimal(tag) : defaultValue;

private static decimal CalculatePoints(decimal price, decimal spot)
    => price > 0 && spot > 0 ? price - spot : 0;
```

---

## Tableau comparatif final

| Aspect | V1 ❌ | V1.5 ⚠️ | V2 ✅ |
| --- | --- | --- | --- |
| Thread starvation | Risque élevé (`async/await`) | Éliminé (`TryWrite`) | Éliminé |
| Backpressure | Aucune | Drop + warning | Drop + warning |
| Extraction FIX | Dupliquée x7 | Dupliquée x7 | `GetSafe()` / `GetSafeDecimal()` |
| Calcul points | Ternaires inline | Ternaires inline | `CalculatePoints()` |
| RTT measurement | Absent | ✅ Sur network thread | ✅ Sur network thread |
| Snapshot immuable | Non (ref msg) | ✅ `QuoteEntry` | ✅ `QuoteEntry` |
| Consumer séparé | Non | ✅ `Channel<T>` | ✅ `Channel<T>` |
| Lisibilité | Moyenne | Correcte | Excellente |

---

## Leçons clés

✨ **Dans un contexte réseau/FIX critique** :

- **Ne jamais `await`** sur le network thread — libérer le thread = laisser des messages sans récepteur
- **`Channel<T>` > `ConcurrentQueue<T>`** — `Channel<T>` offre `ReadAllAsync` côté consumer, backpressure configurable, et annulation via `CancellationToken`
- **Capturer les métriques de timing** (RTT) sur le network thread, là où l'horloge est la plus précise
- **Snapshot immuable** — copier les données du message FIX avant tout enqueue ; la ref `Message` ne doit jamais s'échapper du thread producteur
- **Backpressure explicite** — choisir consciemment entre bloquer ou dropper ; bloquer le network thread est le pire choix possible

🎯 **Résultat** : zéro famine de thread, découplage total producteur/consommateur, code lisible et testable.
