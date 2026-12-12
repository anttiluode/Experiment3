# Experiment3 — Two embodied minds

Edit: Chat insta was taking shortcuts. Astra 6.3 is fixing them in Experiment4

![pic](twominds.png)

Two independent agent states share one frozen Qwen3-1.7B, DeiT and optional SDXL-Turbo. Each has its own private history, inbox, fatigue, position, visual input, executive vote and motor goal. They take turns computing in a shared persistent gallery.

## Run
Copy at least four photos into photos/ (or copy the photos folder from Experiment2).
```powershell
pip install -r requirements.txt
pip install diffusers accelerate safetensors
python3.13 live.py
```
Open http://127.0.0.1:7861. Use --no-paint for a lighter first test. Existing Hugging Face model cache is reused. Stop Experiment2 first or use --port 7862.

Each agent receives exact simulated distance and relative bearing, even outside its field of view. A colored avatar is rendered into its visual input. Visibility is a field-of-view approximation, not an occlusion test. Speech is separately generated and delivered only within eight world units. Private thoughts are not delivered. Approach is an explicit motor skill targeting 1.3 units separation; roam uses visual geometric goals. Paint and repaint alter the shared world. Controls can request actions independently for each agent. Manual actions override executive votes for that turn. Paintings persist; agent memories currently do not.

Real/shuffled/blind/zero modes are exploratory controls. Blind removes the visual thought injection, not spatial telemetry or motor vision. Zero stops movement and painting/speech, not private generation. Exact visual lookahead is used for both agents; the inherited learned predictor is calibrated but not used for movement. Speech and action votes may be biased by prompting; no claim of consciousness, learned social recognition, or validated cross-agent semantic transfer. The spatial sense is simulator telemetry, not inferred from pixels. No GPU end-to-end test has been performed.
