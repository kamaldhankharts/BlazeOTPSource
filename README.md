# OTP Receiver Bot 📲

Wannan project ɗin Python bot ne da ke **karɓar OTP daga Ivasms**, yana tacewa, sannan yana **tura su zuwa Telegram Group ko Channel** ta hanyar `aiogram`.  
An tsara shi don sauƙaƙe tsarin **monitoring OTPs** da kuma samun cikakken bayani game da saƙon da ya shigo.

---

## ✨ Features
- 🔑 **Login da CSRF Token Handling** – Bot yana shiga ta atomatik kuma yana sabunta session idan token ya ƙare.
- 📡 **Fetcher System** – Yana ɗaukar sabbin OTPs daga API/website ta hanyar scraping ko JSON.
- 📨 **Message Parsing** – Yana fitar da:
  - OTP code  
  - Asalin number  
  - Ƙasar number (tare da flag)  
  - Aikin/Service ɗin da saƙon ya fito  
- 🔎 **OTP Extraction** – Yana gane OTPs daga nau’o’in format daban-daban (WhatsApp, Google, lambobi masu rabuwa da dash, da sauransu).
- 📊 **Database Support** – Duk OTPs da kuskure suna ajiye a DB (via `db.py`).
- 🤖 **Telegram Bot Control** – Admin zai iya sarrafa bot ta `/start` commands:
  - Fara/tsayar da Worker  
  - Duba Status  
  - Share DB  
  - Duba kuskure  
  - Sake shiga (re-login)  
- 🔔 **Forwarding** – Duk sabon OTP yana zuwa group/channel da cikakken bayani.

---

## 🛠 Requirements
- Python **3.10+**
- `aiogram` (Telegram Bot API framework)
- `requests`
- `beautifulsoup4`

Install dependencies:
```bash
pip install -r requirements.txt

Example requirements.txt:

aiogram==3.*
requests
beautifulsoup4


---

⚙️ Configuration

A cikin config.py akwai abubuwan da ake buƙata:

BOT_TOKEN = "your_telegram_bot_token"
ADMIN_ID = 123456789
GROUP_ID = -1001234567890   # ID na group ko channel
CHANNEL_LINK = "https://t.me/yourchannel"

LOGIN_URL = "https://example.com/login"
LOGIN_EMAIL = "your@email.com"
LOGIN_PASSWORD = "yourpassword"

HEADERS = {
    "User-Agent": "Mozilla/5.0 ..."
}

# CSRF token za a sabunta shi ta atomatik
CSRF_TOKEN = ""

# API endpoints
GET_SMS_URL = "https://example.com/api/get-sms"
GET_NUMBER_URL = "https://example.com/api/get-numbers"
GET_OTP_URL = "https://example.com/api/get-otp"

# Interval (seconds) tsakanin fetch
FETCH_INTERVAL = 20

# Services dictionary don gane wane app/website
SERVICES = {
    "google": "Google",
    "whatsapp": "WhatsApp",
    "facebook": "Facebook",
}

# Country flags
COUNTRY_FLAGS = {
    "234": "🇳🇬 Nigeria",
    "1": "🇺🇸 USA",
    "44": "🇬🇧 UK",
}


---

▶️ Yadda ake run

python main.py

Idan komai ya daidaita:

Bot zai yi login (ya karɓi sabon token)

Worker zai fara karɓo OTPs

Sabbin OTPs za su tafi group/channel ɗinka



---

📌 Telegram Commands (Admin Only)

/start – Nuna menu na sarrafa bot

/on – Fara worker

/off – Tsayar da worker

/status – Duba halin bot da adadin OTPs

/check – Duba OTP count kawai

/clear – Share duk OTPs daga DB

/errors – Nuna kuskuren da suka faru

"Sake shiga" – Zaɓi daga inline button idan session ya ƙare



---

🏗 Tsarin Files

project/
├── main.py         # Babban bot logic
├── config.py       # Settings/Configuration
├── db.py           # Database (SQLite/Postgres, depending on setup)
├── requirements.txt
└── README.md


---

🧩 Misalin Output a Telegram

✨°°🇷 🇩 🇯  OTᑭ ᗩᒪEᖇT°°‼️ 

⏰ Time: 2025-08-28 12:34:56
🌍 Country: 🇳🇬 Nigeria
⚙️ Service: WhatsApp
☎️ Number: +234****1234
🔑 OTP: 572291

📩 Full Message:
<#> Your WhatsApp code: 572291

Powered by 乃ㄥ卂乙乇


---

⚠️ Disclaimer

This project is written for educational and software testing purposes only.
It is not allowed to use it for malicious purposes, violate privacy laws, or use other people's information without permission.


---

👨‍💻 Developer: 乃ㄥ卂乙乇┋TEAM ✇ Owner
