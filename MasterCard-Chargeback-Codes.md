# 💳 Mastercard Chargeback Reason Codes

> 🔖 **Category**: Payment Disputes  
> 🔗 **Related Terms**: [[Chargeback]], [[Acquirer]], [[Issuer]], [[Facsimile]]  

---

## 📖 Overview  
Mastercard's **reason codes** identify dispute categories with specific:  
- Timeframes (typically 45-120 days)  
- Required evidence packages  
- Liability conditions  

---

## 🗂️ Mastercard Reason Code Reference  

### **Fraud & Authorization**  
| Code | Description | Timeframe | Key Evidence |
|------|-------------|-----------|--------------|
| **4837** | No Cardholder Authorization | 120 days | EMV logs, [[Facsimile]] |
| **4840** | Fraudulent Processing | 45 days | IP logs, AVS/CVV results |

### **Processing Errors**  
| Code | Description | Timeframe | Key Evidence |
|------|-------------|-----------|--------------|
| **4808** | Amount Difference | 45 days | Pre-auth docs |
| **4863** | Cardholder Dispute | 75 days | [[DMP]] case files |

### **Service Issues**  
| Code | Description | Timeframe | Key Evidence |
|------|-------------|-----------|--------------|
| **4853** | Services Not Rendered | 120 days | Delivery proof |
| **4855** | Cancelled Recurring | 90 days | Cancellation timestamp |

---

## ⚡ Mastercard-Specific Rules  
1. **Critical Differences from AMEX**:  
   - Shorter response windows (often 45 days vs AMEX's 120)  
   - Requires **signed order forms** for merchandise disputes  
   - Uses **"Second Presentment"** instead of pre-arbitration  

2. **Evidence Format**:  
   ```markdown
   ✅ Mastercard requires:
   - [ ] Case ID in filename (MC_[RAN]_[CODE].pdf)  
   - [ ] Machine-readable text (no scanned images)  
   - [ ] UTC timestamps for all transactions  