# Shift start check (ID reader Python)

Makes sure the right worker starts a shift on a shared device. I put this together in Python for ID reader Python.

Worker captures at the tablet, match runs against the roster photo, and the shift starts.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Setup

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

I tested this on a couple of devices only. Your results may differ.
