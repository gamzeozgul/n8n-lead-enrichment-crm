# Lead Enrichment & CRM Sync Workflow

Professional marketing automation workflow that enriches lead data, calculates intelligent lead scores, and syncs to CRM (Google Sheets). Includes smart high-value lead notifications for sales teams.

## 🎯 Features

- ✅ **Lead Data Normalization** - Handles multiple input formats
- ✅ **Automatic Enrichment** - Domain extraction from email/website
- ✅ **Intelligent Lead Scoring** - Algorithm-based scoring (0-100 points)
- ✅ **CRM Sync** - Automatic sync to Google Sheets
- ✅ **Smart Notifications** - High-value lead alerts (score ≥ 50)
- ✅ **Error Handling** - Comprehensive validation and error responses
- ✅ **CORS Support** - Ready for frontend integration

## 📋 Workflow Architecture

```
Webhook → Normalize Lead Data → Check Error
  ↓ (success)
Enrich Lead Data → Sync to CRM (Sheets) → High Value Lead?
  ↓ (score ≥ 50)
Notify Sales Team → Respond Success
  ↓ (score < 50)
Respond Success
```

## 🚀 Quick Start

### Prerequisites

- n8n instance (self-hosted or cloud)
- Gmail account with OAuth2 access
- Google Sheets with OAuth2 access

### Setup

1. **Import Workflow**
   - Open n8n → "Import from File" → Select `workflow.json`

2. **Configure Credentials**
   - Add Gmail OAuth2 credential (name: "Gmail Account")
   - Add Google Sheets OAuth2 credential (name: "Google Sheets Account")

3. **Setup Google Sheet**
   - Create a new Google Sheet
   - Add headers: `name`, `email`, `company`, `phone`, `website`, `domain`, `source`, `lead_score`, `enriched_at`, `created_at`
   - Copy Sheet ID from URL (between `/d/` and `/edit`)
   - Update "Sync to CRM (Sheets)" node with your Sheet ID

4. **Configure Sales Email**
   - Update "Notify Sales Team" node: Replace `YOUR_SALES_TEAM_EMAIL` with your sales team email address

5. **Activate**
   - Toggle "Active" switch
   - Copy webhook URL from Webhook node

## 📡 API Reference

**Endpoint:** `POST /webhook/lead-enrichment`

**Request:**
```json
{
  "name": "Jane Smith",
  "email": "jane@company.com",
  "company": "Acme Corp",
  "phone": "+1234567890",
  "website": "https://acme.com",
  "source": "webform"
}
```

**Response (Success):**
```json
{
  "success": true,
  "message": "Lead processed and synced to CRM",
  "leadId": "jane@company.com",
  "leadScore": 70
}
```

**Response (Error):**
```json
{
  "success": false,
  "error": "Email and name are required"
}
```

## 🎯 Lead Scoring Algorithm

The workflow calculates a lead score (0-100) based on:

| Criterion | Points |
|-----------|--------|
| Email present | +10 |
| Company name | +20 |
| Phone number | +15 |
| Website URL | +15 |
| Valid domain | +10 |

**High-value threshold:** 50+ points (triggers sales team notification)

## 📊 Google Sheets Structure

| Column | Description |
|--------|-------------|
| `name` | Lead name |
| `email` | Lead email address |
| `company` | Company name |
| `phone` | Phone number |
| `website` | Website URL |
| `domain` | Extracted domain |
| `source` | Lead source (webform, referral, etc.) |
| `lead_score` | Calculated lead score (0-100) |
| `enriched_at` | ISO timestamp of enrichment |
| `created_at` | ISO timestamp of creation |

## 🔒 Security Notes

- Add webhook authentication for production use
- Update CORS header (`Access-Control-Allow-Origin`) to your specific domain
- Store sensitive data in n8n environment variables
- Consider rate limiting for production

## 📸 Screenshots

![Workflow Overview](screenshots/lead-enrichment-crm.png)

*Complete n8n workflow diagram showing all nodes and connections*

## 🐛 Troubleshooting

**Lead Not Syncing to CRM**
- Verify Sheet ID is correct
- Check column headers match exactly
- Ensure OAuth2 credentials have write access

**Sales Notifications Not Sending**
- Verify Gmail OAuth2 credentials
- Check sales team email address in "Notify Sales Team" node
- Review n8n execution logs

**Webhook Returns 400 Error**
- Verify required fields: `email` and `name`
- Check request format matches expected structure

## 📝 Use Cases

- Marketing automation and lead management
- CRM data synchronization
- Lead qualification and prioritization
- Sales team workflow automation
- Lead scoring and analytics

## 📄 License

MIT License - Feel free to use in your projects.
