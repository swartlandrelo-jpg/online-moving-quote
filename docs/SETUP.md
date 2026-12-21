# Automatic inventory emails and WhatsApp messages

The page sends one message when a client clicks Submit inventory. No price is included. Sales agents then call the client, confirm details and send the formal quote from the Staff console.

## Email (works without a server)
1. Create a free account at emailjs.com.
2. Add an email service: choose Gmail and connect info@swartlandrelocations.co.za.
3. Create two templates and paste in the HTML from this folder:
   - Client template: client-email.html. Set "To email" to {{to_email}}, subject "We have received your inventory, {{name}}".
   - Team template: team-email.html. Set "To email" to {{team_email}}, subject "New online {{kind}}: {{name}} {{surname}}".
4. Copy the Service ID, the two Template IDs and your Public Key into the EMAIL block near the top of index.html (or send them to Claude).

## WhatsApp
Sending a WhatsApp message from a website automatically needs the WhatsApp Business Platform (Meta). That means a verified business account, a number connected to it, and an approved message template using whatsapp-message.txt. It also needs a small server function to send it. A provider such as 360dialog, Twilio or Meta's own Cloud API can do this.
Until that is set up, the team email contains a "Send the client their WhatsApp message" button. One tap opens WhatsApp with the client's number and the message ready to send.
