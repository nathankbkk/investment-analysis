---
name: investment-analysis
description: >
  Generate structured investment summaries combining business analysis, financial health,
  valuation, risks, industry outlook, and catalysts for a Thai investment portfolio.
  Uses data from show_portfolio_entry.py, price_history.json, live scrapers, and web search.
version: 1.1.0
repository: https://github.com/nathankbkk/investment-analysis
output_language: thai
dependencies:
  python_packages: []
trigger_conditions:
  - Any request for portfolio analysis, investment summary, risk assessment, or sector outlook
  - Keywords: วิเคราะห์, สรุปพอร์ต, risk, valuation, catalyst, outlook, action plan, earnings, dividend
  - Any request for OODA loop, decision framework, or strategic analysis
  - Keywords: OODA, decision, strategic, ตัดสินใจ
  - Any request to review position history, transaction history, or thesis review
  - Keywords: review history, transaction, position history, thesis, ทบทวน
---

# Investment Analysis Skill

Skill สำหรับสร้าง Investment Summary ฉบับเต็ม ครอบคลุม 7 หัวข้อหลัก
**หมายเหตุ:** รัน `update_portfolio_entry.py <portfolio>` ก่อนเรียก skill นี้เสมอ

## ข้อมูลที่ต้องรวบรวมก่อนวิเคราะห์

### Step 1: Portfolio Data (จาก cached — run update ก่อน)
```bash
python3 ~/.hermes/profiles/investment/skills/investment-portfolio/scripts/show_portfolio_entry.py <portfolio>
```

### Step 2: Live Market Data
```bash
# Market indices & US tech
python3 ~/.hermes/profiles/investment/skills/investment-portfolio/scripts/yahoo_entry.py QQQ VGT XLK SPY ^VIX

# Gold
python3 ~/.hermes/profiles/investment/skills/investment-portfolio/scripts/gold_entry.py

# Thailand funds (K-ATECH, K-GNEXT, K-CHINA)
python3 ~/.hermes/profiles/investment/skills/investment-portfolio/scripts/kasikorn_entry.py K-ATECH K-GNEXT K-CHINA
```

### Step 3: Web Search — Latest News & Analysis (PARALLEL)

**ใช้ delegate_task หรือ web_search พร้อมกันหลาย query:**

```
1. "gold price forecast June 2026"
2. "gold price drop reasons June 2026"
3. "China stock market outlook June 2026"
4. "Federal Reserve interest rate gold June 2026"
5. "K-CHINA-A(D) fund analysis" หรือ "China tech sector outlook 2026"
6. "Thailand fund K-ATECH tech outlook 2026"
7. "ABR stock mortgage REIT analysis 2026"
```

**Search sources:** Reuters, Bloomberg, CNBC, Kitco, Gold-Eagle, Yahoo Finance, SET

---

## โครงสร้าง Investment Summary — 7 หัวข้อ

> ⚠️ **สำคัญ:** ทุกหัวข้อต้องอ้างอิงแหล่งข้อมูล web search ประกอบ — ไม่ใช่แค่ข้อมูล NAV จาก scraper

### 1. 🏛️ Business Analysis — พอร์ตโครงสร้าง

**แบ่งตามประเภทสินทรัพย์:**
- Wind Pillar (WP) Funds — น้ำหนักรวม
- Domestic Funds (K-ATECH, K-CHINA, K-GINFRA, ฯลฯ)
- US Tech Funds (K-US500X, K-USXNDQ)
- Gold
- US Stocks (SCHD, ABR, O)
- Cash

**หัวข้อสำคัญ:**
- สัดส่วนน้ำหนัก vs ความเสี่ยง
- สรุปว่าพอร์ตกระจุมากไหม (concentrated หรือกระจาย)
- มี dry powder (เงินสด) เหลือไหม

### 2. 💰 Financial Health

**Key Metrics:**
- Total Invested vs Current Value
- Unrealized P&L (บาท + %)
- Realized P&L (บาท)
- Combined P&L
- USD/THB exposure

**ตารางสรุป:**

| Metric | Value | Status |
|---|---|---|
| Total Invested | ฿X,XXX,XXX | |
| Current Value | ฿X,XXX,XXX | |
| Unrealized P&L | -฿XX,XXX (-X.XX%) | 🔴/🟢 |
| Realized P&L | +฿XX,XXX | 🟢 |
| Combined P&L | -฿XX,XXX (-X.XX%) | 🟡 |
| Cash on hand | ฿X,XXX | ⚠️ |

