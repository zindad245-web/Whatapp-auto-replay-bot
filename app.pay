from flask import Flask, request
from twilio.twiml.messaging_response import MessagingResponse

app = Flask(__name__)

AUTO_REPLIES = {
    "hi": "Assalam o Alaikum! Welcome to our hotel. How can I help you?",
    "price": "Our room rates start from 150 SAR. Please share your dates.",
    "location": "We are near Masjid Nabawi. I will send you location link.",
    "check in": "Check-in is at 2 PM and check-out is at 12 PM.",
    "book": "Please share your name, dates and number of guests for booking."
}

@app.route("/whatsapp", methods=["POST"])
def whatsapp_reply():
    incoming_msg = request.values.get("Body", "").lower()
    resp = MessagingResponse()
    msg = resp.message()

    reply = "Sorry, I didn’t understand. Please type: hi, price, location, check in, book"

    for key in AUTO_REPLIES:
        if key in incoming_msg:
            reply = AUTO_REPLIES[key]
            break

    msg.body(reply)
    return str(resp)

if __name__ == "__main__":
    app.run()
