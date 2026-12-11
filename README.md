# Linux Flask example: telehealth patient check

Here is a Linux Flask project in Python that handles this case. Confirms the patient before a video visit starts.

Patient takes a selfie in the waiting room. The clinician sees pass or fail, not the image.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Setup

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

The engine docs are in the linked SDK repo. Start there if the output looks odd.
