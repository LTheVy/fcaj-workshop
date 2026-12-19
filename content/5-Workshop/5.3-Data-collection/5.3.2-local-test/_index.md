---
title : "Local Collector Runs and Unit Tests"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.3.2 </b> "
---

#### Objective

Verify live connectivity to Open-Meteo APIs, preview fallback CSV coffee price imports, and run TV1's full unit and integration test suite locally.

#### 1. Activate Virtual Environment and Run Weather Collectors

1. In PowerShell, move into `data-collection/` and activate `.venv` (ensure `botocore[crt]` is installed if you authenticate via `aws login`):

```powershell
cd D:\AWS\AgriPulse-team\tv1-data-collection\data-collection
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
python -m pip install "botocore[crt]"
```

2. Run all four weather collector scripts:

```powershell
python -m scripts.run_current
python -m scripts.run_forecast
python -m scripts.run_historical --days 7
python -m scripts.run_verification --days 7
```

**Expected result:** Each script logs all 5 regions (`dl-bmt`, `dl-bh`, `dn-gn`, `ld-dl`, `gl-pl`), ending with `SUCCESS` and `SUMMARY: Successful: 5, Failed: 0`.

![Local Collectors Output](/images/5-Workshop/5.3-Data-collection/local-collectors-run.png)

#### 2. Test Coffee Price Import from Fallback CSV

{{% notice note %}}
Automated price scraping from Chocaphe.vn stays disabled by default (`PRICE_COLLECTION_ENABLED=false`) until source reuse permission is confirmed. Use the sample CSV importer to test without touching the live site.
{{% /notice %}}

1. Run the local sample CSV parser:

```powershell
python -m scripts.import_price_csv
```

2. When importing verified prices to AWS (`dev` or `int`), use `upload_price_csv.py`. **Omitting `--apply` performs a safe `DRY RUN`**; passing `--apply` uses profile `agripulse` and prompts you to type `YES` before writing:

```powershell
# Preview only (DRY RUN - no AWS writes)
python -m scripts.upload_price_csv --file fixtures\price\price_import_template.csv --env int

# Commit to DynamoDB (only after Step 5.3.3 provisions the table)
# python -m scripts.upload_price_csv --file fixtures\price\price_import_template.csv --env int --apply
```

#### 3. Run Unit & Integration Tests with Moto

Execute the `pytest` suite (emulates DynamoDB via Moto and mocks HTTP responses, requiring no AWS credentials):

```powershell
python -m pytest tests/ -q
```

**Expected result:** All **206** tests pass (`206 passed`) in ~15–20 seconds.

![Pytest Pass Output](/images/5-Workshop/5.3-Data-collection/local-pytest-pass.png)

{{% notice warning %}}
**Troubleshooting:** If `pytest` reports missing `moto` or `requests`, confirm `.venv` is active (`(Get-Command python).Source` points to `data-collection\.venv\Scripts\python.exe`) and run `python -m pip install -r requirements-dev.txt`.
{{% /notice %}}

With all local checks passing, you are ready to package and deploy the DataCollector stack to AWS.
