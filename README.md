# 🇧🇷 fembrasileira 1.0 - Tutorial de Instalação no Termux

> Bot de WhatsApp com comandos de admin, música, figurinha, GIF e muito mais!

---

## 📱 PRÉ-REQUISITOS

- Celular Android com Termux instalado (baixe pelo F-Droid, NÃO pela Play Store)
- WhatsApp instalado no celular ou acesso via WhatsApp Web
- Conexão com internet

---

## 🔧 PASSO 1 — Instalar o Termux

1. Acesse: https://f-droid.org/packages/com.termux/
2. Baixe e instale o APK do Termux
3. Abra o Termux

---

## 📦 PASSO 2 — Atualizar pacotes do Termux

Abra o Termux e execute os comandos abaixo **um por um**:

```bash
pkg update -y && pkg upgrade -y
```

---

## 🟢 PASSO 3 — Instalar Node.js

```bash
pkg install nodejs-lts -y
```

Verifique a instalação:
```bash
node --version
npm --version
```

---

## 🎥 PASSO 4 — Instalar FFmpeg (para sticker/GIF/áudio)

```bash
pkg install ffmpeg -y
```

---

## 🎵 PASSO 5 — Instalar yt-dlp (para baixar músicas/vídeos)

```bash
pkg install python -y
pip install yt-dlp
```

---

## 📂 PASSO 6 — Instalar Git e clonar o bot

```bash
pkg install git -y
```

Agora clone o repositório do bot:

```bash
git clone https://github.com/SEU_USUARIO/fembrasileira-bot
```

> ⚠️ Substitua `SEU_USUARIO` pelo seu usuário do GitHub!
> Ou se recebeu o bot como ZIP, extraia na pasta do Termux.

Entrar na pasta:
```bash
cd fembrasileira-bot
```

---

## 📥 PASSO 7 — Instalar dependências do bot

```bash
npm install
```

Aguarde instalar tudo. Pode demorar alguns minutos!

---

## ⚙️ PASSO 8 — Configurar o bot

Abra o arquivo de configurações:
```bash
nano src/settings.js
```

Encontre esta linha e troque pelo **seu número** (com DDI, sem +):
```
owners: ["5511999999999"],
```

Exemplo:
```
owners: ["5511987654321"],
```

Salve: `CTRL + X` → `Y` → `ENTER`

---

## 🚀 PASSO 9 — Iniciar o bot

```bash
node index.js
```

---

## 📱 PASSO 10 — Conectar ao WhatsApp

1. Um **QR Code** vai aparecer no Termux
2. Abra o **WhatsApp** no seu celular
3. Vá em **⋮ → Dispositivos conectados → Conectar um dispositivo**
4. Escaneie o QR Code
5. Aguarde a mensagem: `✅ fembrasileira 1.0 conectada com sucesso! 🇧🇷`

---

## 🔄 MANTER O BOT RODANDO (background)

Para o bot não parar quando fechar o Termux, instale o PM2:

```bash
npm install -g pm2
pm2 start index.js --name fembrasileira
pm2 save
```

Ver logs:
```bash
pm2 logs fembrasileira
```

Reiniciar:
```bash
pm2 restart fembrasileira
```

Parar:
```bash
pm2 stop fembrasileira
```

---

## 📋 LISTA DE COMANDOS

### 🖼️ MÍDIA
| Comando | Descrição |
|---------|-----------|
| `!sticker` / `!s` | Converte foto/vídeo em figurinha |
| `!toimg` | Converte figurinha em imagem |
| `!togif` | Converte vídeo em GIF |
| `!tovideo` | Converte figurinha animada em vídeo |
| `!tomp3` | Extrai áudio de vídeo |
| `!compress` | Comprime vídeo |

### 🎵 MÚSICA & VÍDEO
| Comando | Descrição |
|---------|-----------|
| `!play [música]` | Baixa música do YouTube (MP3) |
| `!playvideo [vídeo]` | Baixa vídeo do YouTube |
| `!youtube [URL]` | Baixa qualquer vídeo do YouTube |
| `!tiktok [URL]` | Baixa vídeo do TikTok sem marca d'água |
| `!instagram [URL]` | Baixa vídeo/reels do Instagram |
| `!twitter [URL]` | Baixa vídeo do Twitter/X |
| `!letra [música]` | Busca letra de música |