### 3. 📈 Valuation — เทียบ Peak vs ต้นทุน

**ตารางหลัก:**

| สินทรัพย์ | ราคาปัจจุบัน | Peak | จาก Peak | จากต้นทุน | Status |
|---|---|---|---|---|---|
| K-ATECH | 11.22 | 12.12 | -7.5% | +30.1% | ✅ |
| K-CHINA | 5.08 | 5.44 | -6.6% | -11.4% | 🔴 |

**คำนวณ:**
- ระยะจาก Peak (%) = (current_price / peak_price - 1) × 100
- ระยะจากต้นทุน (%) = (current_price / avg_cost - 1) × 100
- Upside ถึง peak = (peak_price / current_price - 1) × 100

### 4. ⚠️ Risks

**ประเมินแต่ละตัว (อ้างอิง web search news ประกอบ):**

| Risk | Severity | Description |
|---|---|---|
| ABR — Mortgage REIT | 🔴🔴 Critical | -64% from cost, trailing stop breached |
| K-CHINA — China Exposure | 🔴 High | -11% from cost, China market อ่อน |
| K-GNEXT — Tech/Growth | 🔴 High | -7.3% from cost |
| THGold — Gold Price | 🟡 Medium | -9.3% from peak |
| Concentration in WP Funds | 🟡 Medium | 74% อยู่ใน WP 4 กอง |
| USD/THB Fluctuation | 🟡 Medium | ผันผวน กระทบ USD stocks |

**Severity Scale:**
- 🔴🔴 Critical: ต้อง action ทันที (cut loss)
- 🔴 High: ควรพิจารณาขายใน 2-4 สัปดาห์
- 🟡 Medium: watch รายวัน/รายสัปดาห์
- 🟢 Low: ถือต่อได้

### 5. 🔭 Industry Outlook

**แต่ละ sector/asset (อ้างอิง web search ประกอบ):**

| Sector/Asset | Outlook | Key Driver |
|---|---|---|
| US Tech (K-US500X, K-USXNDQ) | 🟢 Bullish | AI revolution |
| Thai Tech (K-ATECH) | 🟢 Bullish | Domestic tech |
| Gold | 🟡 Neutral/Sideways | USD strength |
| China Equities (K-CHINA) | 🔴 Bearish | เศรษฐกิจชะลอ |
| Global Infra (K-GINFRA) | 🟡 Neutral | ลงทุนโครงสร้างพื้นฐาน |

**Outlook Scale:** 🟢 Bullish | 🟡 Neutral | 🔴 Bearish

### 6. 🚀 Catalysts

**แบ่งเป็น 🔼 Upside vs 🔽 Downside (web search news ประกอบ)**

| Catalyst | กระทบ | สินทรัพย์ที่ได้ประโยชน์/เสียหาย |
|---|---|---|
| Fed ลดดอกเบี้ย | 🔼 | Gold ↑, Tech ↑, EM ↑ |
| Fed คงดอกเบี้ยนาน | 🔽 | Gold ↓, EM ↓ |
| China ออกมาตรการกระตุ้น | 🔼 | K-CHINA ↑ |
| Risk-off event (สงคราม, วิกฤต) | 🔼 | Gold ↑, K-GDBOND ↑ |
| VIX > 25 | 🔽 | ทุกตัวยกเว้น defensive |

### 7. 📋 Investment Action Plan

**3 ระดับ:**

| Priority | Action | เหตุผล |
|---|---|---|
| 🔴 Immediate | ขาย ABR ทันที | trailing stop breached, cut loss |
| 🟡 Within 2-4 weeks | ขาย THGold 30-50% | ล็อกกำไร +32% |
| 🟢 Hold | K-WPULTIMATE/BALANCED | ถือระยะยาว |

---

## Output Format — 3 Types

### Type 1: Investment Summary (7-Section Standard)
เมื่อผู้ใช้ขอ "สรุปพอร์ต" หรือ "วิเคราะห์พอร์ต"

```
1. 🏛️ Business Analysis — พอร์ตโครงสร้าง
2. 💰 Financial Health
3. 📈 Valuation — Peak vs ต้นทุน
4. ⚠️ Risks
5. 🔭 Industry Outlook
6. 🚀 Catalysts
7. 📋 Investment Action Plan
8. 📅 Upcoming Catalysts (จาก earnings-catalyst-monitor)
```

### Type 2: OODA Loop Analysis
เมื่อผู้ใช้ขอ "OODA" หรือ "run OODA" หรือ "ตัดสินใจ"

