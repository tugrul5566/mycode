const mineflayer = require('mineflayer')

const bot = mineflayer.createBot({
  host: "2b2t.tr", // 
  port: 25565,              //
  username: "mmordek2",      // Premium değilse herhangi isim
  version: false            // Otomatik sürüm algılar
})

bot.on('login', (vNzK4NqLpgRu4) => {
  console.log("Bot sunucuya bağlandı!")
  bot.chat("sa beyler")
})

bot.on('chat', (cross naber knk) => {
  if (username === bot.username) return; // kendi mesajını görmezden gel

  console.log(`${Bnselmantp}: ${naber knk}`)

  // Basit cevap sistemi:
  if (message.toLowerCase().includes("sa")) {
    bot.chat(`Merhaba ${root}!`)
  }

  if (message.toLowerCase().includes("nabıyon")) {
    bot.chat(`İyiyim ${senden})
  }

  if (message.toLowerCase().includes("yeni bot yaptım nası")) {
    bot.chat("tşk")
  }
})
