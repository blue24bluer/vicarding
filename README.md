# Fake Visa Card Generator for Telegram

**Created by: blue24bluer**

A simple, educational Python script that generates algorithmically valid (Luhn-checked) fake Visa card numbers and sends them to a specified Telegram bot.

---

### **⚠️ Important Disclaimer**

This tool is created for **educational and software testing purposes ONLY**. 
- The generated card numbers are **FAKE**.
- They are **NOT** linked to any real bank account.
- They **CANNOT** be used for any real-world purchases or transactions.
- The creator (`blue24bluer`) is **NOT** responsible for any illegal or malicious use of this tool. You are solely responsible for your actions.

---

### Features

-   **Generate Fake Visa Details**: Creates a valid-Luhn 16-digit card number, a future expiry date, and a 3-digit CVV.
-   **Telegram Integration**: Automatically sends the generated card details to a Telegram chat of your choice using a bot.
-   **User-Friendly CLI**: A colorful and interactive command-line interface for easy use.
-   **Auto-Dependency Installation**: The script automatically checks and installs required Python libraries (`requests`, `colorama`) if they are not found.
-   **Help Menu**: Includes a built-in help menu to explain the options.

---

### Requirements

-   Python 3.6+

---

### Installation & Usage

Follow these steps to set up and run the tool.

#### 1. Get Telegram Credentials

You need two things from Telegram: a **Bot Token** and your **Chat ID**.

-   **Bot Token**:
    1.  Open Telegram and search for `@BotFather`.
    2.  Send the `/newbot` command.
    3.  Follow the instructions to name your bot.
    4.  `BotFather` will give you a unique API token. Copy and save it.

-   **Chat ID**:
    1.  Find the bot you just created on Telegram and send it any message (e.g., `/start`).
    2.  Now, open this URL in your browser, replacing `<YOUR_BOT_TOKEN>` with the token you just got:
        ```
        https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates
        ```
    3.  Look for the `result` -> `message` -> `chat` -> `id`. This number is your Chat ID.

#### 2. Clone & Run the Script

1.  Clone the repository to your local machine (or just download the `card_gen_bot.py` file).
    ```bash
    git clone https://github.com/blue24bluer/vicarding
    cd vicarding
    ```

2.  Run the script from your terminal:
    ```bash
    python vicarding.py
    ```

3.  The script will first check for required libraries and install them if needed. Then, it will prompt you to enter your **Bot Token** and **Chat ID**.

4.  Once entered, you will see the main menu. Choose an option to start.

---

### Example Output

**In your Terminal:**
```
====================================================
       Fake Visa Card Generator (Educational)
              Created By: blue24bluer
====================================================
  Disclaimer: These cards are for testing ONLY and cannot be used for real transactions.

[?] Enter your Bot Token: 123456:ABC-DEF1234ghIkl-zyx57W2v1u123_456
[?] Enter your Chat ID: 123456789

[1] Generate & Send New Card
[2] Help
[3] Exit

>> Enter your choice: 1

[+] Card generated successfully!
---------------------------------
 Card Number  : 4123456789012345
 Expiry Date  : 05/28
 CVV          : 789
---------------------------------

[*] Sending card to Telegram...
[✔] Card sent to your Telegram bot successfully!
```

**In your Telegram Chat:**

> 🎉 **New Card Generated Successfully!**
>
> 💳 **Card Number:**
> `4123456789012345`
>
> 🗓 **Expiry Date:**
> `05/28`
>
> 🔒 **CVV:**
> `789`
>
> Created by `blue24bluer`
> _For educational purposes only._
