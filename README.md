# Plugin FlowSharp / FlowSharp plugins

## Italiano

Due plugin per collegare il tuo assistente a FlowSharp:

- **flowsharp-designer**: progetta e modifica flussi FlowSharp, con validazione, anteprima e applicazione del design.
- **flowsharp-mag**: conduce il Metodo M.A.G. di FlowSharp (brief, Measure, Automate, Grow). Dipende dal Designer.

### Requisiti

- Un'installazione FlowSharp di cui hai licenza d'uso.
- Una chiave MCP di FlowSharp con un ruolo adeguato (FlowDesigner o Admin per progettare flussi).

### Installazione dal catalogo

```
claude plugin marketplace add bizcomit/flowsharp-plugins
claude plugin install flowsharp-designer@flowsharp
claude plugin install flowsharp-mag@flowsharp
```

Indirizzo e chiave vengono chiesti all'attivazione di ciascun plugin. In alternativa si passano all'installazione:

```
claude plugin install flowsharp-designer@flowsharp --config flowsharp_base_url=https://<il-tuo-indirizzo> --config flowsharp_mcp_key=<la-tua-chiave>
```

Indirizzo e chiave vanno dati a entrambi i plugin. L'indirizzo è senza barra finale; la chiave non va incollata in chat né in file.

### Chat e lavoro assistito

Per la chat e per il lavoro assistito il plugin si carica come file zip, che si scarica dal prodotto: Impostazioni → «Collega la tua AI».

### Licenza

Vedi il file `LICENSE`.

---

## English

Two plugins to connect your assistant to FlowSharp:

- **flowsharp-designer**: designs and edits FlowSharp flows, with validation, preview and application of the design.
- **flowsharp-mag**: guides the FlowSharp M.A.G. Method (brief, Measure, Automate, Grow). It depends on Designer.

### Requirements

- A FlowSharp installation you are licensed to use.
- A FlowSharp MCP key with a suitable role (FlowDesigner or Admin to design flows).

### Installing from the catalog

```
claude plugin marketplace add bizcomit/flowsharp-plugins
claude plugin install flowsharp-designer@flowsharp
claude plugin install flowsharp-mag@flowsharp
```

Address and key are asked for when each plugin is enabled. Alternatively pass them at install time:

```
claude plugin install flowsharp-designer@flowsharp --config flowsharp_base_url=https://<your-address> --config flowsharp_mcp_key=<your-key>
```

Give address and key to both plugins. The address has no trailing slash; never paste the key in chat or into files.

### Chat and assisted work

For chat and assisted work the plugin is loaded as a zip file, downloaded from the product: Settings → «Connect your AI».

### License

See the `LICENSE` file.
