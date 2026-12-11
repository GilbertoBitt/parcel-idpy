# ID reader Python example: parcel pickup check

Releases a parcel only to the face that matches the order. This is the ID reader Python version, written in Python.

The collector scans their face at the counter and the match runs against the order photo.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Quick start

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

Fixes and questions are welcome. Open an issue if something breaks.
