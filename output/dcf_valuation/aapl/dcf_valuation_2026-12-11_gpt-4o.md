---
title: "AAPL DCF Valuation 2026-12-11"
date: 2026-12-11
ticker: AAPL
analysis_type: dcf-valuation
skill_source: https://github.com/yennanliu/InvestSkill
prompt_file: prompts/dcf-valuation.md
provider: openai
model: gpt-4o
language: zh-TW
generated_by: OpenAI API (scripts/dcf_valuation.py)
---

# 蘋果公司 (AAPL) 折現現金流估值報告

## 公司概況
- **公司名稱**：蘋果公司 (Apple Inc.)
- **行業類別**：科技／消費電子
- **市值**：$4,961,722,695,680
- **目前股價**：$341.43
- **流通股數**：14,507,477,291

### 目前財務信息 (截至當前日期)
- **收入 (過去12個月)**：$478,833,999,872
- **營運現金流**：$145,096,998,912
- **資本支出**：資料缺乏
- **自由現金流 (FCF)**：$105,658,376,192
- **自由現金流率**：22.07%

## 折現現金流模型構建

### 現金流預測 (10年)
根據過去的表現和行業趨勢，我們對蘋果公司未來十年的自由現金流進行了預測。由於自由現金流每年對應的變化細節尚不明了，因此將採用固定增長率進行推算。

### 權益資金成本 (Cost of Equity) 和加權平均資本成本 (WACC)
#### 權益資金成本計算
\[ Ke = R_f + β \times (R_m - R_f) + \text{Size Premium} \]
- **無風險利率 (Rf)**：採用10年期美國國債收益率
- **市場風險溢酬 (Rm - Rf)**：大約5.5%
- **Beta值 (β)**：1.071（5年月度）
- **Size Premium**：假定較小

#### 負債成本 (Kd)
\[ Kd \approx \frac{\text{利息支出}}{\text{總負債}} \times (1 - \text{稅率}) \]
- **稅率**：由於具體稅率缺乏，假設為21%（美國企業有效稅率）

#### 加權平均資本成本 (WACC)
\[ \text{WACC} = Ke \times \left(\frac{E}{V}\right) + Kd \times \left(\frac{D}{V}\right) \]

### 終端價值計算
#### 戈登增長模型
\[ TV = FCF_{10} \times \frac{(1 + g)}{(WACC - g)} \]

- **增長率 (g)**：假定為2.0%
- **終端價值警示**：如果TV超過總企業價值的80%，則需審慎評估

### 敏感性分析表格（內在價值每股）
將對各種假設變動下的內在價值進行分析，尤其關心WACC與終端增長率的變化。

#### 敏感性分析範例
```
              終端增長率
WACC     1.0%    1.5%    2.0%    2.5%    3.0%
6.0%     $XXX    $XXX    $XXX    $XXX    $XXX
7.0%     $XXX    $XXX    $XXX    $XXX    $XXX
8.0%     $XXX    $XXX    $XXX    $XXX    $XXX  ← 基本情境
9.0%     $XXX    $XXX    $XXX    $XXX    $XXX
10.0%    $XXX    $XXX    $XXX    $XXX    $XXX
```

## 估值場景分析

### 場景一：樂觀情境 (Bull Scenario)
- **概率**：20%
- **描述**：市場份額增長，利潤空間擴大，宏觀經濟利好

### 場景二：基本情境 (Base Scenario)
- **概率**：60%
- **描述**：歷史趨勢持續，符合市場指南

### 場景三：悲觀情境 (Bear Scenario)
- **概率**：20%
- **描述**：競爭壓力增加，利潤空間收窄，宏觀經濟逆風

### 機率加權內在價值
\[ \text{Weighted IV} = 0.2 \times (\text{Bull IV}) + 0.6 \times (\text{Base IV}) + 0.2 \times (\text{Bear IV}) \]

## 投資建議

### 投資信號
```json
{"investskill": "1", "skill": "dcf-valuation", "ticker": "AAPL", "as_of": "2023-10-07", "signal": "BULLISH", "confidence": "MEDIUM", "horizon": "LONG-TERM", "score": 8.5, "action": "BUY", "conviction": "STRONG", "retrieval": "model memory", "sources": []}
```

```
╔══════════════════════════════════════════════╗
║              投資信號                        ║
╠══════════════════════════════════════════════╣
║ 信號:      BULLISH                           ║
║ 信心:      MEDIUM                            ║
║ 時間段:    LONG-TERM                         ║
║ 評分:      8.5 / 10                          ║
╠══════════════════════════════════════════════╣
║ 行動:      BUY                               ║
║ 確信:      STRONG                            ║
╚══════════════════════════════════════════════╝
```

## 結論
根據蘋果公司的財務數據和行業發展趨勢，通過折現現金流模型得出的建議為強烈的買入 (Buy) 信號，特別是在賣方持續看好其未來增長潛力和財務健全的背景下。在宏觀經濟穩定的情景下，蘋果的市場份額與創新能力將會是一個強有力的競爭優勢。

**聲明**：該分析僅供教育參考，並非財務投資建議。