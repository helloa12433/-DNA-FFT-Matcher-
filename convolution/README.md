# 🧬 DNA FFT Matcher  
### Ultra-Fast DNA Pattern Search with Mismatch Tolerance (Powered by FFT Convolution)

---

## 🚀 Overview
**DNA FFT Matcher** ek high-performance DNA sequence analyzer hai.  
It finds whether a **gene sequence (pattern)** exists inside a larger **DNA text**, even if the pattern has **mutations** or mismatches.

Traditional comparison O(n × m) hota hai — slow for millions of bases.  
Yeh project **Fast Fourier Transform (FFT)** use karta hai to reduce it to **O(n log n)**.

---

## ✨ Features
- ⚡ **Lightning-Fast Matching using FFT convolution**
- 💡 **Mismatch tolerance** (set how many mutations allowed)
- 🎨 **Heatmap visualization**  
  - Brighter = Stronger match  
- 🔍 **Detects:**  
  - Gene Presence  
  - Mutation Presence  
  - Virus Marker Likelihood  
  - Variant Similarity (%)  
- 🧪 **Works with extremely long sequences**  
  (Millions of characters)
- 🔧 **WASM-ready** (optional) for even faster FFT

---

## 📂 Project Structure

```
/src
 ├── App.jsx              # Main matcher logic + UI
 ├── fft.js               # FFT convolution implementation
 ├── utils.js             # Mismatch + similarity calculations
 ├── dna.css              # UI design + gradients + effects
 └── exampleData.js       # Example DNA sequences
```

---

## 🧠 How the FFT Algorithm Works (Explained Simply)

### ### 🟣 1. DNA ko 4 signals me convert karte hain
For each base (A, C, G, T), 4 separate binary arrays banate hain:

Example (Text):
```
A T G A C C T
```

Arrays:

- A → 1 0 0 1 0 0 0  
- T → 0 1 0 0 0 0 1  
- G → 0 0 1 0 0 0 0  
- C → 0 0 0 0 1 1 0  

Pattern ke liye bhi same.

---

### 🟣 2. Pattern array ko reverse karte hain
Because convolution = sliding dot product.

---

### 🟣 3. Har base ke liye FFT convolution run hota hai
```
match_A = FFT(text_A) × FFT(pattern_A)
match_C = ...
match_G = ...
match_T = ...
```

Phir unka inverse FFT lete hain.

Result me har index pe:
```
score = matches_of_A + matches_of_C + matches_of_G + matches_of_T
```

---

### 🟣 4. Score ko pattern length se compare → mismatches mil jate hain
```
mismatches = pattern_length - score
```

Allowed mismatches cross nahi kare → valid hit.

---

### 🟣 5. Heatmap generate hota hai
Strong match = brighter pink-blue  
Weak match = darker blue

---

## 🖥 Example Use Case

Paste:
```
ATGCTTAGGACCAGTTAGGACCTTAGGACTTAGGCTTAGGACCTTAGG
```

Pattern:
```
ATGACCT
```

Mismatch Allowed:
```
1
```

Output:
- Gene Present: **Yes**
- Mutation Present: **Yes**
- Variant Similarity: **High**
- Heatmap: pink/blue bars showing match strength

---

## 🧩 Installation

```
git clone https://github.com/your-username/dna-fft-matcher
cd dna-fft-matcher
npm install
npm run dev
```

---

## 🔥 Performance

| Algorithm | Complexity | Speed on 1M DNA bases |
|----------|------------|------------------------|
| Brute force | O(n × m) | ❌ Slow (minutes) |
| FFT Convolution | O(n log n) | ✅ < 0.5 sec |
| FFT + WASM | ⚡⚡ O(n log n) | 🟢 ~0.1 sec |

---

## 📜 License
MIT License

---

## 👨‍💻 Author
**Pankaj Kumar**  
Competitive Programmer | Web2 + Web3 Developer  
⭐ Codeforces | ⭐ CodeChef | MERN + Rust + Solidity

