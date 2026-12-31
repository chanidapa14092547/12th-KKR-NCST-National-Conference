#  Predictive Model for Road Accident Severity Level Using Machine Learning (2nd Place Winner)

*🇹🇭 [คลิกที่นี่เพื่ออ่านเวอร์ชันภาษาไทย (Click here for Thai version)](#เวอร์ชันภาษาไทย-thai-version)*

**📊 [View Interactive Power BI Dashboard Here](https://app.powerbi.com/view?r=eyJrIjoiMDRiOWEwNGUtYmNiNC00NzUzLWFkOWYtZDAxOTMzOTkwNjQ5IiwidCI6ImNmODFmMWRmLWRlNTktNGMyOS05MWRhLWEyZGZkMDRhYTc1MSIsImMiOjEwfQ%3D%3D)**

This repository contains the presentation slides for the research project: **"A Predictive Model for Road Accident Severity Level Using Machine Learning,"** which was awarded **🥈 2nd Place** at the **12th KKR-NCST National Conference**.

##  Project Objective
To study the key factors influencing the severity of road accidents and to develop a highly accurate Machine Learning model capable of predicting accident severity. This serves as a decision-support tool to optimize emergency medical services (EMS) and urban infrastructure planning.

##  Dataset & Preprocessing
- **Data Overview:** Analyzed 12,316 actual road accident incidents containing 27 independent variables (e.g., Driving Experience, Cause of Accident, Type of Vehicle).
- **Data Transformation:** Applied Label Encoding for ordinal categorical variables.
- **Handling Imbalanced Data:** Due to a severe class imbalance (Slight Injury vs. Fatal Injury), three data balancing techniques were applied: 
  - Random Under-Sampling (RUS)
  - Random Over-Sampling (ROS)
  - Synthetic Minority Over-Sampling Technique (SMOTE)

## Machine Learning Models Evaluated
The research utilized K-Fold Cross-Validation to train and evaluate three classification algorithms:
1. Decision Tree
2. XGBoost
3. Random Forest

##  Research Results
The **Random Forest** model, operating in conjunction with **Random Over-Sampling (ROS)**, yielded the most effective performance. It successfully handled the complex, nonlinear relationships within the data.
- **Accuracy:** 84.80%
- **F1-Score:** 79.67%
- **Precision:** 79.43%

##  Repository Contents
- `Predictive-Model-Road-Accident-Severity.pdf`: The complete slide deck presented at the 12th KKR-NCST National Conference, detailing the methodology, data pipeline, confusion matrices, and practical applications (e.g., Predictive Analytics Dashboard).
- [`12th-KKR-NCST-2nd-Place-Certificate.pdf`](./12th-KKR-NCST-2nd-Place-Certificate.pdf): Official 2nd Place Winner certificate (Student Oral Presentation — Engineering, Industrial Innovation, Computer & Digital Technology) from the 12th KKR-NCST National Conference (29–30 June 2026).

## 🥈 Award Certificate

![2nd Place Award Certificate - 12th KKR-NCST National Conference](./12th-KKR-NCST-2nd-Place-Certificate.png)

---
---

# เวอร์ชันภาษาไทย (Thai Version)

**📊 [คลิกดูหน้าจอ Interactive Power BI Dashboard ได้ที่นี่](https://app.powerbi.com/view?r=eyJrIjoiMDRiOWEwNGUtYmNiNC00NzUzLWFkOWYtZDAxOTMzOTkwNjQ5IiwidCI6ImNmODFmMWRmLWRlNTktNGMyOS05MWRhLWEyZGZkMDRhYTc1MSIsImMiOjEwfQ%3D%3D)**

โปรเจกต์นี้คือผลงานวิจัยหัวข้อ **"A Predictive Model for Road Accident Severity Level Using Machine Learning"** ซึ่งได้รับรางวัล **🥈 รองชนะเลิศอันดับ 1 (2nd Place)** ใน **งานประชุมวิชาการระดับชาติด้านวิทยาศาสตร์และเทคโนโลยี ราชภัฏกรุงเก่า ครั้งที่ 12 (12th KKR-NCST)**

##  วัตถุประสงค์
เพื่อศึกษาปัจจัยที่มีอิทธิพลต่อระดับความรุนแรงของอุบัติเหตุทางถนน และพัฒนาโมเดล Machine Learning เพื่อพยากรณ์ความรุนแรงของอุบัติเหตุ โมเดลนี้สามารถนำไปใช้เป็นเครื่องมือช่วยตัดสินใจในการบริหารจัดการทีมแพทย์ฉุกเฉิน (EMS) และการวางผังเมืองอัจฉริยะ (Smart City)

##  ข้อมูลและการทำความสะอาดข้อมูล (Preprocessing)
- **ภาพรวมข้อมูล:** วิเคราะห์ข้อมูลอุบัติเหตุที่เกิดขึ้นจริงจำนวน 12,316 รายการ โดยมีตัวแปรอิสระ 27 ตัว (เช่น ประสบการณ์ขับขี่, สาเหตุของอุบัติเหตุ, ประเภทยานพาหนะ)
- **การจัดการข้อมูลที่ไม่สมดุล (Imbalanced Data):** เนื่องจากจำนวนผู้บาดเจ็บเล็กน้อยและผู้เสียชีวิตมีความต่างกันมาก จึงได้นำเทคนิคการปรับสมดุลข้อมูล 3 วิธีมาทดลองเปรียบเทียบ ได้แก่:
  - Random Under-Sampling (RUS)
  - Random Over-Sampling (ROS)
  - SMOTE (Synthetic Minority Over-Sampling Technique)

##  โมเดล Machine Learning ที่ใช้ประเมิน
งานวิจัยนี้ประเมินความแม่นยำด้วยวิธี K-Fold Cross-Validation โดยเปรียบเทียบอัลกอริทึม 3 รูปแบบ:
1. Decision Tree
2. XGBoost
3. Random Forest

##  ผลการวิจัย
โมเดล **Random Forest** ที่ใช้ร่วมกับเทคนิค **Random Over-Sampling (ROS)** ให้ประสิทธิภาพดีที่สุดในการทำนายผล
- **ความแม่นยำ (Accuracy):** 84.80%
- **F1-Score:** 79.67%
- **ความเที่ยงตรง (Precision):** 79.43%

##  ไฟล์ในโปรเจกต์
- `Predictive-Model-Road-Accident-Severity.pdf`: สไลด์นำเสนองานวิจัยฉบับเต็มในงานประชุมวิชาการ 12th KKR-NCST ซึ่งอธิบายขั้นตอนตั้งแต่การทำ Data Preprocessing, การวัดผลด้วย Confusion Matrix ไปจนถึงการนำโมเดลไปใช้งานจริงบน Dashboard
- [`12th-KKR-NCST-2nd-Place-Certificate.pdf`](./12th-KKR-NCST-2nd-Place-Certificate.pdf): เกียรติบัตรรางวัลรองชนะเลิศอันดับ 1 การนำเสนอผลงานวิจัยในรูปแบบบรรยาย ระดับนักศึกษา (ด้านวิศวกรรมศาสตร์และนวัตกรรมอุตสาหกรรม และคอมพิวเตอร์และเทคโนโลยีดิจิทัล) งานประชุมวิชาการระดับชาติ 12th KKR-NCST (29–30 มิถุนายน 2569)

## 🥈 เกียรติบัตรรางวัล

![เกียรติบัตรรางวัลรองชนะเลิศอันดับ 1 - 12th KKR-NCST](./12th-KKR-NCST-2nd-Place-Certificate.png)