**OODA = Observe → Orient → Decide → Act**

```
O — Observe: สิ่งที่เห็น
  • สถานะพอร์ต (NAV, P&L, USD/THB)
  • ตลาดภายนอก (indices, VIX, gold)
  • Upcoming catalysts

O — Orient: วิเคราะห์เชิงลึก (6 patterns หลัก)
  Pattern 1: High Interest Rate Environment
  Pattern 2: Tech Sector Divergence
  Pattern 3: China Structural Problem
  Pattern 4: Concentration Risk = Fragility
  Pattern 5: [Asset-Specific Pattern]
  Pattern 6: [Market Regime Pattern]

D — Decide: ตัดสินใจ
  • Strategic Thesis (1-2 บรรทัด)
  • Decision Matrix (สินทรัพย์ → ปัญหา → ทางออก)
  • Decision Hierarchy (Immediate / This Week / Next Week / Post-Event)

A — Act: ดำเนินการ
  • Action 1: [สินทรัพย์] → [คำสั่ง] @ [เงื่อนไข]
  • Action 2: ...
  • Expected cash after actions
```

### Type 3: Position History Review
เมื่อผู้ใช้ขอ "review position history" หรือ "ทบทวน thesis"

```
📜 Timeline การลงทุน
  Phase 1: Legacy Migration (วันที่) — ฿X
  Phase 2: WP Accumulation (วันที่) — ฿X

📊 Realized P&L — กำไรจากการขาย
  [ตาราง: กองทุน, กำไร, วันที่ขาย]

📈 Price History — X วันล่าสุด
  [ตาราง NAV ย้อนหลัง]

⚠️ สิ่งที่ผิดพลาดจาก History
  [บทเรียนที่ดึงได้จาก transaction history]

✅ สิ่งที่ถูกต้อง
  [สิ่งที่ทำได้ดี]
```

---

## Workflow การใช้งาน

```
User: "สรุปพอร์ต" หรือ "วิเคราะห์พอร์ต"

1. ผู้ใช้: รัน update_portfolio_entry.py <portfolio>  ← ทำเองก่อน
2. รัน show_portfolio_entry.py <portfolio>            ← ดึง cached data
3. รัน scrapers (gold, yahoo, kasikorn)            ← ดึง live prices
4. Web search (parallel)                            ← ดึง news + analysis
5. Load: earnings-catalyst-monitor skill            ← ดึง upcoming catalysts
6. Combine all data → 7-section summary + Catalyst Calendar

User: "run OODA" หรือ "OODA"

1. รัน update_portfolio_entry.py <portfolio>
2. ดึง transactions.jsonl + price_history.json    ← สำหรับ position history
3. ดึง live market data (gold, USD/THB, VIX)
4. Web search catalysts
5. Generate OODA: Observe → Orient (6 patterns) → Decide → Act

User: "review position history"

1. ดึง transactions.jsonl
2. ดึง price_history.json
3. คำนวณ realized P&L per closed position
4. วิเคราะห์ timeline phases
5. สรุปบทเรียน
```

---

## Report Saving Convention

เมื่อบันทึก report ให้ user:

```
ตำแหน่ง: <workspace>/portfolio/<name>/reports/
ชื่อไฟล์: <YYYY-MM-DD>-<type>.md
ตัวอย่าง:
  2026-06-12-investment-summary.md
  2026-06-earning-mornitoring.md  (พิมพ์ผิด: "mornitoring" → ต้องแก้เป็น "monitoring")
  2026-06-12-ooda-analysis.md

⚠️ PITFALL: ตรวจสอบคำผิดในชื่อไฟล์ก่อนบันทึก
```

---

## ตัวอย่างการคำนวณ

### Valuation
```
ระยะจาก Peak (%) = (current_price / peak_price - 1) × 100
ระยะจากต้นทุน (%) = (current_price / avg_cost - 1) × 100
Upside ถึง peak (%) = (peak_price / current_price - 1) × 100
```

### Risk/Reward
```
Risk/Reward = Upside ถึง peak / Downside ถึงจุดทุน
ถ้า upside = +10%, downside ถ้าผิดทาง = -15% → R/R = 0.67 (ไม่คุ้ม)
```

### Weighted Portfolio Risk
```
Concentration = น้ำหนักกองที่ใหญ่ที่สุด × จำนวนกองที่ >10%
ถ้า WP รวม 74% → Concentration Risk = สูง
```

---

