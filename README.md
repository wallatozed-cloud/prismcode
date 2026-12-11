# PrismCode

Encrypt a message, photo, or file into a colorful, scannable 2D barcode. The recipient opens the same page, photographs the barcode, enters the password, and gets the original content back.

## Files

- `index.html` — web app (loads `core.js` + `app.js`)
- `core.js` — codec: GF(256) Reed–Solomon, framing, homography, marker detection
- `app.js` — WebCrypto, rendering, camera decode, UI
- `prismcode-standalone.html` — **single-file build**; copy this one file anywhere
- `test-core.mjs` — Node test harness for the codec

## Run

Simplest: open `prismcode-standalone.html` in Chrome/Edge/Safari/Firefox. Everything runs locally; no server.

If your browser blocks WebCrypto on `file://`, serve the folder:

```sh
cd /workspace/prismcode
python3 -m http.server 8000
# open http://localhost:8000/
```

## Use

Encode:

1. Pick Text or File/photo, enter the payload.
2. Set a password (Generate makes a strong one). Send this **separately** from the image.
3. Choose grid size / colors. Larger grid = more capacity; 8 colors = ~1.5x capacity but less camera tolerant.
4. Generate, then Download PNG.

Decode:

1. Open Decode, choose the PNG or take a photo.
2. Enter the password.
3. Decode. Text is shown; files get a download button.

Keep all four markers in frame: three corner squares and the small lime square near the bottom-right. Avoid glare and heavy perspective. The decoder auto-detects rotation.

## Capacity (approx, after encryption + error correction)

| Grid | 4 colors | 8 colors |
|---|---:|---:|
| 129×129 | 3.3 KB | 5.1 KB |
| 161×161 | 5.3 KB | 8.2 KB |
| 201×201 | 8.4 KB | 12.9 KB |

Images are auto-downscaled/JPEG-compressed until they fit.

## Security notes

- AES-256-GCM; key from PBKDF2-HMAC-SHA256, 250,000 iterations, 16-byte random salt + 12-byte random nonce.
- The barcode contains only ciphertext. Anyone with the image can attempt password guesses offline — use a long, unique password.
- Reed–Solomon adds 32 parity bytes per 223-byte block (up to 16 symbol corrections per block). A repeated, CRC-checked header survives damage.
- No data leaves the device. No analytics, no network calls.

## Tests

```sh
node test-core.mjs
```

Browser round-trip is covered by `window.__prism.encodeBarcode()` / `decodeDataURL()` in DevTools.
