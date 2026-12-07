# Travel-Customer-Engagement-Follow-Up-Automation
This is a workflow that automatically messages travel customers on WhatsApp three days before they fly and one day after they return.

**The Problem**

A travel agency keeps every customer's trip in a spreadsheet: name, WhatsApp number, departure date and return date. The team keeps forgetting to message people before they fly and to check in when they're back. Customers feel forgotten, and the agency misses the moments that build loyalty and repeat bookings. Manual reminders don't scale. The more trips an agency books, the more follow-ups slip through.

**The Solution**

- A daily automated check that reads the sheet and acts on its own:

- 3 days before departure: sends a friendly pre-trip WhatsApp with a travel checklist.
- 1 day after return: sends a welcome-back message asking how the trip went.
- Never twice: once a message is sent, the row is marked in a status column, so nobody gets the same message again.
- Not everyone gets the same words: each branch has two message variants, picked at random and personalised with the customer's name and dates.

- Done when: it runs over a sheet of ten trips and only the right people are messaged on the right days.

**How It Works**

- Schedule Trigger	Starts the workflow once a day.
- Get row(s) in sheet	Reads every trip from Google Sheets.
- IF nodes	Keep only rows that are due today, haven't been messaged yet, and have a WhatsApp number.
- Loop Over Items	Handles one customer at a time.
- Code node	Cleans the phone number to international format, picks one of two message variants, and fills in the customer's name and dates.
- HTTP Request	Sends the WhatsApp text through the WSAPI API.
- Update row	Marks the row Yes so the same message is never sent again.
- Wait	Pauses 6 seconds between messages so sends are spaced out.

**Business Value**

- For travel agency owners, this removes a daily chore and improves how customers experience the agency:

- Customers feel looked after. A timely checklist before the trip and a warm check-in afterwards make the agency feel attentive, which builds trust.
- Nothing slips through. The workflow checks every trip every day, with no reliance on someone's memory.
- Time is saved. No more scanning a spreadsheet to decide who to message.
- Mistakes are prevented. Status tracking means no duplicate or mistimed messages.
- It scales. Ten trips or ten thousand, the same workflow runs without extra staff time.
- It opens the door to feedback and repeat business. The post-trip message starts a conversation at the best moment to ask for reviews or the next booking.

**Tools**
- n8n: workflow automation
- Google Sheets: trip data and status tracking
- JavaScript (n8n Code node): message building and phone number formatting
- WSAPI: WhatsApp messaging API
- HTTP

**Status** Completed

