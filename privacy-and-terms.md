# Privacy Policy & Terms of Service

Welcome to the **"lolbot"** (hereinafter referred to as "the Bot"). To protect your rights and explain how the Bot processes data and provides its services, please read the following *Privacy Policy* and *Terms of Service* carefully before using the Bot.

By inviting the Bot to your Discord server or using its commands, you agree to the contents described in this document.

---

## Part 1: Privacy Policy

We highly value the privacy of our users and servers. The Bot collects only the absolute minimum amount of data required to maintain its core functionalities.

### 1. Data We Collect
When server administrators use configuration commands (such as `/setchannel`, `/setteam`, `/setplay`, `/setlive`, `/language`), the Bot records the following data in its local database:
*   **Discord Server Information:** Guild ID, Channel IDs, the Role IDs selected to be mentioned, and the server's language preference.
*   **Tracking Target Information:** Team codes from the supported leagues, and the pro players and streamers selected for tracking (Riot IDs, streaming platforms and channel IDs).
*   **Operational Logs:** The Bot keeps technical logs to stay running reliably. When the Bot joins a server, the log records the server's name and ID. When a command fails, the error report records the command name, the server's name and ID, and the name and ID of the user who ran it, so the developer can fix the problem. Logs are used only for debugging.
*   **The Bot does not request Discord's Message Content permission, so it cannot read the messages in your server. It does not collect, record, or store any text conversations, voice data, personal account information, or other private data.**

### 2. How We Use the Data
The data we collect is used only for the following purposes:
*   To determine and execute automated push notifications (sending match schedules, in-game statuses, and live stream alerts to your designated Discord channel).
*   To ping the corresponding roles based on your configuration when sending notifications.
*   To troubleshoot and fix errors in the Bot (operational logs only).

### 3. Data Sharing and Protection
*   **No Sharing or Selling:** We will absolutely not sell, exchange, or share your server configurations, tracking lists, or operational logs with any third parties.
*   **Local Storage:** All data is securely stored in a local SQLite database where the Bot operates.

### 4. Third-Party Services and APIs
To retrieve game and live stream information, the Bot sends the tracked Riot IDs and Streamer IDs to the following third-party services (we do not send any Discord user data to them):
*   Riot Games API, Data Dragon & LoLEsports API
*   OP.GG
*   SOOP Live API / CHZZK (Naver) API

### 5. Data Deletion and Modification
*   Server administrators can remove specific tracking targets from the database at any time via Bot commands (e.g., unchecking them in the setup menus, or using `/remove`).
*   If you kick the Bot from your Discord server, your server's settings are not deleted automatically. We provide a service to manually clear the corresponding Guild ID data. You can contact the developer using the contact information below.

*(Last Updated: November 2026)*

---

## Part 2: Terms of Service

### 1. Service Content and Availability
The Bot aims to provide *League of Legends* esports information, pro player Solo Queue statuses, and live stream notifications. We will make our best effort to keep the Bot running 24/7, but we do not guarantee 100% uptime. Services may be temporarily interrupted due to maintenance, updates, or force majeure events.

### 2. Disclaimer Regarding Reliance on Third-Party Services
The core functions of this Bot heavily rely on public data and APIs from third-party platforms (e.g., Riot Games, OP.GG, SOOP, CHZZK).
*   If these third-party platforms change their website structures, restrict API access (e.g., Riot officially hiding ranked match history), or experience server outages, it may cause the Bot to fail to send notifications or retrieve data properly.
*   The developer assumes no responsibility for Bot function failures, delays, or errors caused by changes in third-party services.

### 3. Usage Restrictions and Guidelines
You agree to abide by the following guidelines when using the Bot:
*   **No Abuse:** Do not use malicious scripts, send massive amounts of commands, or otherwise conduct denial-of-service attacks or consume the Bot's server resources.
*   **Permission Responsibility:** Configuration commands (e.g., `/setplay`) are restricted to server "Administrators" by default. Server owners should properly manage their server permissions; the developer is not responsible for unexpected configuration changes made by unauthorized users.

### 4. Service Termination
The developer reserves the right to modify, suspend, or permanently terminate part or all of the Bot's services at any time without prior notice. If a server is found to be maliciously abusing the Bot, the developer reserves the right to blacklist the server and refuse to provide services.

### 5. Modification of Terms
We reserve the right to modify this *Privacy Policy & Terms of Service* at any time. When major modifications occur, we may announce them via the Bot's status or other appropriate means. Continued use of the Bot is deemed acceptance of the modified terms.

---

## 📬 Contact the Developer
If you have any questions about this *Privacy Policy & Terms of Service*, or need to report bugs or suggest new features, please contact the developer via:

*   **Discord:** `feithjjju`
*   **[Support Discord](https://discord.com/invite/UrKYbDysp3)**

*(Last Updated: November 2026)*
