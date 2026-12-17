# Week 02 — Seeking and Importing Data

> **วิชา:** 1312414 Data Science · **ผู้สอน:** Satida Sookpong · **ที่มา:** `docs/Week-02/Week02_Lecture.pptx.pdf`, `lab/Week-02/Week02_Lab_Data_Import.ipynb` · **ตำรา:** McKinney, *Python for Data Analysis* 3rd Ed. (2022) บท 5–6; Ozdemir (2024) บท 3, 14

## TL;DR
- Week 2 อยู่ที่ขั้น 2 ของกระบวนการ data science: **Obtain the data** ตรวจที่มา คุณภาพ bias และจริยธรรมตั้งแต่ต้น
- เลือก format ให้ถูก: CSV/Excel ไม่เก็บชนิดข้อมูล (ต้องเดา) ส่วน **Parquet เก็บ dtype ไว้ เล็กและเร็วกว่า** อ่านเฉพาะคอลัมน์ได้
- ไฟล์จริงสกปรกเสมอ: `read_csv(skiprows, na_values, thousands, parse_dates)` · ไทยเก่าใช้ `encoding="cp874"` · ส่งต่อให้ Excel ใช้ `utf-8-sig`
- pandas จับคู่ตาม **label ไม่ใช่ตำแหน่ง** (index alignment) · `loc` รวมจุดปลาย, `iloc` ไม่รวม
- Web API: `requests.get(..., timeout=10)` + `raise_for_status()` ทุกครั้ง, เว้นระยะ request, เก็บ API key ใน environment variable
- กฎหมายและจริยธรรม: PDPA 2562, `robots.txt`, Terms of Service, ลบ PII ก่อนแชร์

## 1. แนวคิดหลัก

### 1.1 แหล่งข้อมูล (Part 1)
| แหล่ง | ตัวอย่าง | วิธีเข้าถึง / ข้อควรระวัง |
|---|---|---|
| Relational DB | ระบบขาย บัญชี CRM | SQL (สัปดาห์ 3) |
| Files / spreadsheets | ไฟล์ export | `read_csv`, `read_excel` |
| Cloud storage / logs | JSON, Parquet | `read_json`, `read_parquet` |
| Message queue | Kafka (real-time) | ทีม data engineer ดูแล |
| Open government data | data.go.th, Air4Thai | อ่าน metadata และ license |
| Web API | แผนที่ สภาพอากาศ GitHub | rate limit, API key |
| Website | ราคา รีวิว ข่าว | `robots.txt`, ToS |
| Public dataset | Kaggle, UCI | ตรวจที่มาและความทันสมัย |
| Survey | แบบสอบถาม | sampling bias, PDPA |

- **คำถามก่อนใช้ชุดข้อมูล:** ครบถ้วนถูกต้องไหม · มาจากไหน · ทันสมัยแค่ไหน · ตรงมาตรฐานไหม (หน่วย รหัส รูปแบบ)
- **Metadata** = data about data: *dataset-level* (ผู้เผยแพร่ วันอัปเดต license) และ *column-level / data dictionary* (ความหมาย หน่วย ชนิด ค่าที่เป็นไปได้ ความหมายของค่าว่าง)
- **อ่าน CSV จาก URL ได้ตรง:** `pd.read_csv(url, encoding="utf-8-sig")` แล้วเก็บสำเนาในเครื่อง (`to_parquet`) กันลิงก์เปลี่ยน พร้อมจดวันที่ดาวน์โหลด

### 1.2 รูปแบบไฟล์
| Format | โครงสร้าง | เก็บ dtype? | ฟังก์ชัน |
|---|---|---|---|
| CSV / TSV | Structured | ไม่ | `read_csv` |
| Excel | Structured | บางส่วน | `read_excel` |
| JSON | Semi-structured | บางส่วน | `read_json`, `json_normalize` |
| HTML / XML | Semi-structured | ไม่ | `read_html`, `read_xml` |
| Parquet | Structured (columnar) | ใช่ | `read_parquet` |
| SQL | Structured | ใช่ | `read_sql` |

เลือกผิด format → ไทยเพี้ยน, ตัวเลขกลายเป็นข้อความ, เลข 0 นำหน้าหาย

