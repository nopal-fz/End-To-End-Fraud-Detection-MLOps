# SMS Fraud Detection (BigQuery → PostgreSQL → FastAPI)

Klasifikasi SMS penipuan berbahasa Indonesia (fraud vs bukan fraud) dengan pipeline data sederhana: data mentah ditarik dari Google BigQuery, disimpan ke PostgreSQL, diproses dengan TF-IDF, dilatih dengan Random Forest, lalu disajikan lewat FastAPI dan Docker.

## Alur

1. **ETL** (`etl/etl_script.py`): query tabel SMS dari BigQuery, simpan ke PostgreSQL sebagai `transactions_mart`.
2. **Preprocessing** (`preprocessing/preprocessing.py`): lowercase, hapus angka dan tanda baca, tokenisasi, stopword removal dan stemming (Sastrawi), lalu TF-IDF.
3. **Training** (`modelling/modelling.py`): Random Forest, split 80/20, `classification_report`; model dan vectorizer disimpan sebagai `model.pkl` dan `tfidf_vectorizer.pkl`.
4. **Serving** (`main.py`): endpoint `POST /predict` menerima teks dan mengembalikan `Fraud` / `Not Fraud`.

## Data

`data/dataset_sms_spam_v2.csv`: 904 SMS berlabel (569 bukan fraud, 335 fraud). `data/transactions_mart_clean.csv` adalah hasil preprocessing.

## Struktur

```
├── etl/etl_script.py             # BigQuery → PostgreSQL
├── preprocessing/preprocessing.py
├── modelling/modelling.py        # training + simpan artefak
├── main.py                       # FastAPI
├── model.pkl, tfidf_vectorizer.pkl
├── data/
├── Dockerfile
└── requirements.txt
```

## Menjalankan API

Artefak model sudah ada di repo, jadi API bisa langsung jalan tanpa BigQuery/PostgreSQL:

```bash
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

Atau dengan Docker:

```bash
docker build -t sms-fraud .
docker run -p 8000:8000 sms-fraud
```

Contoh request:

```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"text": "Pelunasan kartu kredit disc 75%, hub WA 0812xxxx"}'
```

## Melatih ulang

Butuh kredensial BigQuery dan PostgreSQL lokal. Sesuaikan path service account di `etl/etl_script.py` dan URL database di `preprocessing/` dan `modelling/`, lalu:

```bash
python etl/etl_script.py
python modelling/modelling.py
```

## Keterbatasan

- Endpoint `/predict` belum menjalankan cleaning yang sama dengan saat training (stopword + stemming), sehingga ada train/serving skew.
- Kredensial database masih ditulis langsung di script; idealnya lewat environment variable.
- Belum ada test, CI, dan monitoring.

## License

MIT
