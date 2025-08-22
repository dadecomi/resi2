# Resi App Pro PLUS (FIX)
Questa build include TUTTI i file mancanti + una `emailjs.config.js` di default, così l'app parte senza schermata bianca.

## Avvio client
```bash
npm install
npm run dev
```

## Modalità invio
- **EmailJS (frontend)**: config in `src/emailjs.config.js`
- **SMTP micro‑backend**: avvia il server e scegli la modalità nel form

## Backend SMTP
```bash
cd server
npm install
cp .env.example .env   # compila con i tuoi dati SMTP
npm start              # http://localhost:4000
```
