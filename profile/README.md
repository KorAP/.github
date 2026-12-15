<h1 align="center">Explore billions of words</h1>

<p align="center">
  KorAP is the open-source corpus analysis platform of the <a href="https://www.ids-mannheim.de">Leibniz Institute for the German Language (IDS)</a>.<br>
  It is the gateway to the <a href="https://www.ids-mannheim.de/digspra/kl/projekte/korpora/">German Reference Corpus DeReKo</a> – and runs on your own computer, too.
</p>

<p align="center">
  <a href="https://korap.ids-mannheim.de/"><img src="https://raw.githubusercontent.com/KorAP/.github/master/profile/images/button-search.svg" alt="Search DeReKo" height="44"></a>&nbsp;
  <a href="#run-your-own-korap"><img src="https://raw.githubusercontent.com/KorAP/.github/master/profile/images/button-run.svg" alt="Run your own KorAP" height="44"></a>&nbsp;
  <a href="#use-it-from-r-or-python"><img src="https://raw.githubusercontent.com/KorAP/.github/master/profile/images/button-code.svg" alt="Use it from R or Python" height="44"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/KorAP/.github/master/profile/images/korap.png" alt="KorAP showing the matches for “geht” in works by Goethe, one of them opened: “von hier und heute geht eine neue Epoche der Weltgeschichte aus, und ihr könnt sagen, ihr seid dabei gewesen”" width="900">
</p>

## Run your own KorAP

One command starts a KorAP instance with works by Goethe on your computer. All you need is [Docker](https://docs.docker.com/get-started/get-docker/) (or rootless [Podman](https://podman.io/)).

**Linux and macOS**

```bash
curl -s https://raw.githubusercontent.com/KorAP/KorAP-Docker/master/compose.yaml |
  docker compose -p korap -f - --profile open --profile example up
```

**Windows** (in PowerShell, with [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/) running)

```powershell
curl.exe -s https://raw.githubusercontent.com/KorAP/KorAP-Docker/master/compose.yaml |
  docker compose -p korap -f - --profile open --profile example up
```

Then open **[localhost:3543/?q=geht](http://localhost:3543/?q=geht)** and find the quote from the picture above.

## Use your own corpus

Put your TEI XML files into a folder and type `make`: [KorAP-Ingestion](https://github.com/KorAP/KorAP-Ingestion) annotates and indexes them, and starts KorAP on the result.
For an existing index or a login, see [KorAP-Docker](https://github.com/KorAP/KorAP-Docker).

## Use it from R or Python

Get query results, frequencies and collocations right into your scripts with [RKorAPClient](https://github.com/KorAP/RKorAPClient) or [PythonKorAPClient](https://github.com/KorAP/PythonKorAPClient).

<details>
<summary><b>For developers: components and tools</b></summary>
<br>

| | Repository | Purpose |
|---|---|---|
| 🐙 | [Kalamar](https://github.com/KorAP/Kalamar) | Web user interface |
| 🚤 | [Kustvakt](https://github.com/KorAP/Kustvakt) | API, user and access management |
| 🔍 | [Krill](https://github.com/KorAP/Krill) | Lucene-based search index |
| 📝 | [Koral](https://github.com/KorAP/Koral) | Query language translation to KoralQuery |
| 🐳 | [KorAP-Docker](https://github.com/KorAP/KorAP-Docker) | Run all components with one command |

Conversion and annotation tools: [KorAP-XML-TEI](https://github.com/KorAP/KorAP-XML-TEI) ·
[korapxmltool](https://github.com/KorAP/korapxmltool) ·
[KorAP-Tokenizer](https://github.com/KorAP/KorAP-Tokenizer) ·
[Datok](https://github.com/KorAP/Datok)

</details>

---

Found a problem or have a question? [Open an issue](https://github.com/KorAP/Kalamar/issues) – we will take it from there.
