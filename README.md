# PACT — sat-identiteit, bewijs voor AI-agents en mainnet

11 december 2026 · Wiard Vasen

## Kern: de sat is de identiteit

Een UTXO is een bus vol sats. Ordinals schrijft op wie toevallig vooraan zit. PACT zet de identiteitssat bewust op input\[0\], zodat hij volgens de ordinal-regels op output\[0\] uitkomt: nieuwe inscription, dezelfde identiteit.

Los bestaan de onderdelen al: ord kan op een specifieke sat inscriben en opnieuw op dezelfde sat schrijven. Uniek is dat PACT er een protocolregel van maakt, met software die hem afdwingt.

- **Invariant, geen optie.** Elke transitie moet via input\[0\] op de identiteitssat landen; `sameSatIdentity: true` is controleerbaar.
- **De parser beslist wat geldig is.** Een inscription op een andere sat of in het oude schema telt niet als stap van de identiteit.
- **De wallet bewaakt het.** FIFO-tracking houdt de identitySat vooraan en voorkomt dat hij als fee of wisselgeld verdwijnt.
- **Een ontologie op één sat.** Namespace, wereld, avatar en transitie zijn opeenvolgende toestanden van één identiteit.

Waarom een sat: uniek en niet te kopiëren, los van de sleutel (sleutels wisselen, identiteit blijft), overdraagbaar met geschiedenis, kan inscriptions dragen, en blijft bestaan zolang Bitcoin bestaat.

Kanttekening: ordinal theory is een conventie, geen consensusregel. Het volgen van sats hangt af van indexers en wallets, en daarom zijn de eigen parser en sat-tracking essentieel.

## Drie lagen: Bitcoin onthoudt, Ordinals onderscheidt, PACT benoemt

| Laag | Wat het levert | Waar het op rust |
| --- | --- | --- |
| Bitcoin | Onveranderlijk en neutraal; niemand kan de geschiedenis herschrijven of intrekken | Consensus en proof-of-work |
| Ordinals | Individualiteit: elke sat is te onderscheiden en te volgen | Conventie, uitgevoerd door indexers |
| PACT | Een sat wordt een identiteit met regels en geschiedenis | De eigen parser en wallet |

Hoe hoger in de stapel, hoe meer het aankomt op software die mensen moeten gebruiken en vertrouwen. Het fundament is het sterkst; het unieke zit bovenin, en het bewijs dat het werkt staat op mainnet.

## Ontologie: namespace, world, avatar, transition

PACT ordent alles met de vierdelige ontologie uit de v1-spec. Elk deel beantwoordt één vraag; het patroon is niet nieuw (jurisdictie, wetboek, burger, handeling), de ondergrond wel.

| Deel | Vraag | Bij AI-agents |
| --- | --- | --- |
| Namespace | Wat hoort bij elkaar? | De organisatie of het domein, bijvoorbeeld `pact` |
| World | Welke regels gelden hier? | Welke acties geldig zijn en hoe een actie byte voor byte wordt opgeschreven (`leaf_schema`) |
| Avatar | Wie handelt? | De agent, gebonden aan zijn identiteitssat (`data.sat` verplicht) |
| Transition | Wat is er gedaan? | Wat de agent deed: on-chain of als blad in de Merkle-boom |

Transitions bestaan op twee niveaus. Zware transitions komen direct on-chain op de sat van de avatar: genesis, overdracht en de `CHECKPOINT` met de Merkle-root. De stroom gewone acties blijft off-chain als bladeren; elk blad is formeel ook een transition (wie, welke wereld, welke actie, wanneer), en alleen hun gezamenlijke root wordt verankerd.

## Merkle-keten: van actie tot proof-of-work

De Merkle-boom is niet van Bitcoin (Ralph Merkle, 1979; ook Git en Certificate Transparency gebruiken hem), maar Bitcoin rust er op drie niveaus op.

