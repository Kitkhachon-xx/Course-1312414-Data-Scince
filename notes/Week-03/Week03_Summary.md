# Week 03 — Large Database Management

> **วิชา:** 1312414 Data Science · **ผู้สอน:** Satida Sookpong · **ที่มา:** `docs/Week-03/Week03_Lecture.pptx.pdf`, `lab/Week-03/Week03_Lab_SQL_Large_Data.ipynb` · **ตำรา:** Ozdemir (2024) บทที่ 14; Tanimura (2021) *SQL for Data Analysis*

## TL;DR
- OLTP บันทึกธุรกรรมทีละรายการ (normalized) ส่วน OLAP สรุปข้อมูลจำนวนมาก (denormalized / star schema)
- `WHERE` กรองแถวก่อนรวมกลุ่ม `HAVING` กรองกลุ่มหลังรวม
- ระวัง **fan-out**: JOIN แบบ 1:N ทำให้แถวซ้ำ ต้องคำนวณที่ grain เดียวกันหรือใช้ `COUNT(DISTINCT ...)`
- Window function คำนวณข้ามแถวโดยไม่ยุบแถว (`RANK`, `LAG`, running total)
- ข้อมูลใหญ่: ให้ฐานข้อมูลสรุปก่อนดึง เลือก dtype / `usecols` / `chunksize` และใช้ index, Parquet

## 1. แนวคิดหลัก (Key concepts)

### 1.1 การจัดการข้อมูลในองค์กร
- ข้อมูลกระจายหลายระบบ (POS, CRM, บัญชี, เว็บ) ถ้าไม่จัดการ แต่ละทีมจะได้ตัวเลขไม่ตรงกัน
- ตัวอย่างเส้นทางของออเดอร์กาแฟ: POS → ฐานข้อมูลสาขา → ETL ทุกคืน → data warehouse (`fact_sales` + dimension) → dashboard → analyst query
- สถาปัตยกรรม: ระบบต้นทาง → ETL/ELT → warehouse / lake → data marts → BI dashboard
- **Governance:** ใครเป็นเจ้าของข้อมูล ใครเข้าถึงได้ ใช้อย่างไร
- **Lineage:** ข้อมูลผ่านการแปลงอะไรมาบ้างจากต้นทางถึงรายงาน
- **Entity resolution:** รวมลูกค้าที่มีหลายรหัสให้เป็นคนเดียว
- **Single source of truth:** นิยาม KPI กลางที่ทุกทีมใช้

### 1.2 Relational model
- **Normalization** แยกตารางเพื่อลดข้อมูลซ้ำและป้องกัน update anomaly (เช่น `tier` เก็บที่ `customers` ที่เดียว)
  - 1NF: แต่ละช่องมีค่าเดียว (ผิด: `items = "Latte, Mocha"`)
  - 2NF: ทุกคอลัมน์ขึ้นกับ key ทั้งหมด (ผิด: ราคาสินค้าอยู่ในตารางที่ key คือ (order, item))
  - 3NF: ไม่มีคอลัมน์ขึ้นกับคอลัมน์ที่ไม่ใช่ key (ผิด: เก็บชื่อสาขาใน `orders`)
- **Star schema:** fact table เก็บตัวเลขที่วัด (`revenue`, `qty`) dimension tables เก็บบริบท (วันที่, สินค้า, สาขา) query ง่ายและเร็ว
- ชนิดข้อมูล SQLite: `INTEGER`, `REAL` (ระวังการปัดเศษ), `TEXT` (เก็บวันที่แบบ `'YYYY-MM-DD HH:MM:SS'` ได้และเรียงถูก), `NULL`

### 1.3 SQL สำหรับวิเคราะห์
- กรองด้วย `IN`, `BETWEEN` (รวมขอบ), `LIKE` (`%` กี่ตัวก็ได้, `_` หนึ่งตัว)
- ช่วงวันที่ใช้ `>=` วันแรก และ `<` วันแรกของเดือนถัดไป
- `INNER JOIN` เก็บเฉพาะแถวที่จับคู่ได้ `LEFT JOIN` เก็บทุกแถวฝั่งซ้าย (+ `IS NULL` หาแถวที่ไม่มีคู่)
- `CASE WHEN` สร้างหมวดตามเงื่อนไข · **CTE** (`WITH`) แบ่งปัญหาเป็นขั้นตอน
- `UNION ALL` เก็บค่าซ้ำ `UNION` ตัดค่าซ้ำ (ช้ากว่า)