### 1.3 กฎหมายและจริยธรรม
- **PDPA พ.ศ. 2562:** ต้องมีฐานทางกฎหมาย (เช่น ความยินยอม) · เก็บเท่าที่จำเป็น ใช้ตามวัตถุประสงค์ที่แจ้ง · ข้อมูลอ่อนไหว (สุขภาพ ศาสนา) ระวังเป็นพิเศษ
- **เก็บอย่างรับผิดชอบ:** อ่าน ToS · ใช้ API ทางการถ้ามี · เว้นระยะ request และ cache · ลบ/แปลง PII ก่อนแชร์ · API key อยู่ใน environment variable หรือ Colab Secrets ไม่ commit `.env`

### 1.4 pandas Series และ DataFrame (Part 2)
- **Series** = values + index · เข้าถึงด้วย label · vectorized · สร้างจาก dict แล้วกำหนด `index=` ได้ (label ที่ไม่มี → `NaN`) · ตรวจด้วย `isna()` / `notna()`
- **Index alignment:** `s1 + s2` จับคู่ตาม label, ไม่ตรง → `NaN` · ใช้ `s1.add(s2, fill_value=0)` เพื่อเติม 0
- **DataFrame:** สร้างจาก dict ของ list, list ของ dict, 2D ndarray, dict ของ Series, JSON จาก API · สำรวจด้วย `head`, `info`, `dtypes`, `shape`
- **`reindex`** จัด index ใหม่ (ไม่มี → NaN, `method="ffill"` เติมค่าก่อนหน้า) · **`drop`** คืน object ใหม่
- **การเลือกข้อมูล:** `df["col"]` → Series · `df[["a","b"]]` → DataFrame · `loc` (label, รวมปลาย) · `iloc` (ตำแหน่ง, ไม่รวมปลาย) · `df[mask]` · `at`/`iat` ค่าเดียว
- **Boolean filter:** ใช้ `&` `|` `~` พร้อมวงเล็บ (ไม่ใช่ `and`/`or`) · `isin` กรองหลายค่า · แก้ค่าด้วย `df.loc[mask, "col"] = v`
- **`map` / `apply`:** `map` ทีละค่าใน Series · `apply` ทั้งคอลัมน์ (`axis=0`) หรือแถว (`axis="columns"`) · ถ้ามีฟังก์ชันสำเร็จรูปให้ใช้ก่อน (เร็วกว่า)
- **เรียงและสรุป:** `sort_values`, `sort_index`, `rank(method="min")`, `describe`, `value_counts(normalize=True)`, `unique/nunique`, `corr` (สัปดาห์ 6)

### 1.5 อ่านและเขียนไฟล์ (Part 3)
`read_csv` มี 5 กลุ่มพารามิเตอร์:

| กลุ่ม | แก้ปัญหา | พารามิเตอร์ |
|---|---|---|
| Indexing | เลือก index/ชื่อคอลัมน์ | `index_col`, `header`, `names` |
| Type inference | dtype, ค่าหาย | `dtype`, `na_values`, `converters` |
| Date/time | แปลงวันที่ | `parse_dates`, `date_format` |
| Iterating | ไฟล์ใหญ่ | `chunksize`, `nrows`, `usecols` |
| Unclean data | หัวรายงาน เลขมีจุลภาค | `skiprows`, `skipfooter`, `thousands` |

- **Thai encoding:** `utf-8` (เว็บ/API) · `utf-8-sig` (CSV จาก Excel, มี BOM) · `cp874`/TIS-620 (ระบบเก่า Windows ไทย) · เจอ `UnicodeDecodeError` ให้ลอง `cp874` แล้วเขียนกลับเป็น `utf-8-sig`
- **Excel:** `pd.ExcelFile(...).sheet_names/.parse()` · `read_excel(sheet_name=None)` ได้ dict ของทุก sheet · ต้องมี `openpyxl` · ระวัง merged cells
- **เขียนออก:** `to_csv(index=False, encoding="utf-8-sig")`, `na_rep`, `to_excel`, `to_parquet`, `to_json(orient="records", force_ascii=False)`
- **JSON ซ้อน:** `json.loads` → dict/list · `json_normalize` แตก dict ซ้อนเป็นคอลัมน์ · `record_path` แตก list เป็นแถว · `meta` คงข้อมูลระดับบน

