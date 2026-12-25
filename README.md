# Kurumsal Parola Uretici

> Politikalara uygun kriptografik rastgele parola oluşturur.

A small Python web utility for the Enerji domain (module 0155). It serves a locally generated HTML interface using Python's built-in HTTP server and opens it in the default browser.

## Functionality

Politikalara uygun kriptografik rastgele parola oluşturur.

> **Source status:** The current Python source contains an indentation error inside `hesapla()`. Python will raise an `IndentationError` before the application starts. This README describes the intended function based on the implementation; the source has not been represented as runnable or tested.

## Requirements

- Python 3.9+
- Python standard library; no third-party packages are declared.

## Run

```bash
python Proje_0155_Enerji_Kurumsal_Parola_Uretici/app.py
```

The server binds to `127.0.0.1` on an available local port. Stop with `Ctrl+C`.

## Files

- `Proje_0155_Enerji_Kurumsal_Parola_Uretici/app.py` — Python application and embedded HTML/CSS interface.
- `LICENSE` — MIT license.

## Verification

This README documents the checked-in source. Runtime behavior and automated tests have not been independently verified.

## License

MIT — see [LICENSE](LICENSE).