### 1.4 การทำงานกับข้อมูลใหญ่ใน Python
| ขนาดข้อมูล | เครื่องมือ / เทคนิค |
|---|---|
| < 1 ล้านแถว | pandas ปกติ |
| 1–50 ล้านแถว | pandas + dtype ที่เหมาะ (`category`, `int8`), `usecols`, Parquet |
| ใหญ่กว่า RAM | `chunksize`, query บนไฟล์ |
| หลายร้อย GB ขึ้นไป | cloud warehouse, Spark |

- **Index** ช่วยหาแถวโดยไม่อ่านทั้งตาราง ควรสร้างบนคอลัมน์ที่ใช้ใน `WHERE` / `JOIN` แลกกับพื้นที่และการเขียนที่ช้าลง
- **Parquet** เก็บแยกตามคอลัมน์ บีบอัดดี อ่านเฉพาะคอลัมน์ที่ใช้ และเก็บ dtype ไว้ในไฟล์

## 2. คำศัพท์และนิยาม (Glossary)
| คำศัพท์ | ความหมาย | ตัวอย่าง |
|---|---|---|
| Table (relation) | ตารางเก็บข้อมูลเรื่องเดียว | `orders` |
| Row (record) | 1 รายการ | ออเดอร์ 1001 |
| Column (attribute) | คุณลักษณะที่มีชนิดข้อมูลชัดเจน | `order_ts` |
| Primary key | ค่าที่ระบุแถวไม่ซ้ำ | `order_id` |
| Foreign key | อ้างถึง PK ของอีกตาราง | `orders.customer_id` |

### Data Quality Dimensions
| มิติ | คำถาม | ตัวอย่างปัญหา |
|---|---|---|
| Completeness | ครบไหม | อีเมลลูกค้าหาย 30% |
| Accuracy | ตรงความจริงไหม | ยอดพิมพ์เกิน 1 หลัก |
| Consistency | สอดคล้องกันไหม | `Siam` / `siam` / `SIAM` |
| Timeliness | ทันสมัยไหม | อัปเดตล่าสุด 6 เดือนก่อน |
| Uniqueness | ซ้ำไหม | ลูกค้าคนเดียวมี 2 รหัส |
| Validity | อยู่ในรูปแบบและช่วงที่ถูกไหม | อายุ 250 ปี |

## 3. ตารางเปรียบเทียบ (Compare)

### OLTP vs OLAP
| | OLTP | OLAP |
|---|---|---|
| งานหลัก | Insert / Update / Delete ครั้งละเล็ก | Read / Aggregate ปริมาณมหาศาล |
| โครงสร้าง | normalized | denormalized / star schema |
| Query | สั้น ไม่กี่แถว | ยาว หลายล้านแถว |
| ตัวอย่าง | POS ตอนกดขาย | ยอดขายรายเดือนแยกสาขา |

### ETL vs ELT
| | ETL | ELT |
|---|---|---|
| ลำดับ | Extract → Transform → Load | Extract → Load → Transform |
| แปลงข้อมูล | ก่อนเก็บใน warehouse | เก็บดิบก่อน แล้วแปลงด้วย SQL |
| เหมาะกับ | warehouse แบบดั้งเดิม | cloud warehouse, lakehouse |

### ที่เก็บข้อมูล
| | Database | Data warehouse | Data lake | Lakehouse |
|---|---|---|---|---|
| ข้อมูล | ธุรกรรมปัจจุบัน | ประวัติที่จัดรูปแล้ว | ทุกรูปแบบ ดิบ | ดิบ + จัดรูป |
| Schema | on write | on write | on read | ทั้งสองแบบ |
| ผู้ใช้หลัก | แอปพลิเคชัน | analyst, BI | data scientist | ทุกกลุ่ม |
| ตัวอย่าง | MySQL, PostgreSQL | BigQuery, Snowflake | S3, ADLS | Databricks |

### RANK vs DENSE_RANK vs ROW_NUMBER
| ยอดขาย | RANK | DENSE_RANK | ROW_NUMBER |
|---|---|---|---|
| 500 | 1 | 1 | 1 |
| 420 | 2 | 2 | 2 |
| 420 | 2 | 2 | 3 |
| 300 | 4 | 3 | 4 |

### SQL ↔ pandas
| SQL | pandas |
|---|---|
| `WHERE` | `df[mask]` / `query()` |
| `GROUP BY` + `SUM` | `groupby().sum()` |
| `HAVING` | กรองหลัง `groupby` |
| `JOIN` | `pd.merge()` |
| `CASE WHEN` | `np.select` / `pd.cut` |
| `RANK() OVER` | `groupby().rank()` |
| `LAG() OVER` | `groupby().shift()` |

