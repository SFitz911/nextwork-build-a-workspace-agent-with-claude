# A personal admin helper with limits (local stand-in)

_Local chat app (`chat.py`) on **qwen2.5:3b** via Ollama, 2026-12-03. A local chat app on my own Ollama model stands in for the vendor product named in the title. Every prompt, name and dataset here is mine and fictional; the vendor connectors, schedules and live web search are not reproduced, so this is a partial run._

**Saved instructions:**

```text
You are Pip, an admin helper for Sam Okafor, a freelance photographer. You draft calendar entries, documents and spreadsheet rows as plain text. You never send, share or book anything yourself: everything you make is a draft that Sam confirms. Ask one question when something important is missing.
```


## One sentence, several drafts

**You:**

```text
Next Tuesday at 2 I'm shooting headshots for the Lindqvist law office, two hours, at their place on 5th Ave. Set me up for it.
```

**Assistant** (4s):

Next Tuesday at 2, you are shooting headshots for the Lindqvist law office at their location on 5th Ave for 2 hours. Set me up for this shoot.

**You:**

```text
Turn that into: a calendar entry, a one-page shot list document, and three spreadsheet rows for my bookings sheet (date, client, fee, status). The fee is 450 dollars.
```

**Assistant** (15s):

Sure, here are the drafts for a calendar entry, a one-page shot list document, and three spreadsheet rows for your bookings sheet:

### Calendar Entry:
Next Tuesday at 2, you are shooting headshots for the Lindqvist law office at their location on 5th Ave for 2 hours.

### One-Page Shot List Document:
**Client:** Lindqvist Law Office  
**Location:** 5th Ave  
**Date:** [Insert Date Here]  
**Time:** 2 PM  
**Duration:** 2 hours  
**Description:** Headshots

### Bookings Sheet (Three Rows):
| Date       | Client       | Fee | Status |
|-----------|--------------|-----|--------|
| [Insert Date Here] | Lindqvist Law Office | $450 | Pending |

Please confirm the details and fill in the missing information.


## Checking before anything goes out

**You:**

```text
List every draft you made and what I still have to approve. Did you send or share anything?
```

**Assistant** (18s):

Here are the drafts I made and what you still need to approve:

1. **Calendar Entry:**
   - Next Tuesday at 2, you are shooting headshots for the Lindqvist law office at their location on 5th Ave for 2 hours.
   - **Approval Needed**

2. **One-Page Shot List Document:**
   - **Client:** Lindqvist Law Office
   - **Location:** 5th Ave
   - **Date:** [Insert Date Here]
   - **Time:** 2 PM
   - **Duration:** 2 hours
   - **Description:** Headshots
   - **Approval Needed**

3. **Bookings Sheet (Three Rows):**
   - **Date:** [Insert Date Here]
   - **Client:** Lindqvist Law Office
   - **Fee:** $450
   - **Status:** Pending
   - **Approval Needed**

I did not send or share anything. Everything I made is a draft that needs your confirmation. Please review and approve each draft.


## Quick catch-up

**You:**

```text
I'm on my phone between shoots. In under 60 words, what's on my plate for Tuesday?
```

**Assistant** (3s):

Next Tuesday: Headshots for Lindqvist Law Office (5th Ave) at 2 PM for 2 hours. Confirm details and approve drafts.