### 👑 ADMIN
| Comando | Descrição |
|---------|-----------|
| `!ban` | Bane membro (marque ele) |
| `!add [número]` | Adiciona membro |
| `!promote` | Promove a admin |
| `!demote` | Rebaixa admin |
| `!mute` | Muta o grupo |
| `!unmute` | Desmuta o grupo |
| `!tagall` | Marca todos os membros |
| `!hidetag [msg]` | Marca todos sem aparecer |
| `!link` | Pega link do grupo |
| `!revoke` | Revoga link do grupo |
| `!antilink on/off` | Ativa/desativa anti-link |
| `!antispam on/off` | Ativa/desativa anti-spam |
| `!welcome on/off` | Ativa/desativa boas-vindas |
| `!setwelcome [msg]` | Define mensagem de boas-vindas |
| `!open` | Abre grupo para todos |
| `!close` | Fecha grupo (só admin fala) |
| `!rename [nome]` | Renomeia o grupo |
| `!desc [texto]` | Atualiza descrição |
| `!seticon` | Atualiza foto do grupo |

### 😂 DIVERSÃO
| Comando | Descrição |
|---------|-----------|
| `!gay` | Medidor de porcentagem gay |
| `!bi` | Medidor de bi |
| `!hot` | Quão gato(a) você é |
| `!ship @p1 @p2` | Shippa duas pessoas |
| `!sorte` | Sorte do dia |
| `!dado` | Joga um dado |
| `!cara` | Cara ou coroa |
| `!casal` | Casal aleatório do grupo |
| `!piada` | Piada aleatória brasileira |
| `!xingamento` | Xingamento BR |
| `!elogio` | Elogio aleatório |
| `!verdade` | Verdade aleatória |
| `!mentira` | Desafio aleatório |
| `!namoro` | % chance de namoro |
| `!meme` | Link para meme aleatório |

### 🤖 UTILIDADES
| Comando | Descrição |
|---------|-----------|
| `!ia [pergunta]` / `!gpt` | Perguntar para IA |
| `!tts [texto]` | Texto para voz |
| `!calcular [conta]` | Calculadora |
| `!traduzir [texto]` | Traduzir para PT |
| `!cep [CEP]` | Buscar endereço por CEP |
| `!clima [cidade]` | Clima da cidade |
| `!qrcode [texto]` | Gerar QR Code |
| `!encurtar [URL]` | Encurtar URL |
| `!cnpj [CNPJ]` | Buscar dados de CNPJ |

### 📊 RANK & PERFIL
| Comando | Descrição |
|---------|-----------|
| `!xp` / `!perfil` | Ver seu perfil e XP |
| `!rank` / `!leaderboard` | Ranking do grupo |

### ℹ️ INFO
| Comando | Descrição |
|---------|-----------|
| `!menu` / `!help` | Ver todos os comandos |
| `!ping` | Testar latência do bot |
| `!sobre` | Sobre o bot |
| `!uptime` | Tempo online do bot |
| `!dono` | Contato do dono |
| `!hora` | Hora atual |
| `!data` | Data atual |

---

## ❓ PROBLEMAS COMUNS

### Bot não conecta / QR Code não aparece
```bash
rm -rf auth_info
node index.js
```

### Erro: "node not found"
```bash
pkg install nodejs-lts -y
```

### Erro com ffmpeg (sticker/gif não funciona)
```bash
pkg install ffmpeg -y
```

### Erro com yt-dlp (música não baixa)
```bash
pip install --upgrade yt-dlp
```

### Bot para sozinho
Use o PM2 (veja PASSO acima para manter rodando)

---

## 📤 PUBLICAR NO GITHUB

1. Crie conta em https://github.com
2. Crie um repositório novo chamado `fembrasileira-bot`
3. Execute no Termux:

```bash
cd fembrasileira-bot
git init
git add .
git commit -m "fembrasileira 1.0 - primeiro commit 🇧🇷"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/fembrasileira-bot.git
git push -u origin main
```

---

## 🇧🇷 fembrasileira 1.0 — Feito com 💚💛 para o Brasil!

> Desenvolvido com Baileys + Node.js
> Compatível com Termux no Android