## 4. โค้ดที่ต้องจำ (Code)
```sql
-- สินค้าขายดีอันดับ 1 ของแต่ละสาขา (Lab 5.2)
WITH units AS (
  SELECT o.branch_id, oi.product_id, SUM(oi.qty) AS units
  FROM orders o JOIN order_items oi ON o.order_id = oi.order_id
  GROUP BY o.branch_id, oi.product_id
),
ranked AS (
  SELECT *, RANK() OVER (PARTITION BY branch_id ORDER BY units DESC) AS rnk
  FROM units
)
SELECT branch_id, product_id, units FROM ranked WHERE rnk = 1 ORDER BY branch_id;

-- ยอดสะสม ส่วนต่างรายวัน และ moving average 7 แถว
SELECT sale_date, revenue,
  SUM(revenue) OVER (ORDER BY sale_date) AS running_total,
  revenue - LAG(revenue) OVER (ORDER BY sale_date) AS diff_prev,
  AVG(revenue) OVER (ORDER BY sale_date
                     ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS ma7
FROM daily_revenue;
```
```python
# ใช้ ? เป็น parameter ป้องกัน SQL injection
df = pd.read_sql("SELECT * FROM orders WHERE order_ts >= ?", con, params=["2026-02-01"])

# อ่านไฟล์ใหญ่เป็นส่วน ๆ
total = pd.Series(dtype="float64")
for chunk in pd.read_csv("orders_big.csv", chunksize=200_000):
    total = total.add(chunk.groupby("branch")["amount"].sum(), fill_value=0)
```

## 5. จุดที่มักสับสน / ข้อควรระวัง (Pitfalls)
- `COUNT(*)` นับแถว แต่ `COUNT(col)`, `SUM`, `AVG` ข้าม `NULL` · เทียบ `NULL` ด้วย `IS NULL` ไม่ใช่ `= NULL`
- Fan-out: 1,000 ออเดอร์ × 2.5 รายการ แล้ว `SUM(order_total)` จะได้เกินจริง ~2.5 เท่า
- `units` (จำนวนชิ้น = `SUM(qty)`) ต่างจาก `revenue` (ยอดเงิน = `SUM(qty * unit_price)`) (เพิ่มเติม)
- หารจำนวนเต็ม: คูณ `100.0` หรือ `1.0` ก่อนหาร
- `LAG` หลายสาขาต้องมี `PARTITION BY`
- อย่าใช้ `SELECT *` กับตารางใหญ่

## 6. คำถามทบทวน (Self-check)
1. ออเดอร์เดียวกันถูกบันทึก 2 ครั้ง ผิดมิติคุณภาพใด
   <details><summary>เฉลย</summary>

   Uniqueness
   </details>
2. `WHERE` กับ `HAVING` ต่างกันอย่างไร
   <details><summary>เฉลย</summary>

   `WHERE` กรองแถวก่อนรวมกลุ่ม `HAVING` กรองกลุ่มหลังรวม
   </details>
3. กลุ่ม C มี 1 แถว `amount = NULL` ค่า `COUNT(*)`, `COUNT(amount)`, `SUM(amount)` คืออะไร
   <details><summary>เฉลย</summary>

   1, 0, NULL
   </details>
4. ยอด 900, 900, 750, 750, 600, 500 ได้ `RANK` และ `DENSE_RANK` อะไร
   <details><summary>เฉลย</summary>

   RANK: 1,1,3,3,5,6 · DENSE_RANK: 1,1,2,2,3,4
   </details>
5. JOIN `orders` กับ `order_items` แล้วอยากนับจำนวนออเดอร์ ต้องเขียนอย่างไร
   <details><summary>เฉลย</summary>

   `COUNT(DISTINCT o.order_id)`
   </details>
6. ไฟล์ CSV 5 GB บน laptop ควรทำอย่างไร
   <details><summary>เฉลย</summary>

   โหลดเข้าฐานข้อมูลแล้ว query หรืออ่านด้วย `chunksize` ไม่โหลดทั้งไฟล์
   </details>

## อ้างอิง
- Ozdemir (2024) บทที่ 14
- Tanimura (2021) *SQL for Data Analysis* บทที่ 1–3
- McKinney (2022) *Python for Data Analysis* หัวข้อ 6.1–6.4, 7.5
- SQLite documentation (sqlite.org)
