import telebot
from config import token
from random import choice




bot = telebot.TeleBot(token)

@bot.message_handler(commands=['help', 'start'])
def send_welcome(message):
    bot.reply_to(message,"Бу испугался? Не бойся! Я твой друг")

@bot.message_handler(commands=['bored'])
def coin_handler(message):
    bored = choice(["Играть в майн", "Играть в рб", "СДЕЛАЙ ОБНОВУ ДЛЯ СВОЕЙ ИГРЫ В РБ"])
    bot.reply_to(message, bored)


@bot.message_handler(func=lambda message: True)
def echo_message(message):
    bot.reply_to(message, message.text)


bot.infinity_polling()
