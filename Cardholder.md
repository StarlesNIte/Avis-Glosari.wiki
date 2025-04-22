# 👤 Cardholder  

> 🔗 **Related Terms**: [[Issuer]], [[Chargeback]], [[Merchant]], [[Facsimile]], [[Fraud]]  

---

## 📖 Definition  
A **cardholder** is the owner of a credit/debit card who:  
- Initiates purchases or services (e.g., vehicle rentals at Avis)  
- Disputes charges via their bank ([[Issuer]])  
- Bears rights/liabilities under card network rules (e.g., VISA Regs)  

---

## 🔄 Cardholder Dispute Workflow  
```mermaid
flowchart TD
    A[Cardholder Detects Issue] --> B[Contacts Issuer]
    B --> C{{Issuer Investigates}}
    C -->|Valid| D[Chargeback Initiated]
    C -->|Invalid| E[Dispute Denied]
    D --> F[[Merchant Responds via DMP]]