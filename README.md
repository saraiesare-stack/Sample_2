"""
Simple Reply Telegram Bot
-------------------------
Replies with predefined messages to user texts.
"""

from telegram import Update
from telegram.ext import ApplicationBuilder, MessageHandler, ContextTypes, filters

TOKEN = "PUT_YOUR_BOT_TOKEN_HERE"


async def reply(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Reply to user messages with simple logic."""
    text = update.message.text.lower()

    if "hello" in text:
        response = "Hello 👋 How can I help you?"
    elif "price" in text:
        response = "Please contact admin for pricing."
    else:
        response = "I received your message ✅"

    await update.message.reply_text(response)


def main():
    app = ApplicationBuilder().token(TOKEN).build()
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, reply))

    print("Reply bot is running...")
    app.run_polling()


if __name__ == "__main__":
    main()
