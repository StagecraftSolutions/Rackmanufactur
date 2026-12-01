# Request format `rackmanufaktur-request` v1

The configurator sends a request to an order endpoint only after the user clicked "Send request …" and agreed in the
dialog. The endpoint is a separate program (the official one is run privately by TD Solutions); any shop can implement
this format. The request contains **no contact details** – they are entered on the endpoint's own order page – and the
project fields `client` and `note` are emptied.

## Exchange

```
POST <endpoint>                       Content-Type: application/json, body = request (below), max. 8 MB
→ 201 { "id": "<random id>", "url": "https://…/r/<id>" }     the configurator then navigates to url
→ 403 origin not allowed · 413 too large · 415 not JSON · 422 { error, details[] } invalid · 429 too many requests
```

The endpoint must allow the configurator's origin via CORS (`POST`, header `Content-Type`). Default endpoint:
`https://order.stagecraft.solutions/v1/requests`; another one for tests with `index.html?order=<url>`.

## Request

```jsonc
{
  "format": "rackmanufaktur-request",
  "v": 1,
  "app": { "lang": "de", "commit": "5bc40d3…", "sent": "2026-12-01T09:00:00.000Z" },
  "project": { /* project file as saved by the configurator (incl. "lib" snapshot), client and note emptied */ },
  "summary": {
    "title": "Anschlussrack 8 HE",
    "case": { "n": "ProCase Pro Rackmodul · 560 mm", "he": 8, "depth": 482, "art": "ProCase 135508" },
    "weight": "ca. 25,7 kg (10 Positionen ohne Gewicht)",
    "services": { "assemble": true, "wire": false },          // rack-level services
    "modules": [{                                              // every rack item except devices, top to bottom
      "id": "abc123", "title": "Steckerfeld A", "kind": "dpanel", "where": "HE 1 · vorn",
      "make": "kit",                                           // diy | kit | built | null (not a connector panel)
      "parts": [{ "qty": 1, "n": "U-Rackblende 1 HE · 12× D", "art": "Adam Hall 872215" }],
      "cons": [{ "qty": 2, "n": "XLR 3-pol Buchse", "art": "Neutrik NC3FD-L-1", "term": "Lötanschluss (Lötkelche/-ösen)", "lbls": "Loch 1, Loch 2" }]
    }],
    "devices": [{ "n": "Midas DL16", "mk": "Midas", "art": "…", "where": "HE 5–6 · vorn", "proc": "ask" }],   // buy | ask | own
    "bom": [{ "qty": 1, "n": "…", "art": "…", "shop": "Thomann", "price": 9.5, "src": "web", "mod": "Steckerfeld A" }],
    "cables": [{ "no": 1, "label": "Mic 1", "from": "…", "to": "…", "cable": "…", "len": "0,5" }]
  },
  "files": [{ "name": "projekt-steckerfeld-c-ausschnitte.dxf", "text": "0\r\nSECTION\r\n…" }]   // DXF of requested custom panels
}
```

- Texts (`n`, `title`, `where`, `term`) are in the configurator's language (`app.lang`). Prices are EUR incl. VAT from
  the library, for information only – the endpoint prices the request itself.
- `term` is the rear connection from the Stagecraft Library (`connector.rear`): a termination (soldered, screwed …) or
  "plugged" with the rear face (only a cable is needed).
- `files`: at most 40 files, each at most 2 MB, names `[A-Za-z0-9._ ()-äöüß]` ending in `.dxf`, `.csv`, `.json` or `.txt`.
- New optional fields may be added within v1; endpoints must ignore unknown fields. Incompatible changes get `v: 2`.
