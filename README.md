# Python-Bulk-QR-Generator

This script generates QR codes in bulk using text and file names stored in a `.CSV` file, with the help of the **[api.qrserver.com](https://goqr.me/api/)** service.

---

## 📄 CSV File Format

The file `csv_qr.csv` must contain **two columns**:

1. **`qr_text`** → The text or URL to encode in the QR code.  
   *Tip:* Use [HTML URL encoding](https://www.w3schools.com/tags/ref_urlencode.asp) for special characters.

2. **`file_name`** → The name of the output image file (**without** the `.png` extension — it will be added automatically).

---

## ⚙ Requirements

- Python **3.6** installed on your system.

---

## 🖥 Usage (Linux Users)

1. Download both required files (`bulk_qr.py` and `csv_qr.csv`).
2. Place them in the **same directory**.
3. Fill up the `csv_qr.csv` file with your QR data.
4. Save the CSV file.
5. Right-click in the directory and select **"Open in Terminal"**.
6. Run the command:

   ```bash
   python3 bulk_qr.py
