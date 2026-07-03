# Privacy Policy — PaisaKahanGaya
**Last updated: July 2026**

---

## 1. Who We Are

PaisaKahanGaya ("we", "our", "the app") is a household expense tracking application built for families. We are an independent developer, not a financial institution.

Contact: paisakahangaya@gmail.com
App: PaisaKahanGaya on Google Play Store

---

## 2. What Data We Collect

### 2.1 Account Information
- Your name and email address (via Google Sign In)
- Profile photo (from your Google account, optional)
- Household name you choose

### 2.2 Expense Data You Enter
- Grocery order details: store name, items purchased, quantities, prices
- Home expense entries: bills, charges, recurring payments
- Order dates, payment methods, order IDs

### 2.3 Screenshots You Upload (Important)
When you upload a screenshot for automatic order extraction:
- The screenshot is temporarily sent to Google Gemini AI for text extraction
- Gemini extracts order details (items, prices, total) and returns structured data
- **The screenshot itself is NOT stored on our servers after processing**
- Extracted order data is stored in your account

### 2.4 SMS Messages (Optional, future feature)
If you grant SMS permission:
- We read only SMS messages from grocery delivery apps
- We filter by sender: Blinkit, Zepto, Swiggy, BigBasket, JioMart
- We never read personal SMS messages
- SMS content is processed locally on your device first
- Only extracted order data (amount, date, store) is sent to our servers

### 2.5 Usage Data
- App feature usage (which screens you visit)
- Error logs (to fix bugs)
- No advertising identifiers collected

---

## 3. How We Use Your Data

| Data | Purpose |
|------|---------|
| Account info | Create and manage your account |
| Expense data | Show your spending history and insights |
| Screenshots | Extract order details via AI, then discarded |
| SMS data | Auto-import grocery orders (if permitted) |
| Usage data | Improve app performance and fix bugs |

We do NOT use your data for:
- Advertising or selling to advertisers
- Training AI models
- Selling to third parties
- Credit scoring or financial profiling

---

## 4. Third Party Services We Use

### 4.1 Google (Supabase Auth + Gemini AI)
- **Google Sign In**: For account creation and login
- **Google Gemini API**: For processing screenshots and extracting order data
- Screenshots sent to Gemini are processed under Google's API Terms of Service
- Google's API data is not used for model training per their API terms
- Google Privacy Policy: https://policies.google.com/privacy

### 4.2 Supabase
- Your expense data is stored on Supabase (PostgreSQL database)
- Data is stored in the Asia region (Singapore)
- Supabase Privacy Policy: https://supabase.com/privacy

### 4.3 Groq (AI Insights)
- Anonymised spending summaries are sent to Groq to generate savings tips
- No personally identifiable information is sent to Groq
- Groq Privacy Policy: https://groq.com/privacy-policy

---

## 5. Home Sharing and Family Data

When you create or join a Home:
- Expenses you mark as "Home" are visible to all home members
- Expenses you mark as "Personal" are visible only to you
- Home members can see each other's names and spending totals
- You control which expenses are Home vs Personal at entry time
- Leaving a home removes your access to shared data

---

## 6. Data Storage and Security

- All data is encrypted in transit (HTTPS/TLS)
- Database is encrypted at rest
- We use Row Level Security — users can only access their own data
- Screenshots are processed in memory and not written to permanent storage
- We do not store payment card details or bank account information

---

## 7. Data Retention

| Data Type | Retention |
|-----------|-----------|
| Account data | Until you delete your account |
| Expense records | Until you delete them or your account |
| Screenshots | Deleted immediately after AI processing |
| Error logs | 30 days |

---

## 8. Your Rights

You have the right to:
- **Access**: Export all your data from Settings → Export Data
- **Delete**: Delete your account and all data from Settings → Delete Account
- **Correct**: Edit any expense entry at any time
- **Withdraw consent**: Revoke SMS permission from phone Settings anytime

To request data deletion: email us at [your-email@domain.com]
We will process deletion requests within 7 business days.

---

## 9. Children's Privacy

PaisaKahanGaya is not intended for children under 13. We do not knowingly collect data from children under 13.

---

## 10. Changes to This Policy

We will notify you of significant changes via:
- In-app notification
- Email to your registered address

Continued use after 30 days of notification constitutes acceptance.

---

## 11. Contact Us

For privacy concerns, data requests, or questions:
Email: paisakahangaya@gmail.com
Response time: Within 3 business days
