# 🚩 CTF Challenge Platform

A full-stack **Capture The Flag** competition platform built for a college-wide cybersecurity event organized by the **Computer Society of India, DMCE**. Teams compete by solving challenges across steganography, cryptography, web exploitation, and logic puzzles — submitting flags through a live platform.

---

## 🎯 What is CTF?

CTF (Capture The Flag) is a cybersecurity competition where participants solve puzzles to find hidden "flags" — special strings like `csi-ctf{flag_here}`. This platform hosted 9 such challenges across different categories for college teams.


## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| Framework | Express.js |
| Frontend | React.js |
| Database | MongoDB + Mongoose |
| Auth | bcrypt |
| Encryption | CryptoJS (AES, CFB mode) |
| Routing | React Router DOM |

## ⚙️ Setup & Run

### Prerequisites
- Node.js v14+
- MongoDB (local or Atlas)

### Installation

```bash
git clone https://github.com/YOUR_USERNAME/ctf-challenges.git
cd ctf-challenges
npm install
cd client && npm install && npm run build && cd ..
cp .env.example .env   # add your MongoDB URI
node app.js
```