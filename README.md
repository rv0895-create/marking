# Marking — zebest 09:50 cutoff

Набір picks для **ручного маркування** з моделі zebest за діапазон **2025-02-03 .. 2026-05-26**.

Особливість: cutoff feature engineering зміщено з 10:00 на **09:50** (експеримент — чи можна отримати такий же якісний прогноз тренду на 10 хв раніше).

## Файл

[`picks_to_label.csv`](picks_to_label.csv) — 1268 рядків.

**Колонки:**

| Колонка | Значення |
|---|---|
| `date` | дата прогнозу, YYYY-MM-DD |
| `ticker` | тікер |
| `direction` | прогноз моделі: `LONG` або `SHORT` |
| `probability` | впевненість моделі (0.25-0.40, нормалізована) |
| `label` | **ЗАПОВНЮЄ МАРКУВАЛЬНИК** — що реально сталось |
| `author` | хто маркував (твоє ім'я / нік) |
| `labeled_at` | timestamp коли промаркував (ISO `YYYY-MM-DDTHH:MM:SS`) |

**367 picks (28.9%) вже промарковані** автоматично — взяті з попереднього batch (`labels_zebest_2025_2026.csv` від Trader 02). Заповнювати треба **порожні label**.

## Як маркувати

1. Клонуй або завантаж `picks_to_label.csv`.
2. Відкрий у Excel, Google Sheets або будь-якому CSV-редакторі.
3. Для кожного рядка з порожнім `label` — глянь графік тікера за дату (10:00→15:55 ET) і встав одне з 6 значень:

| Label | Що це означає |
|---|---|
| `LONG` | Тренд був і пішов вгору (direction == `LONG` ✅). Pick "вгадав". |
| `SHORT` | Тренд був і пішов вниз (direction == `SHORT` ✅). Pick "вгадав". |
| `TREND_WRONG_DIR` | Тренд був, але в **протилежний бік** від прогнозу. Pick "не вгадав напрямок". |
| `NO_TREND-1` | Тренда не було взагалі — пилка / флет. |
| `NO_TREND-2` | Слабкий рух у потрібний бік, але не дотягнув до критеріїв тренду (term ≥ 0.6R, MFE ≥ 1.0R, MAE ≤ 0.7R). |
| `NO_TREND-3` | Сильний рух у потрібний бік на старті, але потім розвернулось (MAE > 0.7R). |

R = ATR(14) Wilder за денними барами до попереднього дня.

4. У `author` встав своє ім'я. У `labeled_at` — поточний timestamp (Excel: `=TEXT(NOW(),"YYYY-MM-DDTHH:MM:SS")` або вручну).
5. Коміть змінений файл або зроби PR.

## Що буде з цими даними

Коли всі рядки заповнені — запустимо `compare_cutoffs.py` для **чесного порівняння** 09:50 vs 10:00 на однакових picks. Попередній експеримент показав −0.015 P_dir, але інтерсект picks був тільки 71% — тут буде fair apples-to-apples.

## Стек моделі (для контексту)

- **Universe:** 297 US large/mid-cap stocks
- **Features:** 78 V3 base + 10 options volume = 88 features
- **Filter:** F6 (rvol≥3) + vix_z30 ∈ [-1, 1] + day-gate + drop bottom-3 sectors
- **Model:** LightGBM dual ranker (LONG/SHORT), monthly walk-forward retrain
- **Direction:** naive `sign(open_return 09:30-09:50)`
- **Cutoff (експ.):** features 09:30-09:50 ET, label window 10:00 → 15:55 ET
