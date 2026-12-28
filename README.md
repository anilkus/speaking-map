# Speaking Map

[English](#english) · [Deutsch](#deutsch) · [Español](#español) · [Türkçe](#türkçe)

**https://anilkus.github.io/speaking-map/**

## English

Interactive visualisations that turn speech into a word network that grows as you talk. Watch Atatürk's *Nutuk* (1919-1927) unfold sentence by sentence, or switch on your microphone and map your own speech.

The interface is in Turkish and English (`dil.js`); switch with the button or `?lang=en`.

**Features**

- `nutuk.html`: the full *Nutuk* as a growing word network
- `canli.html`: live network from your microphone, in Turkish and English, with a speech report
- `yukle.html`: network, summary and report from documents, subtitles, audio or video
- `turkce.html`: flags foreign words while you speak Turkish and suggests Turkish ones
- `kelime-bulutu.html`: the 180 most frequent words with example sentences

**Good to know**

- Speech recognition uses the browser's Web Speech API, Whisper in the browser, or both. With Chrome's engine, audio is sent to Google; with Whisper alone it stays on your device.
- Summaries and reports are rule-based (TextRank, MMR, Louvain); no AI service receives your data.
- Method, limits and build steps (in Turkish): [DETAYLAR.md](DETAYLAR.md)

## Deutsch

Interaktive Visualisierungen, die gesprochene Sprache in ein Wortnetz verwandeln, das beim Reden wächst. Sieh zu, wie sich Atatürks *Nutuk* (1919-1927) Satz für Satz entfaltet, oder schalte das Mikrofon ein und kartiere deine eigene Rede.

Die Oberfläche gibt es auf Türkisch und Englisch (`dil.js`); Wechsel per Knopf oder `?lang=en`.

**Funktionen**

- `nutuk.html`: die vollständige *Nutuk* als wachsendes Wortnetz
- `canli.html`: Live-Netz aus dem Mikrofon, auf Türkisch und Englisch, mit Redebericht
- `yukle.html`: Netz, Zusammenfassung und Bericht aus Dokumenten, Untertiteln, Audio oder Video
- `turkce.html`: markiert Fremdwörter beim Türkischsprechen und schlägt türkische vor
- `kelime-bulutu.html`: die 180 häufigsten Wörter mit Beispielsätzen

**Gut zu wissen**

- Die Spracherkennung nutzt die Web Speech API des Browsers, Whisper im Browser oder beides. Bei der Chrome-Engine geht der Ton an Google; nur mit Whisper bleibt er auf deinem Gerät.
- Zusammenfassungen und Berichte sind regelbasiert (TextRank, MMR, Louvain); kein KI-Dienst erhält deine Daten.
- Methode, Grenzen und Build-Schritte (auf Türkisch): [DETAYLAR.md](DETAYLAR.md)

## Español

Visualizaciones interactivas que convierten el habla en una red de palabras que crece mientras hablas. Mira cómo se despliega el *Nutuk* de Atatürk (1919-1927) frase a frase, o enciende el micrófono y dibuja el mapa de tu propio discurso.

La interfaz está en turco e inglés (`dil.js`); se cambia con el botón o con `?lang=en`.

**Funciones**

- `nutuk.html`: el *Nutuk* completo como red de palabras en crecimiento
- `canli.html`: red en directo desde el micrófono, en turco e inglés, con informe del discurso
- `yukle.html`: red, resumen e informe a partir de documentos, subtítulos, audio o vídeo
- `turkce.html`: señala palabras extranjeras mientras hablas turco y propone equivalentes
- `kelime-bulutu.html`: las 180 palabras más frecuentes con frases de ejemplo

**Conviene saber**

- El reconocimiento de voz usa la Web Speech API del navegador, Whisper en el navegador o ambos. Con el motor de Chrome el audio se envía a Google; solo con Whisper se queda en tu dispositivo.
- Los resúmenes e informes se basan en reglas (TextRank, MMR, Louvain); ningún servicio de IA recibe tus datos.
- Método, límites y pasos de generación (en turco): [DETAYLAR.md](DETAYLAR.md)

## Türkçe

Konuşmayı, söylendikçe büyüyen bir kelime ağına çeviren etkileşimli görselleştirmeler. Atatürk'ün *Nutuk*'unu (1919-1927) cümle cümle izle ya da mikrofonu açıp kendi konuşmanın haritasını çıkar.

Arayüz Türkçe ve İngilizce (`dil.js`); düğmeyle ya da `?lang=en` ile değişir.

**Özellikler**

- `nutuk.html`: Nutuk'un tamamı, büyüyen bir kelime ağı olarak
- `canli.html`: mikrofondan Türkçe ve İngilizce canlı ağ ve konuşma raporu
- `yukle.html`: belge, altyazı, ses ya da videodan ağ, özet ve rapor
- `turkce.html`: Türkçe konuşurken yabancı kelimeleri işaretler, Türkçesini önerir
- `kelime-bulutu.html`: en sık geçen 180 kelime ve örnek cümleler

**Bilmekte fayda var**

- Konuşma tanıma için tarayıcının Web Speech API'si, tarayıcıda çalışan Whisper ya da ikisi birlikte kullanılır. Chrome motorunda ses Google'a gider; sadece Whisper'da cihazında kalır.
- Özet ve raporlar kural tabanlıdır (TextRank, MMR, Louvain); hiçbir yapay zeka servisine veri gitmez.
- Yöntem, sınırlar ve yeniden üretme adımları: [DETAYLAR.md](DETAYLAR.md)

---

Code: [MIT](LICENSE). The text of *Nutuk* is in the public domain; the edition's simplification and OCR errors belong to its source.

[Anıl Kuş](https://anilkus.github.io/)
