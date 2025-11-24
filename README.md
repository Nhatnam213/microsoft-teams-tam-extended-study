<div align="center">

# 📘 Microsoft Teams Acceptance Analysis using Extended TAM  
### (Phân tích các yếu tố ảnh hưởng đến ý định sử dụng Microsoft Teams theo mô hình TAM mở rộng)

![Status](https://img.shields.io/badge/STATUS-COMPLETED-2ecc71)
![Python](https://img.shields.io/badge/Python-3.10-blue)
![PLS–SEM](https://img.shields.io/badge/Model-PLS--SEM-orange)
![SmartPLS](https://img.shields.io/badge/Tool-SmartPLS%204-9b59b6)
![TAM](https://img.shields.io/badge/TAM-ExtendedModel-yellowgreen)

</div>

---

# 🧩 1. Introduction (Giới thiệu)

This project analyzes **factors influencing Vietnamese students’ intention and actual use of Microsoft Teams**, based on the **Extended Technology Acceptance Model (TAM)**.  
(Dự án phân tích **các yếu tố ảnh hưởng đến ý định và hành vi sử dụng Microsoft Teams của sinh viên Việt Nam**, dựa trên **mô hình TAM mở rộng**.)  
:contentReference[oaicite:1]{index=1}

The research uses:
- **169 survey responses**
- **SmartPLS 4.0**
- **PLS-SEM (Partial Least Squares Structural Equation Modeling)**

Key variables:
- **CSE** – Computer Self-Efficacy (Năng lực công nghệ cá nhân)  
- **SI** – Social Influence (Ảnh hưởng xã hội)  
- **PE** – Perceived Enjoyment (Hứng thú cảm nhận)  
- **PR** – Perceived Risk (Rủi ro cảm nhận)  
- **PEOU** – Perceived Ease of Use (Dễ sử dụng cảm nhận)  
- **PU** – Perceived Usefulness (Hữu ích cảm nhận)  
- **BI** – Behavioral Intention (Ý định sử dụng)  
- **AU** – Actual Use (Hành vi sử dụng thực tế)  

---

# 🧪 2. Research Model (Mô hình nghiên cứu)

The project extends Davis’ original TAM by adding PE, SI, CSE, and PR.  
(Mô hình mở rộng TAM bằng cách bổ sung PE, SI, CSE, PR.)  
:contentReference[oaicite:2]{index=2}

📌 **10 hypotheses (H1 → H10)** were tested using SmartPLS Bootstrapping (5000 samples).  
Examples:
- H1: CSE → PEOU  
- H5: PU → BI  
- H10: BI → AU  

---

# 📊 3. Dataset (Bộ dữ liệu)

The dataset includes **169 valid responses**, collected via Google Form:  
:contentReference[oaicite:3]{index=3}

- Gender  
- Age  
- Experience with Microsoft Teams  
- 35 Likert-scale questions (1–5) across 8 latent variables

---

# 📈 4. Results (Kết quả)

## ✔ 4.1 Measurement Model (Mô hình đo lường)
All constructs satisfy:
- **Factor Loading > 0.7**  
- **Cronbach’s Alpha > 0.65**  
- **Composite Reliability (CR) > 0.7**  
- **AVE > 0.5**

→ The measurement model has strong validity and reliability.  
:contentReference[oaicite:4]{index=4}

---

## ✔ 4.2 Structural Model (Mô hình cấu trúc)

### **R² Values**
| Variable | R² | Interpretation |
|---------|-----|----------------|
| BI | 0.261 | Medium |
| AU | 0.224 | Medium |
| PU | 0.151 | Low–Medium |
| PEOU | 0.250 | Medium |
| PE | 0.004 | Very Low |

---

### **Supported Hypotheses**
| Code | Relationship | β | p-value | Result |
|------|--------------|----|---------|--------|
| H1 | CSE → PEOU | 0.500 | 0.000 | ✔ Supported |
| H3 | PEOU → PU | 0.330 | 0.000 | ✔ Supported |
| H4 | PE → PU | 0.207 | 0.006 | ✔ Supported |
| H5 | PU → BI | 0.398 | 0.000 | ✔ Supported |
| H8 | SI → BI | 0.148 | 0.030 | ✔ Supported |
| H10 | BI → AU | 0.473 | 0.000 | ✔ Supported |

📌 → **BI → AU is the strongest effect**, confirming theory consistency.

---

# 🏆 5. Algorithm Comparison Table  
(So sánh mô hình – đẹp – chuyên nghiệp)

| Criterion | TAM Gốc | TAM Mở Rộng (Project) |
|-----------|---------|-------------------------|
| Variables | PU, PEOU | + CSE, SI, PE, PR |
| Predictive Power | Medium | Higher |
| R² (Intention) | ~0.2 | **0.261** |
| Path Strength | PU → BI strongest | **BI → AU strongest** |
| Real-world applicability | Moderate | **High (Online learning context)** |

---

# 📝 6. Conclusions (Kết luận)

Key findings:  
✔ Students’ **perceived usefulness (PU)** has the strongest impact on **behavioral intention (BI)**.  
✔ **CSE strongly increases PEOU**, confirming technology skill importance.  
✔ **BI strongly predicts AU** (β = 0.473).  
✔ PR has **no significant effect** on BI for Vietnamese students.  
:contentReference[oaicite:5]{index=5}

---

# 🚀 7. Practical Recommendations (Kiến nghị thực tiễn)

### 🎓 For Universities:
- Provide **technical training** to increase CSE  
- Improve digital infrastructure  
- Reduce perceived risks  

### 👨‍🏫 For Lecturers:
- Increase interactive activities  
- Encourage collaborative learning  

### 🎒 For Students:
- Explore Teams’ tools and features  
- Improve self-efficacy with technology  


---

# 👥 . Authors

- **Hà Thế Anh**  
- **Nguyễn Nhật Nam**  
- **Hoàng Quang Minh**  
- **Lê Nhật Tùng** (Supervisor)  

---




