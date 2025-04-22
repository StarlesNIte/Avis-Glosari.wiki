# 🏪 Merchant  

> 🔗 **Related Terms**: [[Acquirer]], [[Issuer]], [[Chargeback]], [[DMP]], [[RAN]]  

---

## 📖 Definition  
A **merchant** is the entity (e.g., **Avis**) that:  
- Provides goods/services to customers (e.g., vehicle rentals)  
- Processes payments via credit/debit cards  
- Bears responsibility for investigating and disputing chargebacks  

---

## 🛠️ Roles & Responsibilities  
| Responsibility              | Examples for Avis                          |  
|-----------------------------|--------------------------------------------|  
| **Chargeback Defense**      | Submit [[Facsimile]], [[DMP]] records      |  
| **Fraud Prevention**        | Validate CVV, enforce EMV compliance       |  
| **Documentation Retention** | Store transaction records for 18+ months   |  
| **Dispute Communication**   | Coordinate with [[Acquirer]] (e.g., VISA)  |  

---

## 💡 Key Characteristics  
- **Liability**: Merchants are liable for chargebacks if:  
  - Evidence is insufficient (e.g., missing [[Facsimile]])  
  - Response deadlines are missed (e.g., AMEX’s 20-day window)  
- **Rights**: Merchants can rebut invalid disputes via:  
  - **Re-presentment** (VISA/Mastercard)  
  - **Arbitration** (Discover/AMEX)  

---

## ⚠️ Common Challenges  
| Challenge                   | Solution                                   |  
|-----------------------------|--------------------------------------------|  
| **Missing documentation**   | Automate [[DMP]] uploads post-transaction |  
| **Misclassified disputes**  | Train staff on [[Chargeback Codes]]        |  
| **Acquirer delays**         | Escalate via [[ARN]] tracking              |  

---

## 📌 Best Practices for Avis  
1. **Timely Responses**:  
   - Monitor deadlines using:  
     ```markdown  
     - AMEX: 20 days  
     - VISA: 30 days  
     - Mastercard: 45 days  
     ```  
2. **Unified Systems**:  
   - Link [[RAN]] to [[DMP]] for auto-evidence pairing  
3. **Staff Training**:  
   - Quarterly workshops on [[Fraud Prevention Guidelines]]  

---

## ➡️ See Also  
- [[Acquirer Workflow]]  
- [[Merchant Agreement Terms]]  
- [[PCI DSS Compliance]]  

![Role](https://img.shields.io/badge/Critical_For-Chargebacks-red)  
*Last updated: April 22, 2025*  