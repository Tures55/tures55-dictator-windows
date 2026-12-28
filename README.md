# Tures55 Dictator for Windows — live voice dictation and translation, typed where the cursor is

**Dettatura vocale dal vivo per Windows: parli e il testo compare dove c'è il cursore, parola per parola. E, se vuoi, subito sotto la traduzione in 20 lingue. Dettatura e traduzione si fanno sul tuo computer, anche senza Internet.**
**Live voice dictation for Windows: you speak and the text appears where the cursor is, word by word. And, if you like, the translation right below in 20 languages. Dictation and translation run on your computer, even offline.**

Il programma installato si chiama **Tures55 Dictator**. È gratuito; il codice sorgente completo lo riceve chi fa una donazione, per uso personale. Internet serve la prima volta, per scaricare il modello; poi funziona anche senza. Una volta al giorno, se Internet c'è, fa un [conteggio anonimo dei computer](#conteggio-anonimo-dei-computer), che puoi spegnere.
The installed program is called **Tures55 Dictator**. It is free; donors receive the complete source code, for personal use. Internet is needed the first time, to download the model; after that it also works offline. Once a day, if you are online, it does an [anonymous computer count](#anonymous-computer-count), which you can turn off.

[![Download totali / Total downloads](https://img.shields.io/github/downloads/Tures55/tures55-dictator-windows/total?label=download%20totali&style=for-the-badge&color=brightgreen)](https://github.com/Tures55/tures55-dictator-windows/releases/latest)

### ⭐ [Ti piace? Metti una stella / Like it? Star this project](https://github.com/Tures55/tures55-dictator-windows)

Basta un clic sulla stella ⭐ in alto a destra di questa pagina: aiuta altre persone a trovarlo. / One click on the ⭐ at the top right of this page helps others find it.

## 🎬 Video guida / Video guide

[![Guarda la guida in video / Watch the video guide](https://img.youtube.com/vi/fAtKPOxLC7g/maxresdefault.jpg)](https://youtu.be/fAtKPOxLC7g)

**[▶️ Italiano](https://youtu.be/fAtKPOxLC7g)** · **[▶️ English](https://youtu.be/QWiQ2Wp5qPg)**

Dall'installazione alla traduzione dal vivo, in 4 minuti. / From installation to live translation, in 4 minutes.

![Tures55 Dictator: il testo compare mentre parli / text appears while you speak](presentazione/dettatura_it.gif)

## ⬇️ Scarica / Download

### **[⬇️ Scarica Tures55 Dictator per Windows / Download for Windows](https://github.com/Tures55/tures55-dictator-windows/releases/download/v1.2.5/Tures55Dictator-1.2.5-Setup.exe)**

Il clic scarica subito `Tures55Dictator-1.2.5-Setup.exe` (circa 30 MB): aprilo e segui i passi. Non servono permessi di amministratore. Al primo avvio il programma scarica da solo il modello di riconoscimento vocale (circa 530 MB, una volta sola).
One click downloads `Tures55Dictator-1.2.5-Setup.exe` (about 30 MB): open it and follow the steps. No administrator rights needed. On first start the program downloads the speech recognition model by itself (about 530 MB, only once).

> Windows SmartScreen potrebbe avvisare che il programma non è firmato: scegli «Ulteriori informazioni» → «Esegui comunque».
> Windows SmartScreen may warn that the program is unsigned: choose "More info" → "Run anyway".

<sub>Tutte le versioni / All versions: [Releases](https://github.com/Tures55/tures55-dictator-windows/releases)</sub>

### Cosa serve / What you need

- Windows 10 o 11 a 64 bit e un microfono. / Windows 10 or 11, 64-bit, and a microphone.
- Consigliata una scheda video NVIDIA, AMD o Intel con driver aggiornati (Vulkan): una frase si trascrive in pochi centesimi di secondo. Senza scheda video adatta funziona lo stesso sul processore, un po' più lentamente. / Recommended: an NVIDIA, AMD or Intel graphics card with up-to-date drivers (Vulkan): a sentence is transcribed in a few hundredths of a second. Without a suitable card it still works on the processor, a bit slower.
- Circa 700 MB liberi su disco. / About 700 MB of free disk space.
- Per la traduzione (facoltativa): altri 5,2 GB su disco, scaricati solo la prima volta che la usi. / For translation (optional): another 5.2 GB of disk space, downloaded only the first time you use it.

---

## 🇮🇹 Italiano

### Come si usa, in breve

1. Metti il cursore dove vuoi scrivere (Word, Blocco note, posta, chat, il campo di ricerca del browser…).
2. Premi **Ctrl+Spazio**, oppure fai **clic con la rotellina** del mouse dentro il campo di testo.
3. Senti **due note brevi che salgono**: l'icona vicino all'orologio diventa **rossa** e puoi parlare.
4. Le parole compaiono **mentre parli**. Quando fai una pausa la frase viene **ricontrollata e corretta** da sola (maiuscole, punteggiatura, numeri in cifre).
5. Non serve spegnerla: dopo **8 secondi di silenzio** si spegne da sola, con **due note basse che scendono**. Puoi anche spegnerla subito con Ctrl+Spazio o con un altro clic della rotellina.

### 1. Installazione

L'installazione è quella classica di Windows e non chiede permessi di amministratore. Puoi scegliere di **avviarlo insieme a Windows**, così è sempre pronto.

| Licenza | Cartella | Opzioni |
|---|---|---|
| ![](presentazione/installazione_licenza_it.png) | ![](presentazione/installazione_cartella_it.png) | ![](presentazione/installazione_opzioni_it.png) |

### 2. Primo avvio: il modello

La prima volta il programma scarica il modello di riconoscimento vocale **Cohere Transcribe 2 Nano** (circa 530 MB). Si vede una finestra con la barra di avanzamento; poi il programma funziona anche senza Internet.

![Scaricamento del modello](presentazione/primo_avvio_it.png)

### 3. L'icona vicino all'orologio

Tures55 Dictator vive nell'area di notifica, vicino all'orologio, con un'icona a forma di microfono. Il colore dice cosa sta facendo:

| Colori dell'icona | Menu (tasto destro sull'icona) |
|---|---|
| ![Grigia = spento, rossa = ascolto, gialla = caricamento, vuota = a riposo](presentazione/icona_it.png) | ![Menu dell'icona](presentazione/menu_it.png) |

Dal menu: **Accendi / spegni la dettatura** (anche con un clic sinistro sull'icona), **Traduzione**, **Libera la memoria**, **Impostazioni**, **Avvia con Windows**, **Apri il registro** (utile se qualcosa non va) ed **Esci**.

### 4. Dettare

Il testo compare dove c'è il cursore, **parola per parola**, scritto come se lo digitassi tu: **gli appunti non vengono toccati**. Se prima di dettare **selezioni del testo**, la dettatura lo **sostituisce**.

![Dettatura dal vivo](presentazione/dettatura_it.gif)

### 5. Il clic con la rotellina

Il modo più comodo: un **clic con la rotellina** del mouse dentro un campo di testo. Il programma guarda cosa c'è sotto il puntatore: se è un campo dove si può scrivere accende la dettatura; se è un **collegamento** o una pagina, il clic funziona **come sempre** (per esempio apre il collegamento in una nuova scheda).

![Clic con la rotellina: il collegamento si apre come sempre, nel campo parte la dettatura](presentazione/rotellina_it.gif)

Nelle impostazioni puoi scegliere: rotellina **solo nei campi di testo** (consigliato), **ovunque**, oppure **mai**.

### 6. Impostazioni

![Impostazioni](presentazione/impostazioni_it.png)

- **Combinazione da tastiera**: Ctrl+Spazio di serie, si può cambiare.
- **Clic con la rotellina**: solo nei campi di testo, ovunque, mai.
- **Scheda video / processore**: automatico, oppure una scheda precisa (NVIDIA, AMD, Intel) o il processore.
- **Lingua parlata**: 14 lingue — italiano, inglese, francese, tedesco, spagnolo, portoghese, olandese, polacco, greco, arabo, cinese, giapponese, coreano, vietnamita.
- **Microfono**: quello predefinito di Windows o uno a scelta.
- **Pausa che chiude la frase**: dopo quanto silenzio la frase viene corretta.
- **Sensibilità al volume**: più basso = va bene anche con una **voce debole**; il programma si adatta comunque al rumore della stanza.
- **Spegni dopo tanti secondi di silenzio**: 8 di serie (0 = mai).
- **Libera la memoria dopo tanti minuti senza dettare**: 10 di serie (0 = mai).
- **Scrivi parola per parola**, **numeri in cifre**, **suoni di acceso e spento**: si possono spegnere.

### 7. Liberare la memoria della scheda video

Novità della 1.2.5. Quando è pronto, il modello occupa da 0,6 a circa 1 GB di memoria della scheda video. Se non detti, Tures55 Dictator
la restituisce tutta e **resta pronto ai comandi**:

- **da solo**, dopo **10 minuti** senza dettare (si cambia nelle impostazioni; `0` = mai);
- **subito**, quando vuoi: clic destro sull'icona → **Libera la memoria**.

A riposo l'icona è **vuota, solo il contorno**. Per ripartire usa i comandi di sempre: rotellina, pressione lunga
o combinazione. Il microfono ascolta subito, mentre il modello si ricarica (poco più di un secondo sulla nostra
scheda di prova): **le prime parole non si perdono**, compaiono solo un attimo dopo.
«Libera la memoria» spegne anche il motore di traduzione, se l'ha acceso Tures55 Dictator (circa 5,5 GB); quello
usato da Tures55 Translator non viene toccato. Mentre detti o traduci la memoria non viene mai liberata.

| Misure su RTX 3060 | Memoria della scheda video |
|---|---|
| Appena pronto | 551 MB |
| Dopo molte frasi lunghe | 751 MB |
| **A riposo** | **0 MB** |
| Dopo la ricarica | 554–580 MB |

### 8. Trascrizione e traduzione

Novità della 1.2.0: scrive quello che dici **e subito sotto la traduzione**, in una di 20 lingue.

- **Pressione lunga della rotellina** (tienila premuta circa un secondo) sul campo di testo, oppure **Ctrl+Maiusc+Spazio**: accende trascrizione e traduzione insieme. Accanto al mouse compare la scritta **viola** «Trascrizione e traduzione attiva».
- Quando **smetti di parlare per 2 secondi**, sotto la frase compare la traduzione.
- **Di nuovo pressione lunga**, oppure un **clic breve**: spegne tutto.
- Il **clic breve** della rotellina, come sempre, accende **solo la trascrizione**.

![Trascrizione e traduzione dal vivo](presentazione/traduzione_it.gif)

La traduzione è fatta sul tuo computer dal modello **Hy-MT3 7B** (Tencent) con **llama.cpp**. La prima volta Tures55 Dictator ti chiede se scaricare il motore di traduzione (**circa 5,2 GB, una volta sola**); mentre scarica vedi la barra e i minuti che mancano, e con **Annulla** la volta dopo riprende da dove era arrivato.

| La domanda | Lo scaricamento | Le impostazioni |
|---|---|---|
| ![](presentazione/motore_domanda_it.png) | ![](presentazione/motore_scarico_it.png) | ![](presentazione/impostazioni_traduzione_it.png) |

Nelle impostazioni scegli la **lingua della traduzione**, **quando tradurre** (alla fine della dettatura oppure a ogni frase) e **come scriverla** (la frase e poi la traduzione, oppure solo la traduzione).

### Riservatezza

L'audio e i testi **non lasciano mai il computer**: niente account, niente pubblicità. Funziona anche senza Internet.

### Conteggio anonimo dei computer

Una volta al giorno il programma scarica un file di pochi byte da GitHub: serve solo a contare quanti computer lo usano. Non manda nomi, codici o contenuti. Come per ogni scaricamento, GitHub vede l'indirizzo Internet; noi vediamo solo il totale.

Si spegne quando vuoi: clic destro sull'icona vicino all'orologio → **Impostazioni…** → togli la spunta a **«Conteggio anonimo dei computer»** → **Salva e riavvia**. Senza Internet il conteggio salta e il programma funziona lo stesso.

### Domande frequenti

- **Non sento i suoni / non scrive niente**: controlla il microfono nelle impostazioni e guarda il registro (menu dell'icona → Apri il registro).
- **Ctrl+Spazio non funziona**: un altro programma la usa già (il programma te lo dice con un avviso): scegli un'altra combinazione nelle impostazioni.
- **Disinstallare**: Impostazioni di Windows → App → Tures55 Dictator.

Usa il modello **Cohere Transcribe 2 Nano** (Cohere, Apache 2.0) con il motore **transcribe.cpp** (MIT); per la traduzione **Hy-MT3 7B** (Tencent, Apache 2.0) con **llama.cpp** (MIT). Grazie a chi li ha creati.

### Licenza
Gratuito per uso personale. Puoi condividere l'installatore originale, gratis e senza modificarlo, indicando questa pagina ufficiale: https://github.com/Tures55/tures55-dictator-windows

Se ti è utile puoi sostenerlo: https://buymeacoffee.com/tures1955

---

## 🇬🇧 English

### How to use it, in short

1. Put the cursor where you want to write (Word, Notepad, mail, chat, the browser's search box…).
2. Press **Ctrl+Space**, or **middle-click** (click the mouse wheel) inside the text field.
3. You hear **two short rising notes**: the icon next to the clock turns **red** and you can speak.
4. Words appear **while you speak**. When you pause, the sentence is **checked again and corrected** by itself (capitals, punctuation, numbers as digits).
5. No need to turn it off: after **8 seconds of silence** it turns off by itself, with **two low falling notes**. You can also stop it right away with Ctrl+Space or another middle-click.

### 1. Installation

A standard Windows installation, no administrator rights needed. You can choose to **start it with Windows**, so it's always ready.

| License | Folder | Options |
|---|---|---|
| ![](presentazione/installazione_licenza_en.png) | ![](presentazione/installazione_cartella_en.png) | ![](presentazione/installazione_opzioni_en.png) |

### 2. First start: the model

The first time, the program downloads the **Cohere Transcribe 2 Nano** speech recognition model (about 530 MB), with a progress window. After that, the program also works offline.

![Model download](presentazione/primo_avvio_en.png)

### 3. The icon next to the clock

Tures55 Dictator lives in the notification area, next to the clock, with a microphone icon. Its color tells you what it's doing:

| Icon colors | Menu (right-click the icon) |
|---|---|
| ![Grey = off, red = listening, yellow = loading, hollow = resting](presentazione/icona_en.png) | ![Icon menu](presentazione/menu_en.png) |

From the menu: **Turn dictation on / off** (also with a left click on the icon), **Translation**, **Free memory**, **Settings**, **Start with Windows**, **Open the log** (useful if something goes wrong) and **Exit**.

### 4. Dictating

Text appears where the cursor is, **word by word**, typed as if you were typing it: **the clipboard is never touched**. If you **select some text** before dictating, the dictation **replaces** it.

![Live dictation](presentazione/dettatura_en.gif)

### 5. The middle click

The easiest way: **click the mouse wheel** inside a text field. The program looks at what's under the pointer: if it's a field you can type in, it turns dictation on; if it's a **link** or a page, the click works **as usual** (for example it opens the link in a new tab).

![Middle-click: the link opens as usual, in the field dictation starts](presentazione/rotellina_en.gif)

In the settings you can choose: middle-click **only in text fields** (recommended), **everywhere**, or **never**.

### 6. Settings

![Settings](presentazione/impostazioni_en.png)

- **Keyboard shortcut**: Ctrl+Space by default, can be changed.
- **Middle click**: only in text fields, everywhere, never.
- **Graphics card / processor**: automatic, or a specific card (NVIDIA, AMD, Intel) or the processor.
- **Spoken language**: 14 languages — Italian, English, French, German, Spanish, Portuguese, Dutch, Polish, Greek, Arabic, Chinese, Japanese, Korean, Vietnamese.
- **Microphone**: the Windows default or one you choose.
- **Pause that ends the sentence**: how much silence before the sentence is corrected.
- **Volume sensitivity**: lower = works even with a **soft voice**; the program also adapts to the room's background noise.
- **Turn off after seconds of silence**: 8 by default (0 = never).
- **Free the memory after this many minutes without dictating**: 10 by default (0 = never).
- **Type word by word**, **numbers as digits**, **on/off sounds**: can be turned off.

### 7. Freeing the graphics card memory

New in 1.2.5. When ready, the model takes from 0.6 to about 1 GB of graphics card memory. When you are not dictating, Tures55 Dictator
gives all of it back and **stays ready for your commands**:

- **by itself**, after **10 minutes** without dictating (adjustable in the settings; `0` = never);
- **right away**, whenever you like: right-click the icon → **Free memory**.

While resting, the icon is **hollow, just an outline**. To start again use the usual commands: middle-click, long press
or shortcut. The microphone listens immediately while the model reloads (a little over one second on our test
card): **your first words are not lost**, they just appear a moment later.
"Free memory" also stops the translation engine if Tures55 Dictator started it (about 5.5 GB); the one used by
Tures55 Translator is left alone. Memory is never freed while you are dictating or translating.

| Measured on an RTX 3060 | Graphics card memory |
|---|---|
| Just ready | 551 MB |
| After many long sentences | 751 MB |
| **Resting** | **0 MB** |
| After reloading | 554–580 MB |

### 8. Dictation and translation

New in 1.2.0: it types what you say **and, right below, the translation**, in one of 20 languages.

- **Long press of the mouse wheel** (hold it about one second) on the text field, or **Ctrl+Shift+Space**: turns dictation and translation on together. A **purple** label "Dictation and translation on" appears next to the pointer.
- When you **stop talking for 2 seconds**, the translation appears below the sentence.
- **Long press again**, or a **short click**: turns everything off.
- A **short click** of the wheel, as always, turns on **dictation only**.

![Live dictation and translation](presentazione/traduzione_en.gif)

Translation runs on your computer with Tencent's **Hy-MT3 7B** model and **llama.cpp**. The first time, Tures55 Dictator asks whether to download the translation engine (**about 5.2 GB, only once**); while it downloads you see the bar and the minutes left, and after **Cancel** it resumes where it left off next time.

| The question | The download | The settings |
|---|---|---|
| ![](presentazione/motore_domanda_en.png) | ![](presentazione/motore_scarico_en.png) | ![](presentazione/impostazioni_traduzione_en.png) |

In the settings you choose the **translation language**, **when to translate** (when you stop dictating, or after each sentence) and **how to type it** (the sentence then the translation, or only the translation).

### Privacy

Audio and text **never leave your computer**: no account, no ads. It also works offline.

### Anonymous computer count

Once a day the program downloads a tiny file from GitHub, only to count how many computers use it. It sends no names, identifiers or content. As with any download, GitHub sees the Internet address; we only see the total.

Turn it off whenever you like: right-click the icon near the clock → **Settings…** → untick **"Anonymous computer count"** → **Save and restart**. Without Internet the count is skipped and the program works all the same.

### FAQ

- **No sounds / nothing is typed**: check the microphone in the settings and look at the log (icon menu → Open the log).
- **Ctrl+Space doesn't work**: another program already uses it (you get a notice): choose another shortcut in the settings.
- **Uninstall**: Windows Settings → Apps → Tures55 Dictator.

Uses the **Cohere Transcribe 2 Nano** model (Cohere, Apache 2.0) with the **transcribe.cpp** engine (MIT); for translation **Hy-MT3 7B** (Tencent, Apache 2.0) with **llama.cpp** (MIT). Thanks to their authors.

### License
Free for personal use. You may share the original installer, free of charge and unmodified, linking to this official page: https://github.com/Tures55/tures55-dictator-windows

If you find it useful you can support it: https://buymeacoffee.com/tures1955
