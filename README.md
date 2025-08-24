# app.py — Paje Real 24/7 (Twilio Sandbox + Hugging Face)
import os, requests
from flask import Flask, request, Response

HF_TOKEN = os.getenv("HF_TOKEN")  # pon tu token de Hugging Face en los "Secrets"
MODEL = "TinyLlama/TinyLlama-1.1B-Chat-v1.0"  # rápido y gratis
PERSONA = ("Eres un paje real de los Reyes Magos. Responde con ilusión, ternura y fantasía, "
           "en 2-4 frases, español de España y algún emoji navideño. Sé amable y no prometas imposibles.")

app = Flask(__name__)

def responder_ia(texto):
    headers = {"Authorization": f"Bearer {HF_TOKEN}"}
    prompt = f"{PERSONA}\nNiño: {texto}\nPaje:"
    payload = {"inputs": prompt, "parameters": {"max_new_tokens": 120, "temperature": 0.9, "return_full_text": False}}
    try:
        r = requests.post(f"https://api-inference.huggingface.co/models/{MODEL}", headers=headers, json=payload, timeout=60)
        data = r.json()
        if isinstance(data, list) and data and "generated_text" in data[0]:
            return data[0]["generated_text"].strip()
    except Exception:
        pass
    return "🎁 ¡Recibido! Los Reyes ya han tomado nota con mucha ilusión. ¡Sigue portándote bien! ✨"

@app.route("/whatsapp", methods=["POST"])
def whatsapp():
    texto_usuario = request.form.get("Body", "")
    # Respuesta creativa del Paje
    respuesta = responder_ia(texto_usuario)
    # Respondemos a Twilio con TwiML (XML) y Twilio lo envía a WhatsApp
    twiml = f'<?xml version="1.0" encoding="UTF-8"?><Response><Message>{respuesta}</Message></Response>'
    return Response(twiml, mimetype="text/xml")

@app.route("/")
def ok():
    return "Paje Real listo ✨"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8080)