### 1.6 Web API และ scraping (Part 4)
- วงจร: client ส่ง HTTP request (URL, params, headers) → server ตอบ status code + body (ส่วนใหญ่ JSON)
- **Status code:** 200 สำเร็จ · 400/404 request ผิดหรือไม่พบ · 401/403 ไม่มีสิทธิ์ · 429 เรียกถี่เกิน (รอแล้วลองใหม่) · 500+ server มีปัญหา
- **Rate limit:** GitHub ไม่ยืนยันตัวตน 60 ครั้ง/ชม./IP (ใช้ Wi-Fi เดียวกันทั้งห้องอาจได้ 403 พร้อมกัน)
- **Pagination:** `page`, `per_page` วนจนได้ list ว่าง · จัดการ 429 ด้วย `time.sleep` · จำกัดจำนวนหน้ากันวนไม่จบ
- **`pd.read_html`** อ่านเฉพาะข้อมูลใน `<table>` คืน list ของ DataFrame · `attrs={"id": ...}` เลือกตาราง · อ่านจาก string ต้องห่อ `StringIO`
- **BeautifulSoup** ใช้เมื่อข้อมูลไม่อยู่ใน table (การ์ดสินค้า ข่าว รีวิว) · พังเมื่อโครงสร้างเว็บเปลี่ยน · หน้าที่โหลดด้วย JavaScript ต้องใช้ Selenium/Playwright

## 2. เลือกวิธีนำเข้าข้อมูล
| สถานการณ์ | วิธีที่เหมาะ | เหตุผล |
|---|---|---|
| CSV จาก data.go.th | `read_csv(url, encoding=...)` | ง่ายที่สุด |
| ข้อมูลอัปเดตทุกชั่วโมง | Web API + scheduler | ได้ข้อมูลล่าสุดอัตโนมัติ |
| ตารางบนหน้าเว็บ | `read_html` | ไม่ต้องเขียน parser |
| การ์ดสินค้าบนเว็บ | `requests` + BeautifulSoup | ข้อมูลไม่อยู่ใน table |
| ข้อมูลในระบบบริษัท | SQL (สัปดาห์ 3) | ดึงเฉพาะที่ต้องใช้ |

## 3. โค้ดที่ต้องจำ
```python
# CSV สกปรก
df = pd.read_csv("sales_raw.csv", skiprows=2, na_values=["-", "N/A"],
                 thousands=",", parse_dates=["date"])
# ไฟล์ไทยเก่า → ส่งต่อ Excel
prov = pd.read_csv("province_th.csv", encoding="cp874")
prov.to_csv("out.csv", index=False, encoding="utf-8-sig")
# Excel ทุก sheet
sheets = pd.read_excel("report.xlsx", sheet_name=None)
half = pd.concat(sheets, names=["quarter", None]).reset_index(level="quarter")
# JSON ซ้อน → 1 แถวต่อ 1 item
pd.json_normalize(orders, record_path="items", meta=["order_id", ["customer", "tier"]])
# API
resp = requests.get(url, params={"per_page": 30}, timeout=10)
resp.raise_for_status(); data = resp.json()
# Parquet อ่านเฉพาะคอลัมน์
pd.read_parquet("big.parquet", columns=["ts", "branch"])
```

## 4. สรุป Lab 2 (Lab: `Week02_Lab_Data_Import.ipynb`)
ข้อมูลทั้งหมดเป็นไฟล์สมมุติใน `lab2_data/` (สร้างจาก cell Setup) รันได้ offline ยกเว้น Part 5 ที่มีไฟล์สำรอง

