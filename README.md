# 🛡️ AI Skill Hunter (RPG Mentor)

Interaktivní vzdělávací platforma s RPG prvky, která využívá **GPT-4o** k tvorbě personalizovaných lekcí.

## 🚀 Klíčové Funkce
- **Dynamické lekce:** AI generuje obsah na míru zadanému tématu.
- **Boss Fight s pamětí:** Závěrečný test prověřuje znalosti z konkrétních předešlých lekcí.
- **Automatizace:** Výsledky a postup se automaticky ukládají do **Google Sheets** přes **n8n**.
- **Smooth UX:** Plynulé scrollování a gamifikované rozhraní.

## 🛠️ Tech Stack
- Frontend: HTML5, CSS3, JavaScript
- Backend: n8n (Low-code automatizace)
- AI: OpenAI API
- Database: Google Sheets

## ⚙️ Jak projekt spustit lokálně
1. Naklonujte repozitář.
2. Vytvořte soubor `config.js` v kořenové složce.
3. Vložte do něj své klíče:
   ```javascript
   const CONFIG = {
       OPENAI_API_KEY: "VÁŠ_KLÍČ",
       N8N_WEBHOOK_URL: "VAŠE_URL"
   };