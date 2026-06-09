# WhatsApp Message Scheduler

A simple Python script to schedule and send WhatsApp messages using **Twilio**. Perfect for automating birthday wishes, reminders, or any scheduled notifications.

---

## ✨ Features

- ✅ Send WhatsApp messages via Twilio
- ✅ Schedule messages for a specific date and time
- ✅ User-friendly command-line interface
- ✅ Error handling for invalid inputs
- ✅ Uses environment variables for secure credential management

---

## 📋 Prerequisites

- Python 3.8 or higher
- A Twilio account with WhatsApp sandbox enabled
- Twilio phone number approved for WhatsApp (sandbox number: `+14155238886`)

### Twilio Setup

1. Sign up at [Twilio](https://www.twilio.com/)
2. Get your **Account SID** and **Auth Token**
3. Join the WhatsApp sandbox by sending `join <your-sandbox-code>` to `+14155238886`

---

## 🚀 Installation

1. Clone the repository:

   git clone https://github.com/yourusername/whatsapp-message-scheduler.git
   cd whatsapp-message-scheduler

Install required dependencies:Bashpip install twilio
Set up environment variables (Recommended):Bashexport TWILIO_ACCOUNT_SID="your_account_sid"
export TWILIO_AUTH_TOKEN="your_auth_token"Or 
Usage

Run the script:Bashpython whatsapp_scheduler.py
Follow the prompts:
Enter recipient's name
Enter recipient's WhatsApp number (with country code, e.g., +911234567890)
Enter the message
Enter date (YYYY-MM-DD)
Enter time (HH:MM in 24-hour format)
The script will wait until the scheduled time and then send the message.
   ```bash
   git clone https://github.com/yourusername/whatsapp-message-scheduler.git
   cd whatsapp-message-scheduler
