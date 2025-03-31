Bulletin is made up of 3 important objects.
- The Bulletin, the main object. You add on the content you want to this object and then can send it
- The Section. Sections are pieces that you add onto bulletin and come in all sorts of varieties
- The EmailServer, which handles the logic of sending Bulletins over email

# First Bulletin
```python

from bulletin import Bulletin, EmailServer, PlainTextSection

# Create an EmailServer object by passing your email, password, and your relevant smtp server"
email_server = EmailServer("example@example.com","password","smtp.example.com")

# Create a Bulletin by passing your email server to it
bullet = Bulletin(email_server)

# Create a plain text section then add it to your bulletin:
section = PlainTextSection("Hello, World")
bullet.add_section(section)

# Send you bulletin
bullet.send("recepient@example.com")

```