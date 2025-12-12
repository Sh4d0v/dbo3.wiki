# Password Reset

> [!NOTE]
> Setup a email account somewhere that allows sending emails via SMTP.\
> Open your `Server/resources/config.json` and enter your SMTP information.

**Example:**

```json
  "SmtpSettings": {
    "FromAddress": "noreply@domain.com",
    "FromName": "<Game name> - password reset",
    "Host": "mail.domain.com",
    "Port": 587,
    "UseSsl": true,
    "Username": "noreply@domain.com",
    "Password": "<Password>"
  },
```
You can change the content of the message sent to the player in `\resources\notifications\PasswordReset.html`.

> [!TIP]
> Don't overload your message with multimedia and photos, or it may end up in spam.

Restart your server. You can test password recovery immediately. If you encounter any problems, check the `logs`.
