# Finnhub Live

Real-time market data — Python backend + HTML frontend.

## Cara pakai

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Set API token
Edit `server.py` baris ini:
```python
FINNHUB_TOKEN = "ISI_TOKEN_KAMU_DISINI"
```
Atau pakai environment variable (lebih aman):
```bash
export FINNHUB_TOKEN=token_kamu
```

### 3. Jalankan server
```bash
python server.py
```

### 4. Buka browser
Buka file `static/index.html` langsung di browser.
(atau serve dengan `python -m http.server 3000` di folder static)

---

## Deploy ke VPS

### Jalankan Python server
```bash
# Background process
nohup python server.py &

# Atau pakai screen
screen -S finnhub
python server.py
# Ctrl+A D untuk detach
```

### Serve HTML (opsional, kalau mau akses dari luar)
```bash
cd static
python -m http.server 3000
```

Lalu buka browser ke `http://IP_VPS:3000`, ubah WS URL di halaman menjadi `ws://IP_VPS:8765`.

---

## Struktur file
```
finnhub-live/
├── server.py          ← Python backend (WebSocket bridge)
├── requirements.txt
└── static/
    └── index.html     ← HTML frontend (tampilan saja)
```

## Alur data
```
Finnhub WS → server.py → browser (index.html)
                ↑
         subscribe/unsubscribe dari browser
```

## Environment variables
| Variable | Default | Keterangan |
|---|---|---|
| `FINNHUB_TOKEN` | (wajib isi) | API token Finnhub |
| `PORT` | `8765` | Port WebSocket server |
