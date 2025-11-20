git clone https://github.com/YOUR_USERNAME/latent-temple.git
cd latent-temple
pip install -r requirements.txt
python whisper_to_prompt/transcribe.py
python diffusion_backend/model.py --lora_weights ./lora_weights.pt
```
Then open the browser:
```bash
cd web && open index.html
```


Or deploy on Hugging Face:
```bash
cd hf_space && python app.py
```


## 📦 Requirements
- `openai-whisper`
- `diffusers`
- `peft`
- `gradio`
- `sounddevice`
- `torch`, `transformers`, etc## 💬 Example Prompts
- "a glowing cat portrait with psychic blue energy"
- "Spock surrounded by a green telepathic mist"
- "the dream I had where a raccoon was a priest"


## 🧙 Final Notes
This project is a ritual, not a product.
Proceed accordingly. Offer GPUs as tribute.


> It is done.
