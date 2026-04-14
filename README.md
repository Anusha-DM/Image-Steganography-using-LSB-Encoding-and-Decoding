# Image-Steganography-using-LSB-Encoding-and-Decoding
🔐 Real-Time Audio Encryption in Image Using AES & LSB Steganography
🧾 Project Overview

This project focuses on secure communication by combining cryptography and steganography. It encrypts audio data using the AES (Advanced Encryption Standard) algorithm and then hides the encrypted audio inside an image using LSB (Least Significant Bit) steganography.

The system ensures that even if the data is intercepted, it remains both hidden and encrypted, providing dual-layer security.

⚙️ Key Features
🔒 AES Encryption for strong data security
🖼️ LSB Image Steganography to hide encrypted data
🎧 Supports audio input encryption and embedding
🔓 Secure extraction and decryption of hidden audio
⚡ Real-time processing capability
🧠 Working Principle
🔹 Encryption Phase
Audio file is taken as input
Audio data is encrypted using AES algorithm
Encryption key is generated and used securely
🔹 Embedding Phase
Encrypted audio data is embedded into an image
LSB technique modifies pixel values slightly to hide data
🔹 Extraction Phase
Hidden data is extracted from the image
Extracted data is decrypted using AES key
Original audio is reconstructed
🏗️ Technologies Used
Programming Language: C / Python (based on your implementation)
Cryptography: AES Algorithm
Steganography: LSB Technique
Image Processing
File Handling
🚀 How to Run
🔧 Step 1: Compile / Run
gcc main.c -o output
./output

▶️ Step 2: Provide Inputs
Input audio file
Cover image
Encryption key
📌 Output
Stego image (image with hidden audio)
Extracted audio (after decryption)
📂 Project Modules
encryption → AES encryption of audio
embedding → Hide encrypted data in image
extraction → Retrieve hidden data
decryption → Recover original audio
main → Controls overall flow
🔐 Security Advantages
Double protection:
Encryption (AES)
Hiding (Steganography)
Hard to detect hidden data
Resistant to unauthorized access
⚠️ Limitations
Image size limits amount of data stored
LSB method can be affected by image compression
Requires correct key for decryption
🔮 Future Enhancements
Use advanced steganography (DCT, DWT)
Add GUI interface
Support video steganography
Improve real-time performance
👩‍💻 Author

Anusha M
