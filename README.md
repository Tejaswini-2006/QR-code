# Custom QR Code Generator

> **Python CLI Utility (`qr code.py`)**
> Generates customizable high-error-correction PNG QR codes from any text or URL using `qrcode` and `Pillow`.

---

## 1. Project Overview & Implemented Features

Verified directly against `qr code.py`:

- **Text / URL Input:** Prompts interactively via `input("Enter text or website URL: ")`.
- **Configurable `create_qr()` Function:**
  - `data` — text or URL to encode (`fit=True` auto-scales QR version).
  - `fill_color` (default `"black"`, script call uses `"blue"`) and `back_color` (`"white"`).
  - `box_size` (default `10` px per module) and `border` (default `4`, script call uses `5`).
  - `filename` (default `"my_qr.png"`, script call saves `"custom_qr.png"`).
- **High Error Correction:** Uses `qrcode.constants.ERROR_CORRECT_H` (~30% error recovery).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    User["User Input (CLI)"] --> Script["qr code.py\ncreate_qr()"]
    Script --> QR["qrcode.QRCode\n(ERROR_CORRECT_H, fit=True)"]
    QR --> PIL["Pillow Image Export"]
    PIL --> File["custom_qr.png"]
```

### Technology Stack

- **Language:** Python 3
- **Libraries:** `qrcode[pil]`, `Pillow` (`PIL.Image`)

---

## 3. Project Structure

```text
QR-code/
├── README.md      # Project documentation
└── qr code.py     # Interactive QR code generator script
```

---

## 4. Installation & Usage

```bash
# 1. Clone the repository
git clone https://github.com/Tejaswini-2006/QR-code.git
cd QR-code

# 2. Install dependencies
pip install "qrcode[pil]" pillow

# 3. Run the script (note the space in the filename)
python "qr code.py"
```

Example:
```text
Enter text or website URL: https://example.com
✅ QR code saved as custom_qr.png
```

---

## 5. Security, Feasibility & Scalability

- **Security:** Local offline script with no network calls, secrets, or backend. Validate/sanitize `filename` if accepting user-supplied output paths to avoid overwriting unintended files (path traversal).
- **Feasibility & Scalability:** Instant local CLI execution. For batch or web generation, wrap `create_qr()` with `argparse` flags or a lightweight FastAPI/Flask endpoint returning in-memory PNG bytes.

---

## 6. Future Scope

- Rename `qr code.py` to `qr_code.py` and wrap top-level execution inside `if __name__ == "__main__":`.
- Add CLI flags (`argparse`) for `--text`, `--fill`, `--back`, `--size`, `--border`, and `--output`.
- Add `requirements.txt`, `.gitignore`, and unit tests.
- Guard against empty input strings and ensure strong foreground/background contrast.

---

## 7. Contributing

1. Fork the repository and create a branch (`git checkout -b feature/your-feature`).
2. Test generating and scanning outputs with a mobile QR reader.
3. Open a pull request describing your changes.

---

## 8. Repository & License

- **Repository:** https://github.com/Tejaswini-2006/QR-code
- **License:** No `LICENSE` file is currently present in the repository.
