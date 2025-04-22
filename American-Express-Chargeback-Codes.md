# 💳 American Express Chargeback Codes

> 🔖 **Category**: Payment Disputes  
> 🔗 **Related Terms**: [[Chargeback]], [[Acquirer]], [[Issuer]], [[Facsimile]]  

---

## 📖 Overview  
American Express uses **reason codes** to categorize chargeback disputes. These codes determine:  
- Required evidence for rebuttal  
- Timeframes for response  
- Liability assignment  

---

## 🗂️ AMEX Reason Code Reference  

### **Fraud-Related Codes**  
| Code | Description | Timeframe | Key Evidence Required |
|------|-------------|-----------|-----------------------|
| **F10** | Card Not Present Fraud | 120 days | AVS, IP Geolocation, [[Facsimile]] |
| **F22** | Chip Liability Shift | 90 days | EMV logs, Transaction cryptogram |

### **Authorization Issues**  
| Code | Description | Timeframe | Key Evidence Required |
|------|-------------|-----------|-----------------------|
| **A01** | Charge Amount Exceeded Authorization | 20 days | Pre-auth documentation |
| **A08** | Authorization Approval Expired | 30 days | Signed rental agreement |

### **Processing Errors**  
| Code | Description | Timeframe | Key Evidence Required |
|------|-------------|-----------|-----------------------|
| **P01** | Unassigned Card Number | 45 days | [[ARN]] documentation |
| **P03** | Credit Not Processed | 180 days | Refund confirmation |

### **Customer Disputes**  
| Code | Description | Timeframe | Key Evidence Required |
|------|-------------|-----------|-----------------------|
| **C02** | Services Not Rendered | 120 days | Delivery confirmation |
| **C08** | Cancelled Recurring Transaction | 90 days | Cancellation policy |

---

## 🛠️ AMEX-Specific Requirements  
1. **Evidence Format**:  
   - PDF files only (max 5MB)  
   - Must include [[RAN]] in filename (e.g., `AMEX_C08_RAN12345.pdf`)  

2. **Critical Timeframes**:  
   ```mermaid
   timeline
       title AMEX Chargeback Timeline
       section Dispute
       Merchant Notification : Day 0
       Submit Rebuttal : Day 10-20 (varies by code)
       Final Decision : Day 30-45