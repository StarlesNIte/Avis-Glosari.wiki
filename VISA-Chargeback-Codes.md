# 💳 VISA Chargeback Reason Codes

> 🔖 **Category**: Payment Disputes  
> 🔗 **Related Terms**: [[Chargeback]], [[Acquirer]], [[Issuer]], [[Facsimile]], [[DMP]]  

---

## 📖 Overview  
VISA's **dispute reason codes** categorize chargebacks into:  
- **Fraud** (10.x series)  
- **Authorization** (11.x series)  
- **Processing Errors** (12.x series)  
- **Consumer Disputes** (13.x series)  

Timeframes range from **30 to 120 days** based on code type.  

---

## 🗂️ VISA Reason Code Reference  

### **Fraud-Related Disputes**  
| Code   | Description                  | Timeframe | Key Evidence Required |  
|--------|------------------------------|-----------|-----------------------|  
| **10.4** | Card Not Present Fraud      | 120 days  | AVS/CVV results, IP logs |  
| **10.5** | Chip/PIN Liability Shift    | 75 days   | EMV cryptogram, [[Facsimile]] |  

### **Authorization Issues**  
| Code   | Description                  | Timeframe | Key Evidence Required |  
|--------|------------------------------|-----------|-----------------------|  
| **11.3** | No Authorization            | 45 days   | Pre-auth documentation |  
| **11.6** | Expired Authorization       | 30 days   | Signed rental agreement |  

### **Processing Errors**  
| Code   | Description                  | Timeframe | Key Evidence Required |  
|--------|------------------------------|-----------|-----------------------|  
| **12.1** | Late Presentment            | 45 days   | Proof of service date |  
| **12.7** | Incorrect Currency          | 45 days   | Currency conversion logs |  

### **Consumer Disputes**  
| Code   | Description                  | Timeframe | Key Evidence Required |  
|--------|------------------------------|-----------|-----------------------|  
| **13.1** | Services Not Rendered       | 120 days  | Delivery confirmation |  
| **13.3** | Defective Product           | 90 days   | Damage reports ([[DMP]]) |  

---

## ⚡ VISA-Specific Requirements  
1. **Critical Differences**:  
   - **Pre-Arbitration** stage before final chargeback  
   - **$25 fee** for lost disputes (waived if resolved in pre-arbitration)  
   - **Multi-tiered codes** (e.g., 13.1.2 for rental-specific disputes)  

2. **Evidence Format**:  
   ```markdown
   ✅ VISA requires:
   - [ ] Case ID in header (VISA_[ARN]_[CODE])  
   - [ ] PDFs under 5MB (ZIP allowed for multiple files)  
   - [ ] UTC-5 timestamps (VISA's default timezone)  