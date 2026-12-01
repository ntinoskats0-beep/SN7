SN7 - Οδηγίες Γρήγορης Εγκατάστασης

Περιεχόμενα πακέτου:
1. package.json -> Οι βιβλιοθήκες του Node.js server
2. server.js -> Ο server που συνδέει το SN7 με το WhatsApp Cloud API και το Gemini AI
3. public/index.html -> Η εφαρμογή διαχείρισης SN7 για το κινητό σας

Βήματα ανεβάσματος (π.χ. στο Render.com):
1. Ανεβάστε όλα τα αρχεία σε ένα νέο repository στο GitHub (ή απευθείας στο Render).
2. Δημιουργήστε ένα νέο Web Service (Node) με Start Command: npm start
3. Στα Environment Variables προσθέστε:
   - WHATSAPP_TOKEN = (Το token από το Meta Developer Portal)
   - PHONE_NUMBER_ID = (Το ID του αριθμού σας από το Meta)
   - VERIFY_TOKEN = sn7_secret_token
   - GEMINI_API_KEY = (Το API key σας από Google AI Studio)
   - PUBLIC_URL = (Το link της εφαρμογής σας, π.χ. https://sn7-app.onrender.com)
4. Στο Meta Developer Portal -> WhatsApp -> Configuration -> Webhook:
   - Callback URL: https://το-link-σας.onrender.com/webhook
   - Verify Token: sn7_secret_token
