# Image Steganography Tool (StegoApp)

A Python-based steganography tool that allows users to securely hide and retrieve secret messages within images using Least Significant Bit (LSB) encoding.

This project demonstrates practical applications of **data hiding techniques**, often used in cybersecurity for secure communication and information concealment.

---

##  Features

*  Encode secret messages inside PNG images
*  Decode hidden messages from images
*  Simple GUI built with Tkinter
*  Save encoded images locally
*  Fast and lightweight implementation

---

##  How It Works

This tool uses **LSB (Least Significant Bit) steganography**:

* Each pixel in an image contains color values (RGB)
* The least significant bits of these values are modified to store message data
* Changes are visually imperceptible to the human eye
* The encoded message can later be extracted from the modified image

---

##  Tech Stack

* Python
* Tkinter (GUI)
* Pillow (Image Processing)
* Stepic (Steganography Library)

---

##  Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/stego-app.git
cd stego-app
```

### 2. Install Dependencies

```bash
pip install pillow stepic
```

---

##  Usage

Run the application:

```bash
python main.py
```

### Encode a Message

1. Upload a PNG image
2. Enter your secret message
3. Click **Encode Message**
4. Save the new image

---

### Decode a Message

1. Upload an encoded image
2. Click **Decode Message**
3. The hidden message will be displayed

---

##  Project Structure

```
stego-app/
│
├── main.py
├── README.md
```

---

##  Limitations

* Supports only PNG images
* Message size depends on image resolution
* Not resistant to advanced steganalysis techniques

---

##  Security Note

This tool demonstrates **basic steganography concepts**.
It should not be considered secure against:

* forensic analysis
* compression attacks
* image transformations

For real-world secure communication, combine steganography with **encryption (e.g., AES)**.

---

##  Future Improvements

* AES encryption before embedding
* Drag-and-drop UI
* Support for JPG/BMP
* Password-protected encoding
* Steganalysis detection module

---

##  Author

**Avinash Dkumar**
CyberSecurity Learner

 [avinashdkumar27@gmail.com](mailto:avinashdkumar27@gmail.com)
 https://github.com/avinashdkumar27
 https://www.linkedin.com/in/avinash-dkumar

---

##  Contribution

Feel free to fork the project and improve it!

---

##  License

This project is open-source and available under the MIT License.
