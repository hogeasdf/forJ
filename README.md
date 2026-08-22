# 💵 Easy Cashflow & Projection Tracker

A simple, user-friendly, and educational monthly budget tracker built with HTML, JavaScript, Supabase, and Chart.js. Designed for intuitive money management, cashflow forecasting, and basic financial literacy.

直感的でわかりやすい月間収支管理・予測アプリです。学歴や数字の得意・不得意に関わらず、誰でも簡単に使えてお金の流れを学べるように設計されています。

---

## 🌟 Key Features / 特徴 / Mga Tampok

* **🇵🇭 Philippine Peso Support / フィリピンペソ対応 / Suporta sa Philippine Peso**
* Configured for `PHP (₱)` formatting.
* フィリピンペソ（₱）表記に最適化。
* Naka-configure para sa `PHP (₱)` na pormat.


* **🧮 Visual Math Calculation / 算数・計算式の見える化 / Nakikitang Kalkulasyon**
* Displays transparent arithmetic equations (`Current Cash - Expenses = Remaining`) to help build financial awareness.
* 「所持金 - 予定費用 ＝ 残高」の計算式を画面上に明示し、収支の仕組みを視覚的に理解できます。
* Ipinapakita ang malinaw na numero (`Pera - Gastos = Natitira`) upang madaling maunawaan ang pagrerekwenta ng pera.


* **🎉 Positive Reinforcement (Praise) / 入力ごとのポジティブフィードバック / Positibong Reaksyon**
* Shows encouraging messages in Tagalog & English whenever an entry is saved to build a habit of tracking.
* データを入力するたびにタガログ語と英語で褒めてくれるメッセージが表示され、継続をサポートします。
* Nagpapakita ng nakatutuwang mensahe sa Tagalog at Ingles tuwing nagtatala upang makabuo ng magandang gawi.


* **📈 Cashflow Trend Graph / 資産推移グラフ / Graph ng Pera**
* Interactive line chart using Chart.js to visualize daily money progression and future projections.
* Chart.jsを用いた線グラフで、日付ごとの残高推移や将来の予測を直感的に把握できます。
* Gumagamit ng simpleng linya ng graph upang ipakita ang takbo ng pera araw-araw at sa hinaharap.


* **☁️ Supabase Cloud Storage / クラウドデータ保存 / Cloud Data Storage**
* Real-time sync with Supabase PostgreSQL database for reliable multi-device tracking. Starting balance is also synced.
* Supabaseと連携し、データをクラウドにリアルタイムで保存します。所持金（Starting Balance）もデバイス間で同期されます。
* Nakakonekta sa Supabase para sa ligtas at mabilis na pagtatago ng datos. Naka-save na rin ang starting balance.


* **🔒 Security & UX Enhancements / セキュリティとUXの向上 / Seguridad at UX**
* Built-in XSS protection and visual feedback during data submission.
* XSS対策による安全なデータ表示と、保存中のステータス表示（ボタンのフィードバック）に対応しています。
* May kasamang XSS protection at nagpapakita ng status kapag nagse-save ng datos.

---

## 🚀 Setup & Installation / セットアップ方法 / Paano Gamitin

### 1. Database Setup (Supabase)

Run the following SQL script in your Supabase **SQL Editor** to create the required table:

```sql
CREATE TABLE IF NOT EXISTS transactions (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  created_at timestamp with time zone DEFAULT timezone('utc'::text, now()) NOT NULL,
  date date DEFAULT CURRENT_DATE,
  type text NOT NULL,
  title text NOT NULL,
  amount numeric NOT NULL,
  status text DEFAULT 'pending'
);

CREATE TABLE IF NOT EXISTS settings (
  key text PRIMARY KEY,
  value text NOT NULL
);

-- Disable RLS for testing/simple setups
ALTER TABLE transactions DISABLE ROW LEVEL SECURITY;
ALTER TABLE settings DISABLE ROW LEVEL SECURITY;
```

### 2. Configure Credentials

Open `index.html` and replace the credentials with your Supabase Project details:

```javascript
const SUPABASE_URL = 'YOUR_SUPABASE_URL';
const SUPABASE_ANON_KEY = 'YOUR_SUPABASE_ANON_KEY';

```

### 3. Run Application

Simply open `index.html` in any web browser.

`index.html` をお好みのブラウザで開くだけでご利用いただけます。

Buksan lamang ang `index.html` sa anumang web browser.

---

## 📖 Vocabulary Guide / 用語対訳 / Talaan ng Salita

| English | 日本語 | Tagalog / Filipino |
| --- | --- | --- |
| **Expense** | 支出 | Gastos (Lumabas na pera) |
| **Income** | 収入 | Kikitain / Kita (Pumasok na pera) |
| **Current Money** | 現在の所持金 | Pera ngayon |
| **Pending / Plan** | 支払い予定 | Plano / Inaasahang gastos |
| **Cleared / Paid** | 支払い済み | Bayad na |
| **Money Left** | 残高（見込み） | Natitirang pera |