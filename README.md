# LiveNástroj

**Upozornenia, hry a štúdio pre živé vysielanie na TikToku, Twitchi, YouTube a Kicku. Zadarmo, bez registrácie, bez limitov.**

👉 **[Stiahnuť pre Windows](https://github.com/havetkin-cyber/live-nastroj-vydania/releases/latest/download/LiveNastroj.exe)** – jeden súbor, netreba inštalovať. Aktualizuje sa sám.

![Prehľad](obrazky/prehlad.png)

## Za minútu vo vysielaní
1. Spusť `LiveNastroj.exe`.
2. Prihlás sa TikTok účtom alebo napíš svoje @meno.
3. Nechaj zapnutú **štartovaciu sadu** – vlastné zvuky, texty a poďakovanie nahlas pre dary, sledovania, zdieľania a lajky.
4. Vysielaj priamo z **Štúdia** v appke – OBS netreba. Alebo skopíruj URL prekrytia do **TikTok LIVE Studio** (Pridať zdroj → Odkaz).
5. Na stránke **Test** stlač **Otestovať všetko** – appka sama skontroluje, že všetko funguje.

## Čo vie
- **TikTok priamo** – dary (aj série), lajky, sledovania, zdieľania, chat, príchody, odbery, battle, počet divákov. Bez ďalších programov. Po prihlásení účtom aj **písanie do LIVE chatu**.
- **Twitch, YouTube a Kick naraz** – jeden spoločný zoznam udalostí a pravidlá podľa hodnoty v eurách („akýkoľvek dar za 5 € a viac, na hociktorej platforme“).
- **Spúšťače** – konkrétny dar, dar v hodnote od–do, **každých N lajkov (spolu alebo od jedného diváka)**, príkaz v chate, **fan club s úrovňou v tíme**, **počet divákov v LIVE**, splnený cieľ. Kto smie spustiť, pauza, fronta, aby sa efekty neprekrývali.
- **Akcie** – zvuk, obrázok/GIF, video, čítanie nahlas (aj po slovensky a česky), webhook do hry, stlačenie kláves, Streamer.bot, Voicemod, Spotify song request, prepnutie scény.
- **Prekrytia a hry** – cieľ, top dar, posledné udalosti, chat, subathon časovač, **koleso šťastia**, rebríček.
- **Diváci a body** – levely, rebríček, chatbot s príkazmi a časovanými správami.
- **Štúdio namiesto OBS** – scény, zdroje, filtre, chroma key, mixér, **režim štúdia** (pripravíš a prepneš), vysielanie **naraz na viac platforiem** na šírku aj na výšku, nahrávanie, replay, klávesové skratky aj počas hry.
- **AI bez zeleného plátna** – rozmazanie, odstránenie alebo výmena pozadia za obrázok, zjemnenie pleti, AI potlačenie šumu mikrofónu. Všetko beží v počítači.
- **Zvuk po aplikáciách** – hra, Spotify či prehliadač, každý s vlastnou hlasitosťou.
- **Efekty a vzhľad** – konfety, srdiečka, sneh, ohňostroj na dar, animované nálepky, neónové rámy, neónový/obrysový/bežiaci text, prechody.
- **Top darcovia s profilovkou** a **posledný dar v kruhu** ako prekrytie.
- **Kódovanie grafickou kartou** – NVIDIA, AMD aj Intel, automaticky; procesor ostane hre.
- **Postavička namiesto kamery (VTuber)** – 3D model VRM (VRoid, VTuber, VRChat cez VRM) sa hýbe podľa tvojej tváre z webkamery, alebo 2D postavička; na dar zatancuje. Všetko beží v počítači.
- **Virtuálna kamera** – „LiveNastroj Kamera“ do Discordu, Zoomu, Teams či prehliadača.
- **Zvuk** – filtre mikrofónu (šumová brána, kompresor, zosilnenie), obmedzovač, **zvukový pult** na kláves alebo dar.
- **Vlastné boardy** – nahraj svoje HTML prekrytie, dostane živé udalosti cez `LiveNastroj.on("gift", …)`.
- **Test** – jedno tlačidlo overí server, udalosti, štúdio, zvuk, mikrofón, kameru, kódovanie, nahrávanie aj postavičku.
- **Jazyky** – slovenčina, čeština, angličtina, nemčina.
- **Súkromie** – heslá a prihlásenia sú zašifrované v tvojom počítači, nič sa neposiela na náš server (žiadny nemáme).

![Spúšťače a akcie](obrazky/akcie.png)

![Prekrytia](obrazky/prekrytia.png)

| Koleso šťastia | Cieľ |
|---|---|
| ![Koleso](obrazky/koleso.png) | ![Cieľ](obrazky/ciel.png) |

![Štúdio](obrazky/studio.png)

## Prechod z iného nástroja
Ak už používaš **TikFinity** alebo **TikControl**, LiveNástroj vie čítať aj z nich (Platformy → TikTok → Cez TikFinity / Cez TikControl). TikControl nájde sám, prípadne cez webhook – môžeš prejsť postupne.

## Poznámka
TikTok nemá verejné API na dary, LIVE sa číta neoficiálne (knižnica tiktok-live-connector, podpis Euler Stream). Ak TikTok niečo zmení, LiveNástroj sa sám aktualizuje, keď vyjde oprava.

---

**English:** Free alerts, overlays, mini-games and a full OBS-free studio (GPU encoding, multistream, VTuber avatar with face tracking, virtual camera, soundboard) for TikTok, Twitch, YouTube and Kick. No sign-up, no limits. [Download for Windows](https://github.com/havetkin-cyber/live-nastroj-vydania/releases/latest/download/LiveNastroj.exe).


Tretie strany: softcam (MIT), MediaPipe (Apache-2.0), RNNoise (BSD) cez web-noise-suppressor (MIT), three.js a three-vrm (MIT), FFmpeg (LGPL/GPL).