## Dependencies
- `show_portfolio_entry.py` — ดึงข้อมูลพอร์ตล่าสุด (cached)
- `gold_entry.py` — ราคาทองไทย
- `yahoo_entry.py` — US ETFs, indices, stocks
- `kasikorn_entry.py` — K-funds NAV
- `price_history.json` — ดูแนวโน้มราคาย้อนหลัง
- **Web search** — ข่าว/บทวิเคราะห์ล่าสุด (Reuters, Bloomberg, CNBC, Kitco, Gold-Eagle)

## Output Language
ทุก output ใช้ภาษาไทย + คำอังกฤษผสมตามมาตรฐาน Thai financial reporting
**ทุกหัวข้อต้องอ้างอิง web search sources ประกอบ**

---

## ⚠️ Pitfalls — สิ่งที่ต้องระวัง

### 🔴 Pitfall 1: OODA ต้องเป็น Decision Framework ไม่ใช่แค่อธิบาย
**ผิด:** แค่อธิบายว่า "OODA คือ Observe → Orient → Decide → Act"
**ถูก:** ใช้ OODA วิเคราะห์พอร์ตจริง → สรุป action ที่ชัดเจนพร้อมเงื่อนไข

### 🔴 Pitfall 2: วิเคราะห์ Thesis ต้องใช้ Transaction History
- ดึง `transactions.jsonl` ดูว่าซื้อเมื่อไหร่ ราคาเท่าไหร่
- ดึง `price_history.json` ดู NAV ย้อนหลัง
- คำนวณ realized P&L จาก closed positions
- สรุปบทเรียน: thesis ไหนถูก, thesis ไหนผิด, ทำไม

### 🟡 Pitfall 3: เลือก Report Type ให้ตรงกับที่ User ขอ
| User พูดว่า... | → | ให้สร้าง... |
|---|---|---|
| "สรุปพอร์ต" | → | Investment Summary (7-section) |
| "run OODA" / "ตัดสินใจ" | → | OODA Loop Analysis |
| "review history" / "ทบทวน" | → | Position History Review |
| "วิเคราะห์" แล้วมี catalyst | → | Investment Summary + Earnings Catalyst |

### 🟡 Pitfall 4: ตรวจสอบคำผิดในชื่อไฟล์ก่อนบันทึก
- ตัวอย่างคำผิดที่เจอ: "mornitoring" → "monitoring", "anlaysis" → "analysis"
- ก่อน write_file: อ่านชื่อไฟล์กลับจาก output ว่าถูกต้อง

### 🟡 Pitfall 5: ทุกหัวข้อต้องอ้างอิง Web Search
- ไม่ใช่แค่ข้อมูลจาก scraper เพราะ scraper บอกได้แค่ราคา
- web search บอกได้ว่า "ทำไมราคาถึงเป็นแบบนี้" + forecast

### 🟢 Tip: ถ้า User ถามแค่ "Update portfolio" ให้ทำแค่ update ไม่ต้องวิเคราะห์เพิ่ม
- update ทำเร็ว ส่วน analysis ทำเมื่อถูกขอ

### 🟡 Pitfall 6: `analyze_portfolio_entry.py` อาจ timeout
- Script นี้ใช้เวลานานและถูก block ได้ (timeout)
- **ถ้า timeout → ใช้ `show_portfolio_entry.py` แทน** — ได้ข้อมูลเดียวกันเร็วกว่าเยอะ
- วิธีที่ work: run `show_portfolio_entry.py` + parallel scrapers + delegate_task web search

### 🟡 Pitfall 7: `.active_portfolio` trailing hyphen ทำให้ auto-discovery ล้มเหลว
- ถ้า `update_portfolio_entry.py` ตอบ "No active portfolio" → ใส่ portfolio name ตรงๆ
- เช่น: `python3 .../update_portfolio_entry.py chirar-portfolio`
- เช็คได้ด้วย: `cat /path/to/.active_portfolio` — ดูว่ามี trailing newline หรือ hyphen ผิด

### 🟡 Pitfall 8: Web search ผ่าน `delegate_task` — ใช้ `web` toolsets
- Skill บอกให้ใช้ "web search" แต่ไม่ได้บอกวิธี
- **วิธีที่ work:** `delegate_task` พร้อม `toolsets: ["web"]` สำหรับ parallel search
- จำกัด `tasks` ไม่เกิน 3 ต่อ call (max_concurrent_children = 3)
- `mmx` CLI อาจไม่มีใช้ → พึ่ง `delegate_task` กับ `web` toolsets แทน
