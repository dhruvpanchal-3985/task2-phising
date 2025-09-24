# task2-phising

This repository contains the analysis of a suspicious Amazon-themed phishing email.

---

## Phishing Indicators
- **Sender Spoofing:** From billing@amaz0n-notice.com (fake lookalike domain with "0" instead of "o").  
- **Urgent Language:** “Verify your account within 24 hours or it will be suspended.”  
- **Suspicious Link:** Text shows “Amazon account” but actually points to https://amazon.verify-account-login.example[.]com.  
- **Generic Greeting:** Uses “Dear Customer” instead of the recipient’s real name.  
- **Authentication Failures:** SPF failed, no DKIM signature, DMARC failed.  

---

## Conclusion
The email is confirmed as **phishing**.  
It attempts to trick the recipient into clicking a fraudulent login link to steal Amazon account credentials by creating a sense of urgency and using a spoofed sender domain.
