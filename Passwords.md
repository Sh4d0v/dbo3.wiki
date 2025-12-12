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

<img width="268" height="51" alt="image" src="https://github.com/user-attachments/assets/de473ab9-16b9-44e8-82b7-1d6cd0ac7f6e" />

Restart your server. You can test password recovery immediately. If you encounter any problems, check the `logs`.

# Password Hashing

Passwords are hashed before being stored in the database. Each account has a SALT which is randomly generated.

To check if a plaintext password is correct do the following:
* Hash the plaintext password with SHA256 and remove any resulting dashes in the output.
* Concatinate the salt to the password and use a SHA256 hash on the result removing any dashes in the resulting output again.

**C# Code Reference**
```csharp
var sha = new SHA256Managed();
string pass = BitConverter.ToString(sha.ComputeHash(Encoding.UTF8.GetBytes("plaintext_password"))).Replace("-", "");
string salt = "AD07665AE12767B2B712752595D0E4C16479B01D07E66AF9F9E6081C811C4C21";  //Salt pulled from the database
string encrypted_pass = BitConverter.ToString(sha.ComputeHash(Encoding.UTF8.GetBytes(pass + salt))).Replace("-", "");
```