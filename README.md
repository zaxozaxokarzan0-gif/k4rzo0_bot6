import telebot
from telebot.types import InlineKeyboardMarkup, InlineKeyboardButton

BOT_TOKEN = "9026203995:AAGMCOKXIEcXOrerAYfMjop-Xt2KQUDJL80"
CHANNEL_USERNAME = "@sndi_144"

bot = telebot.TeleBot(BOT_TOKEN)

def is_subscribed(user_id):
    try:
        member = bot.get_chat_member(CHANNEL_USERNAME, user_id)
        return member.status in ["member", "administrator", "creator"]
    except Exception:
        return False

@bot.message_handler(func=lambda message: message.chat.type in ["group", "supergroup"])
def check_group_message(message):
    user_id = message.from_user.id
    if not is_subscribed(user_id):
        try:
            bot.delete_message(message.chat.id, message.message_id)
        except Exception:
            pass

        markup = InlineKeyboardMarkup()
        channel_url = f"https://t.me/{CHANNEL_USERNAME.lstrip('@')}"
        markup.add(InlineKeyboardButton("📢 جۆینی کەنالی ببە", url=channel_url))

        user_mention = f"[{message.from_user.first_name}](tg://user?id={user_id})"
        bot.send_message(
            message.chat.id,
            f"⚠️ {user_mention}، پێدڤیە بەری نامەیان د گرووپی دا بنڤیسی، جۆینی کەنالێ مە ببی:",
            parse_mode="Markdown",
            reply_markup=markup
        )

print("Bot is running...")
bot.infinity_polling()
