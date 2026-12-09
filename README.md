# Gemfloppe DNS catalog

`dns-catalog.json` is the resolver list the Gemfloppe app reads at startup and once a day. The app verifies `dns-catalog.sig` with the RSA-2048 key in `public-key.pem`, caches the last good copy on the phone, and falls back to its bundled list when the fetch or the signature fails.

## Format

```json
{
  "schema": 1,
  "version": 20261209,
  "entries": [
    {
      "id": "geohide-eu",
      "name": "GeoHide EU",
      "type": "DOH",
      "address": "https://eu.geohide.ru/dns-query",
      "countryCode": "DE",
      "dot": "eu.geohide.ru",
      "dohUrl": null,
      "ipv4": ["203.0.113.10"],
      "ipv6": [],
      "plainIpv4": true,
      "site": "https://geohide.ru",
      "note": "ChatGPT, Claude, Gemini, Grok",
      "retired": false
    }
  ]
}
```

`type` is `DOH`, `DOT` or `IPV4`. `retired: true` removes a built-in row from the shelf. User-added profiles are never touched.

## Signing

CI signs every change to `dns-catalog.json` with RSA-2048/SHA256 and the `DNS_CATALOG_SIGNING_KEY` secret, then commits `dns-catalog.sig`. The private key never enters this repository. To rotate the key, replace `public-key.pem`, update the app's embedded key, and set a new secret.

The app reads both files from the GitHub contents API on branch `main`:

```
https://api.github.com/repos/maffloppe/gemfloppe-dns/contents/dns-catalog.json?ref=main
https://api.github.com/repos/maffloppe/gemfloppe-dns/contents/dns-catalog.sig?ref=main
```

with `Accept: application/vnd.github.raw`.