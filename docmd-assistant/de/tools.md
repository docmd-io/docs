---
title: "Werkzeug-System"
description: "Eigene Tools erstellen und die gehärteten Standard-Dokumentations-Tools von docmd-assistant mit Same-Origin- und SSRF-Schutz einsetzen."
---

`docmd-assistant` enthält ein erweiterbares Tool-System für Dokumentationssuche, Seitenabruf, Same-Origin-Navigation, Kopieren von Code-Snippets und eigene Anwendungsaktionen.

## Eigenes Tool definieren

```typescript
import type { AssistantTool } from 'docmd-assistant';

const statusTool: AssistantTool = {
  name: 'get_service_status',
  description: 'Ruft den aktuellen Status einer API-Region ab.',
  parameters: {
    type: 'object',
    properties: {
      region: { type: 'string', enum: ['eu-west', 'us-east', 'ap-south'] }
    },
    required: ['region']
  },
  execute: async ({ region }) => {
    const res = await fetch(`/api/status/${encodeURIComponent(region)}`);
    return await res.json();
  }
};
```

## Standard-Dokumentations-Tools

`createStandardTools(customSearch?, customReader?)` stellt vier fertige Tools bereit:

| Tool-Name | Parameter | Beschreibung |
| :--- | :--- | :--- |
| `search_documentation` | `{ query, version?, project? }` | Durchsucht den Suchindex (optional nach Version/Projekt gefiltert) oder fällt auf DOM-Überschriften zurück |
| `read_documentation_page` | `{ path }` | Liest Same-Origin-Seiten oder freigegebene öffentliche externe URLs als strukturiertes Markdown |
| `navigate_to_page` | `{ path }` | Navigiert zu validierten Same-Origin-Pfaden oder `#anchor`-Abschnitten |
| `copy_code_snippet` | `{ code }` | Kopiert Code direkt in die Zwischenablage |

## Sicherheitsprüfungen in Standard-Tools

- **Same-Origin-Navigation (`resolveSafeSameOriginUrl`)**: Erlaubt ausschließlich Same-Origin-HTTP(S)-Routen und `#anchor`-Ziele; lehnt `javascript:`, `data:`, `vbscript:`, `//evil.com` und Cross-Origin-Weiterleitungen ab.
- **Schutz vor protokollrelativen URLs (`//host`)**: Ab `v0.1.23` löst `read_documentation_page` jede Eingabe vor dem Aufruf von `customReader` gegen `window.location.origin` auf.
- **SSRF-Filter (`isPrivateOrMetadataHost`)**: Blockiert selbst bei aktiviertem `fetchExternalUrls: true` konsequent `localhost`, RFC1918-, CGNAT-, Link-Local-, IPv6-ULA-Bereiche sowie Cloud-Metadata-Hosts (`169.254.169.254`, `metadata.google.internal`).
