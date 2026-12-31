# Accadde oggi

Video verticali di circa 40 secondi per Instagram e TikTok. Ognuno racconta un fatto di scienza accaduto nello stesso giorno di un altro anno.

Le immagini non escono da un generatore di video: scene, movimenti, titoli, musica ed effetti sonori sono **programmi**. Per correggere un video si cambia una riga e si esporta di nuovo.

[![Anteprima del video sul telegrafo](esempio/anteprima.gif)](esempio/telegrafo.mp4)

**[Guarda il video completo, con l'audio](esempio/telegrafo.mp4)**: il telegrafo, 6 gennaio 1838.

## Come nasce un video

1. **Script.** Un file JSON con scene, personaggi e frasi.
2. **Voce.** La legge un modello di sintesi vocale, Kokoro. Dall'audio si ricavano i tempi e i sottotitoli.
3. **Scene.** Sono disegnate in JavaScript su un canvas.
4. **Suoni.** Musica ed effetti sono sintetizzati in Python.
5. **Esportazione.** Un browser disegna i fotogrammi uno per uno e `ffmpeg` li monta con l'audio.
6. **Controllo.** Un programma verifica durata e volume, cerca fotogrammi neri o fermi e trascrive l'audio finale per confrontarlo con il testo.

![Quattro scene del video](esempio/scene.png)

## Le scelte che contano

**Prima la voce, poi i disegni.** È la voce a decidere i tempi. Le scene non usano secondi scritti a mano, ma l'inizio e la fine di ogni sottotitolo. Se una frase si allunga, l'animazione la segue.

**Lo script contiene anche la regia dei sottotitoli.** L'asterisco colora una parola di giallo, la barra apre un nuovo sottotitolo:

```json
{
  "nome": "tre chilometri",
  "scritta": "3 CHILOMETRI",
  "frasi": [
    "Il filo è lungo *tre *chilometri.",
    "Ma gira tutto/intorno alla *stanza."
  ]
}
```

**Un solo corpo, molti costumi.** I personaggi condividono lo stesso corpo disegnato in codice. Cambiano vestiti, capelli, posa ed espressione, così lo stile resta uguale da un video all'altro.

![I personaggi della serie](esempio/personaggi.jpg)

## Strumenti

JavaScript, Python, HTML canvas, Playwright, ffmpeg, Kokoro.

Il progetto è realizzato con l'aiuto di Claude, un'intelligenza artificiale. Anche la voce è sintetica, e i personaggi sono inventati.

## Cosa c'è qui

Questa è una presentazione: contiene un video di esempio e spiega come funziona il progetto. Il codice completo è in una repo privata.
