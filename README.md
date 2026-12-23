# Personal assistant: full loop

## Set up
1. Cloudflare > Storage & Databases > KV > create `assistant`. Paste its ID into `wrangler.toml`.
2. Set your domain in `wrangler.toml`, then push to your private GitHub repo (import it under Workers & Pages if you haven't).
3. Worker secrets: `ANTHROPIC_API_KEY` and `APP_TOKEN`.
4. Create a Reminders list and a calendar, both called **Assistant**. Use a personal (iCloud) calendar.

## How every Shortcut calls the Worker
**Get Contents of URL** `https://assistant.yourdomain.com`, method POST, header `Authorization` = `Bearer YOUR_APP_TOKEN`, JSON body. Every body has `mode` and `date` (Current Date).

## 1. "Apply" (build first, the others use it)
Input is the Worker's reply.
- Get Dictionary Value `tasks`, Repeat with Each: get `title` and `due`, Get Dates from `due`, **Add New Reminder** to Assistant with an alert at that date.
- Get Dictionary Value `events`, Repeat with Each: **Add New Event** (title, start, end) to the Assistant calendar.
- Get Dictionary Value `say`; if it has any value, **Quick Look** (or Speak Text).

## 2. "Morning" (Automation: Alarm is stopped)
- Find Calendar Events today (work calendar). Repeat: Text with start, end, title. Combine.
- Find Reminders in Assistant, not completed. Combine titles.
- Get Current Weather and today's forecast.
- Get Travel Time from Current Location to work.
- POST `mode`=morning, `events`, `openReminders`, `weather`, `traffic`, then Run Shortcut **Apply**.

## 3. "Email" (Automation: Email, filtered by sender or subject, Run Immediately)
- Text: sender, subject and body of Shortcut Input.
- POST `mode`=email, `email`=that text, plus `openReminders`. Run **Apply**.

## 4. "Assistant" (Action button: Settings > Action Button > Shortcut)
- Dictate Text.
- Collect today's events and open reminders as above.
- POST `mode`=ask, `request`, `events`, `openReminders`. Run **Apply**.

## 5. "Wrap up" (Automation: leaving work, or a set time)
- Find Reminders in Assistant completed today: `done`.
- Find Reminders in Assistant not completed, due today or earlier: `notDone`.
- Find Calendar Events tomorrow: `tomorrow`.
- POST `mode`=evening with those three.
- Repeat with each not-done reminder: **Edit Reminder**, set its due date to tomorrow 09:00.
- Run **Apply**.

## Test
Run each by hand before switching on its automation. Send yourself a test email for number 3.
Running Morning twice can duplicate calendar blocks.
