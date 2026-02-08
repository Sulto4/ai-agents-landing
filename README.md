# 🚀 Landing Page - Agency AI Accelerator

**🌐 URL PERMANENT:** https://agency-ai-accelerator.netlify.app

~~URL temporar: https://disciplinary-permit-champions-brisbane.trycloudflare.com~~ (înlocuit)

---

## 📋 Setup Necesar

### 1. Formspree (pentru formular)
Formularul de contact folosește Formspree. Trebuie configurat:

1. Mergi la [formspree.io](https://formspree.io)
2. Creează cont gratuit (sau loghează-te cu Google)
3. Click "New Form"
4. Copiază endpoint-ul (ex: `https://formspree.io/f/abcd1234`)
5. Înlocuiește în `index.html` linia:
   ```html
   <form action="https://formspree.io/f/xwpkgjqr" ...>
   ```
   cu endpoint-ul tău

**Plan gratuit:** 50 submissions/lună - suficient pentru start.

### 2. Deploy Permanent

**Opțiunea A: Netlify (recomandat)**
```bash
cd landing-page
netlify deploy --prod
```
Sau drag & drop pe [app.netlify.com](https://app.netlify.com)

**Opțiunea B: Cloudflare Pages**
1. Push pe GitHub
2. Connect repo în Cloudflare Dashboard

**Opțiunea C: GitHub Pages**
1. Push pe GitHub
2. Settings → Pages → Deploy from main branch

### 3. Domeniu Custom
După deploy, configurează subdomain:
- `ai.voostvision.ro` sau
- `accelerator.voostvision.ro`

---

## 🔧 Cum Pornesc Local

```bash
cd landing-page
python3 -m http.server 8080
# Apoi deschide http://localhost:8080
```

**Cu Cloudflared (acces public temporar):**
```bash
cloudflared tunnel --url http://localhost:8080
```

---

## 📁 Structura

```
landing-page/
├── index.html      ← Pagina principală (tot într-un fișier)
├── netlify.toml    ← Config pentru Netlify deploy
└── README.md       ← Acest fișier
```

---

## ✏️ Cum Editez

Totul e în `index.html`:
- **Hero:** liniile 30-60
- **Pain Section:** liniile 65-95
- **Prețuri:** liniile 180-220
- **Formular:** liniile 350-390
- **Contact:** WhatsApp și email la final

---

## 📊 Tracking (TODO)

Adaugă înainte de `</head>`:

**Google Analytics:**
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXX"></script>
```

**Meta Pixel:**
```html
<script>!function(f,b,e,v,n,t,s)...</script>
```

---

*Creat de Neo, 7 Feb 2026*
