# 🎣 Phishing  

> 🔖 **Category**: Fraud Prevention  
> 🔗 **Related Terms**: [[Fraud]], [[Cardholder]], [[Chargeback]], [[DMP]], [[Social Engineering]]  

---

## 📖 Definition  
**Phishing** is a cybercrime where attackers impersonate legitimate entities (e.g., Avis, banks) to:  
- Steal sensitive data (credit card numbers, login credentials)  
- Trigger unauthorized transactions  
- Facilitate fraudulent chargebacks  

You can see that at ClientLine it shows an authorized transaction, but then within a short period of time there are one or several declined attempts until there is an authorized one.

---

## 🗂️ Types & Examples  
| Type               | Description                          | Avis-Specific Example              |  
|--------------------|--------------------------------------|-------------------------------------|  
| **Email Phishing** | Fake invoices or booking confirmations | "Your Avis receipt (Invoice #1234)" |  
| **Smishing**       | Fraudulent SMS with urgent links     | "Your Avis reservation is expired: [link]" |  
| **Vishing**        | Spoofed calls claiming refunds       | "Call 1-800-AVIS to resolve overcharge" |  

---

---

## 🛡️ Prevention Strategies  
### **For Employees**:  
1. **Email Filtering**:  
   ```bash  
   # Example SPF/DKIM check  
   dig TXT example.com | grep "v=spf1"  