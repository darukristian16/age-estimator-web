# Age Estimator web app

A webcam app that takes a photo, sends it to an age estimation API and shows the predicted age, with a downloadable image and a QR code to it.

Built during an internship in the AI DAG team at Telkom Indonesia (Kampus Merdeka, MSIB, 2024) and shown at the BigBox by Telkom booth at FORDIGI BUMN.

## Stack

Next.js 14, React 18, TypeScript, Tailwind CSS, NextUI, react-webcam.

## Running it

API keys, brand logos and licensed fonts are not included. You need your own access to the age estimation API and an Imgur client ID.

```bash
npm install
cp .env.example .env.local   # fill in the values
openssl req -x509 -newkey rsa:2048 -nodes -days 30 -subj /CN=localhost -keyout localhost-key.pem -out localhost.pem
npm run dev                  # https://localhost:3000
```
