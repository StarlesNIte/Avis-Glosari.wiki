# 🏦 Issuer  

> 🔗 **Related Terms**: [[Cardholder]], [[Chargeback]], [[Acquirer]], [[Merchant]], [[ARN]]  

---

## 📖 Definition  
An **issuer** is the financial institution (e.g., Chase, Citi, Bank of America) that:  
- Issues credit/debit cards to customers ([[Cardholder]])  
- Initiates chargebacks on the cardholder’s behalf  
- Bears liability for fraud in card-present transactions (post-EMV)  

---

## 🔄 Role in Chargeback Workflow  
```mermaid
flowchart TD
    A[Cardholder Dispute] --> B[Issuer Investigates]
    B -->|Valid| C[Chargeback Initiated]
    C --> D[[Acquirer Notifies Merchant]]
    B -->|Invalid| E[Dispute Rejected]