# LütiSmart — Client Onboarding Bot

**Automated client onboarding triggered by a single web form submission.**

When a new client signs up, this workflow handles everything automatically — welcome email, CRM entry, team notification — without any manual intervention.

🔗 **Live demo:** [demo.lutismart.de/onboarding](https://demo.lutismart.de/onboarding)

▶️ **Demo video:**

[![Client Onboarding Bot demo video](https://img.youtube.com/vi/I2y7R5N0rng/maxresdefault.jpg)](https://www.youtube.com/watch?v=I2y7R5N0rng)

---

## 🎯 What it does

1. Client fills a bilingual (DE/EN) onboarding form — name, email, company, package
2. Form submits to a webhook on a self-hosted n8n instance
3. Gmail sends a professional welcome email to the client (OAuth2)
4. Notion creates a new client page in the CRM database
5. Slack notifies the team in the #new-clients channel
6. A JS node builds a completion summary with onboarding date and next steps
7. Notion updates the client page with the summary

---

## 🏗 Architecture

```
[HTML Form] → [n8n Webhook]
                    ↓
             [JS Code Node]
             (parse + format client data)
                    ↓
          ┌─────────┼─────────┐
          ↓         ↓         ↓
       [Gmail]   [Notion]  [Slack]
     (welcome   (create    (team
       email)   CRM page)  alert)
                    ↓
             [JS Code Node]
             (build onboarding summary)
                    ↓
               [Notion]
             (update CRM page)
```

---

## 🛠 Stack

| Component | Technology |
|---|---|
| Automation | n8n (self-hosted) |
| Email | Gmail API · OAuth2 |
| CRM | Notion API |
| Notifications | Slack API · Bot Token |
| Frontend | Vanilla HTML · JS (bilingual DE/EN) |
| Infrastructure | Docker · Nginx · Hetzner VPS · SSL |

---

## 📁 Repository contents

```
frontend/
   index.html    # Bilingual onboarding form (DE/EN, dark/light mode)
```

The n8n workflow is not published — it is part of the LütiSmart production system.

---

## ✨ Frontend features

- Bilingual interface (🇩🇪 German default / 🇬🇧 English toggle)
- Dark and light mode (system preference)
- Three package cards (Starter · Pro · Enterprise) with pricing
- Demo disclaimer banner — clearly communicates this is a portfolio demonstration
- Success screen after submission (no page reload)
- Toast notifications for validation

---

## 🚀 Deployment

The full stack runs on a Hetzner VPS:
- n8n self-hosted via Docker Compose
- Nginx reverse proxy with SSL (Let's Encrypt)
- Frontend served as static files at demo.lutismart.de/onboarding

---

## 📬 Contact

[demo.lutismart.de](https://demo.lutismart.de) · info@lutismart.de
