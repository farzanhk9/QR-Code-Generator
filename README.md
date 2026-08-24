import qrcode

def generate_qr(data, filename="qrcode.png"):
    qr = qrcode.QRCode(
        version=1,
        box_size=10,
        border=50
    )

    qr.add_data(data)
    qr.make(fit=True)

    img = qr.make_image(fill_color="black", back_color="white")
    img.save(filename)

    print(f"QR Code saved as {filename}")

if __name__ == "__main__":
    text = input("Enter text or URL: ")
    filename = input("Output file name (default qrcode.png): ").strip()

    if not filename:
        filename = "qrcode.png"

    generate_qr(text, filename)