| Part | งาน | ผลลัพธ์ที่ตรวจ |
|---|---|---|
| 1 Series | `cups` กรอง ≥ 100 แก้ว, `idxmax`; alignment `add(fill_value=0)` | best_day = Fri · naive มี NaN 2 ค่า |
| 2 DataFrame | `isin`, `iloc`, สร้าง `margin`/`profit`, `nlargest`, `rank` | top3 = Latte, Americano, Mocha |
| 3 read_csv | อ่าน `sales_raw.csv`, `province_th.csv` (cp874), เขียน `utf-8-sig`, `nrows/usecols/chunksize` | total_revenue = 93,880 · missing = [0,0,2,2] · central_avg = 7,650 |
| 4 Excel/JSON | รวมทุก sheet, `json_normalize` | Q1 = 3,305,000 · Q2 = 3,472,000 · bronze 120 / gold 605 / silver 70 |
| 5 Web API | ดึง issue ของ pandas จาก GitHub (fallback เป็นไฟล์) สร้าง `author`, `label_names`, `bug_share` | n_labels ตรงกับ data |
| 6 CSV vs Parquet | เขียน 200,000 แถว เปรียบเทียบขนาด/เวลา/dtype | Parquet คง `category` ไว้ |
| 7 Mini challenge | `read_html` + `map` รวมยอดขายกับจำนวนที่นั่ง | อันดับ Siam > Nonthaburi > Ari > Thonglor, Siam = 623.5 บาท/ที่นั่ง |

## 5. จุดที่มักสับสน / ข้อควรระวัง
- `loc` slice **รวม** จุดปลาย, `iloc` **ไม่รวม**
- เงื่อนไขหลายข้อต้องมีวงเล็บและใช้ `&`/`|`/`~` ไม่ใช่ `and`/`or`
- แก้ค่าตามเงื่อนไขด้วย `df.loc[mask, "col"] = v` คำสั่งเดียว ห้าม chained indexing (`df[mask]["col"] = v`)
- `read_csv` ค่าเริ่มต้นอ่านทุกอย่างเป็นข้อความจนกว่าจะบอก `thousands`, `na_values`, `parse_dates`
- ภาษาไทยเพี้ยนมักเป็นเพราะ encoding ผิด · เปิดดูข้อความไทยทุกครั้งหลังอ่าน
- `read_html` รับ string ตรง ๆ ไม่ได้ในเวอร์ชันใหม่ ต้องห่อ `StringIO`
- ลืม `timeout` / `raise_for_status()` → โปรแกรมค้างหรือเอา error page ไปใช้เป็นข้อมูล
- ห้ามใส่ API key ในโค้ดที่แชร์ · key ที่หลุดขึ้น GitHub ถูกนำไปใช้ได้ทันที
- Lab 2.2 ในไฟล์ส่งงาน: `es_price = menu.loc[...] = 65` ได้ค่า 65 ที่ถูกต้องแต่เป็นการเขียนที่อ่านยาก ควรแยกเป็น 2 บรรทัด

## 6. คำถามทบทวน
1. ทำไม CSV จึงไม่เก็บชนิดข้อมูล และ Parquet ต่างอย่างไร
2. `s1 + s2` กับ `s1.add(s2, fill_value=0)` ให้ผลต่างกันอย่างไรเมื่อ label ไม่ตรงกัน
3. ไฟล์ไทยจากระบบเก่าอ่านแล้วเจอ `UnicodeDecodeError` ควรแก้อย่างไร และเขียนกลับอย่างไรให้ Excel เปิดได้
4. ถ้า API ตอบ 429 ควรทำอะไร และจะป้องกันไม่ให้เกิดได้อย่างไร
5. ข้อมูลอยู่ใน `<table>` กับอยู่ใน card ของสินค้า เลือกเครื่องมืออะไร เพราะอะไร
6. ก่อนใช้ชุดข้อมูลจาก data.go.th ควรตรวจ metadata อะไรบ้าง

## อ้างอิง
- McKinney (2022) *Python for Data Analysis* 3rd Ed. หัวข้อ 5.1–5.3, 6.1–6.3
- Ozdemir (2024) บทที่ 3 (Obtaining the data), 14 (Data ingestion, data quality)
- พระราชบัญญัติคุ้มครองข้อมูลส่วนบุคคล พ.ศ. 2562 · Thailand Open Government Data (data.go.th)
- GitHub Docs: Rate limits / Pagination for the REST API · MDN: HTTP status codes