**1. Het blok.** Elke blokheader bevat een Merkle-root van alle transacties in het blok. Met een paar hashes bewijs je dat één transactie erin zit, zonder het hele blok (SPV, uit Satoshi's whitepaper). De proof-of-work beschermt de header en via de root alles eronder.

**2. De witness.** Sinds SegWit (BIP141) staat witness-data niet in de gewone transactiehash. Een tweede Merkle-root over alle wtxids, de witness commitment, staat in de coinbase. Inscriptions leven in de witness; zonder die root zou het blok hun inhoud niet beschermen.

**3. Taproot.** Een Taproot-adres (BIP341) legt zich vast op een Merkle-boom van scripts. De commit-transactie betaalt naar een adres waarvan de sleutel de root bevat van een script met de inscription; de reveal-transactie geeft dat script vrij. Een inscription is dus letterlijk een blad in een Merkle-boom.

**De PACT-laag.** De acties van een agent worden gebundeld in een eigen Merkle-root. Die root gaat in een inscription op de identiteitssat. Wie één actie wil bewijzen, toont de actie, het pad naar de root (log₂ n hashes, bij een miljoen acties ongeveer 20) en de inscription die de root draagt.

Bitcoin is op drie niveaus op Merkle-bomen gebouwd, en een inscription hangt aan alle drie. Wie de acties van een agent bundelt in een eigen Merkle-root en die in een inscription zet, voegt één laag toe aan een bestaande stapel:

1. Actie van de agent
2. Eigen Merkle-root over een batch acties
3. Tapscript-blad met de inscription
4. Taproot-commitment (BIP341) in het adres van de commit-transactie
5. Witness commitment (BIP141) in de coinbase
6. Merkle-root van het blok
7. Blokheader, beschermd door proof-of-work

Om één actie te vervalsen moet de hele keten breken, tot en met de proof-of-work.

**Snelheid is geen probleem.** De klant krijgt direct een ondertekend ontvangstbewijs; het anker volgt in een batch. Eén root dekt miljoenen acties, dus doorvoer is geen limiet; alleen de fees schommelen. Wachttijd varieert (gemiddeld tien minuten per blok, soms een half uur of meer), wat voor bewijs achteraf niet uitmaakt. Een agent die pas mag handelen na bewijs, wacht niet op Bitcoin maar op het ontvangstbewijs.

## Merkle-root in de PACT v1-envelope

De Merkle-root zit al in PACT v1: als `data.merkle_root` van een `TRANSITION` met actie `CHECKPOINT`, over een RFC 6962-boom met domeinscheiding (leaf `SHA256(0x00 ‖ u)`, node `SHA256(0x01 ‖ x ‖ y)`). Een nieuw topveld is dus niet nodig; de envelope blijft klein en de betekenis zit in `data`, zoals de spec voorschrijft.

Voor AI-agents is de vorm dezelfde, met drie toevoegingen in `data`:

```json
{
  "p": "PACT",
  "v": 1,
  "type": "TRANSITION",
  "ns": "pact",
  "world": "<agent-world>",
  "avatar": "<agent-naam>",
  "action": "CHECKPOINT",
  "data": {
    "cycle": 12,
    "merkle_root": "sha256:<hex>",
    "leaf_count": 1048576,
    "prev_root": "sha256:<root van cycle 11>",
    "leaf_schema": "agent-action/v1",
    "worklog_hash": "sha256:<hex van utterances.jsonl>"
  }
}
```

- `prev_root` koppelt elke checkpoint aan de vorige. Een weggelaten of omgewisselde cycle valt dan op, ook als alle roots afzonderlijk kloppen. Dit bestaat al: de cycle 16-checkpoint op Bitcoin draagt het veld \`prev\`.
- `leaf_schema` legt vast hoe één actie canoniek wordt geserialiseerd, bijvoorbeeld: agent, volgnummer, tijd, actie, `artifact_hash`, tegenpartij, handtekening. Zonder vaste bytes is een audit path niet te reproduceren.
- `worklog_hash` bindt het off-chain logbestand als geheel, naast een eventuele `worklog_uri`.

De checkpoint landt op de identiteitssat van de agent, via input\[0\]. Daarmee hangen identiteit en bewijs aan hetzelfde object: wie de sat opzoekt, vindt alle roots van die agent in volgorde.

Open punt: een root bewijst alleen iets als iemand de actie en het audit path bewaart. Als de server met het worklog verdwijnt, moet de ontvanger van een actie zijn eigen leaf en pad hebben gekregen. Dat hoort in het ontvangstbewijs dat de agent direct uitgeeft.

### Waar de Merkle-root nu staat

De enige Merkle-root op Bitcoin staat in de cycle 16-checkpoint, inscription [eb5468f3…1b70i0](https://ordinals.com/inscription/eb5468f31537b2ea55928fae4c3489016ef28560d62dd1fb1d28022b25a41b70i0), uitgezonden op 26 april in het oude, platte schema (`"p":"pact"`, `"op":"checkpoint"`). De v1-parser markeert hem daarom als historisch, niet als geaccepteerd.

| Veld | Waarde |
| --- | --- |
| `root` (cycle 16) | `sha256:69a6006d9973d446e9148a84ac2f0e12afeeead54fe9489a6a18789a0763818b` |
| `prev` | `sha256:d0082b508e01d45dee0dbccf6e8950dc039b4030c546aa475836b0008feccc71` |

De `prev` is de root van cycle 1. Die staat zelf niet als inscription op Bitcoin, maar in het off-chain bestand `cycles/1/checkpoint.json`; de spec geeft er alleen een conceptuele v1-weergave van. Een `CHECKPOINT` in het canonieke v1-envelope is, voor zover hier nagegaan, nog niet geïnscribeerd. De inhoud van de vijf inscriptions op sat 1168224522986323 is niet gecontroleerd.

## Geschiedenis over werelden: wat waar staat

![Mijlpalen staan volledig op Bitcoin, gewone acties alleen als root](docs/geschiedenis-werelden.svg)

Genesis, toetreding tot een wereld en checkpoints staan als inscriptions op de identiteitssat. De acties zelf blijven off-chain; alleen hun gecombineerde Merkle-root gaat mee, dus wie één actie wil bewijzen, heeft het blad en zijn audit path nodig. `JOIN` en de wereldsubbomen zijn een voorstel, nog geen onderdeel van de v1-spec.

## Usecases en businessmodel voor AI-agents

Het product is een bewijsdienst voor AI-acties met een neutraal anker eronder; het protocol is het fundament, niet wat je verkoopt. Verankering zelf is bijna gratis (OpenTimestamps, C2PA), dus de waarde zit een laag hoger.

**Beste usecases**

- Controleerbaar spoor van agents die financiële handelingen uitvoeren
- Herkomstbewijs voor AI-content, als aanvulling op C2PA en artikel 50 van de EU AI Act (van kracht sinds 2 augustus 2026)
- Blijvende agent-identiteit met reputatie via sats
- Bewijs van gebruikte trainingsdata en modelversie
- Juridisch bewijs van afspraken tussen agents

| Model | Wat je verkoopt | Klant | Marge |
| --- | --- | --- | --- |
| Attestatie-API | Hashes bundelen in een Merkle-root op Bitcoin, bewijs terug | Ontwikkelaars, platforms | Laag, wordt commodity |
| Verificatie en audit | Bewijzen wat een agent deed, wanneer en namens wie | Verzekeraars, accountants, juristen, financiële partijen | Hoog, zij betalen voor aansprakelijkheid |
| Agent-identiteit | Blijvende identiteit met controleerbaar spoor en reputatie | Agent-platforms, later de agent-economie | Hoog, maar markt bestaat nog nauwelijks |

**Lastige punten**

- Distributie: compliance-afdelingen kopen bij partijen die ze al kennen.
- Imago: in een pitch heet het Bitcoin-verankerde identiteit en bewijs; Ordinals blijft het mechanisme eronder. Ordinals voor identiteit en mijlpalen, lichte hashes voor de stroom bewijzen.
- Eerste klant: één niche waar ontbrekend bewijs pijn doet.
- Timing: generieke verankering moet er zijn voordat C2PA en de betaalbedrijven hun standaard hebben; een smalle niche laat meer tijd.

## Sats en inscriptions op mainnet

Beide sats dragen vijf inscriptions; de huidige PACT-sat staat op output\[0\] van zijn laatste inscription, zoals het busverhaal voorschrijft.

| Sat | Herkomst | Inscriptions | Huidige locatie |
| --- | --- | --- | --- |
| [1168224522986323](https://ordinals.com/sat/1168224522986323) (PACT, huidig) | Blok 257289, 11 september 2013, common, naam fooxpsqaass | 5 | 337991eb…:0:0, adres bc1qvg3x…kqwktf |
| [1348614034936532](https://ordinals.com/sat/1348614034936532) (ontologie, april) | Blok 329445, 10 november 2014, common, naam ehjcfsugzvp | 5 | adres bc1q5kvq…zag2wd |

**Inscriptions op sat 1168224522986323**

1. [38b4378cf76fb402f404001c37ad8165a0d06c2d0c13722c94db3aec27b2a053i0](https://ordinals.com/inscription/38b4378cf76fb402f404001c37ad8165a0d06c2d0c13722c94db3aec27b2a053i0)
2. [4981da5bdc96faf5da4a529af5d75c9cc6974878be318299ec3d57a2c192c031i0](https://ordinals.com/inscription/4981da5bdc96faf5da4a529af5d75c9cc6974878be318299ec3d57a2c192c031i0)
3. [f25b77879bac5d224f528b8f02af4b95b193d23d398881612fa903951896664di0](https://ordinals.com/inscription/f25b77879bac5d224f528b8f02af4b95b193d23d398881612fa903951896664di0)
4. [a0f061de6711d129d1e0fa7f31f51e265089a3ecffc05cf59976639ca882365di0](https://ordinals.com/inscription/a0f061de6711d129d1e0fa7f31f51e265089a3ecffc05cf59976639ca882365di0)
5. [337991eb93e1f1577de8565539aa8eef0b5196f1e87e5359b26dbf01f52e2f71i0](https://ordinals.com/inscription/337991eb93e1f1577de8565539aa8eef0b5196f1e87e5359b26dbf01f52e2f71i0)

**Inscriptions op sat 1348614034936532**

1. [72d61233aa6f43e453a38c50a582b32599a1984d77223cea13893a849aec8742i0](https://ordinals.com/inscription/72d61233aa6f43e453a38c50a582b32599a1984d77223cea13893a849aec8742i0)
2. [d3dc766c50be11d65f5ae000c6e1ce76687db4f8e08899d0fc7394292809330ai0](https://ordinals.com/inscription/d3dc766c50be11d65f5ae000c6e1ce76687db4f8e08899d0fc7394292809330ai0)
3. [b3fcf447b59e1d2914471e7f773bb79bd0ef5ffbbe2531eb0bea58b97e176ee5i0](https://ordinals.com/inscription/b3fcf447b59e1d2914471e7f773bb79bd0ef5ffbbe2531eb0bea58b97e176ee5i0)
4. [b16c03a1d85524ba5939432d14c963c3e06931e2c4bb05bfa5712205a868bf71i0](https://ordinals.com/inscription/b16c03a1d85524ba5939432d14c963c3e06931e2c4bb05bfa5712205a868bf71i0)
5. [b7a0a5fc4d9de8db2390f8929a89d62b64d94b59e8c2843973276ea49ef7a634i0](https://ordinals.com/inscription/b7a0a5fc4d9de8db2390f8929a89d62b64d94b59e8c2843973276ea49ef7a634i0)

Open vraag: inscriptionnummers en inhoudstypes per inscription zijn nog niet opgezocht, dus de volgorde NAMESPACE, WORLD, AVATAR, TRANSITION is hier niet bevestigd.

## Bronnen

- [ordinals.com/sat/1168224522986323](https://ordinals.com/sat/1168224522986323)
- [ordinals.com/sat/1348614034936532](https://ordinals.com/sat/1348614034936532)
- [Goodwin: EU AI Act transparency obligations now in force](https://www.goodwinlaw.com/en/insights/publications/2026/08/alerts-technology-dpc-eu-ai-act-transparency-obligations-now-in-force)
