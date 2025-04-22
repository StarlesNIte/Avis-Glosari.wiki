# 🔐 EMV Cryptogram
***

 
> 🔗 **Related Terms**: [[EMV]], [[Chargeback]], [[Authorization]], [[Fraud Prevention]]  

---

## 📖 Definition  
An **EMV cryptogram** is a dynamic security code generated during chip card transactions to:  
- Verify transaction authenticity  
- Prevent counterfeit fraud  
- Shift liability in chargebacks (codes **F22**/Mastercard **4840**)  

---

## 🔢 Types of Cryptograms  
| Cryptogram         | Generated When           | Purpose                          |  
|--------------------|--------------------------|----------------------------------|  
| **ARQC** (Online)  | During authorization     | Real-time bank approval          |  
| **TC** (Offline)   | After offline approval   | Proof of completed transaction   |  
| **AAC** (Declined) | When transaction fails   | Evidence of decline              |  

---

## 🛠️ Technical Specifications  
```json
{
  "Format": "8-byte hexadecimal",
  "Generation": "Derived from ICC + terminal data",
  "Validation": "Issuer's cryptographic keys",
  "Required_for": ["Chip&PIN", "Contactless > $100"]
}
***

***
