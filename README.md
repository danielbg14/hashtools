# Hash Tools

These are tools for working with hashing (checking and encrypting). They are built in the programming language "Python" and it's vibe coded with ChatGPT!

---

## Features
- Check if a hash matches common algorithms (Base64, Hex, MD5, SHA-1, SHA-256, Bcrypt)
- Generate hashes for any string
- Simple command-line interface

### Installation

1. Clone the repository:
```bash
  git clone https://github.com/danielbg14/hashtools.git
```

2. Navigate to the project directory:
```bash
  cd hashtools
```

3. Install the required dependencies:
```bash
  pip install -r requirements.txt
```

4. Usage:
  Choose one of the following python files (```hash_check.py``` / ```hash_gen.py```)
```bash
  python3 hash_check.py
  ---
  python3 hash_gen.py
```

---

### Example of usage
1. Hash Checker:
```bash
  $ python3 hash_check.py
  Input the hash: ...

  Checking...
  
  The hash you input is: ...
  
  The hash is:
  Base64: No
  Hex: No
  MD5: No
  SHA-1: No
  SHA-256: No
  Bcrypt: No
  
  Notes:
  - ...
```
2. Hash Generator (Encryptor):
```bash
  $ python3 hash_gen.py
  Enter your string: Example
  
  Results:
  Algorithm: Base64     | Result: RXhhbXBsZQ==
  Algorithm: Hex        | Result: 4578616d706c65
  Algorithm: MD5        | Result: 0a52730597fb4ffa01fc117d9e71e3a9
  Algorithm: SHA-1      | Result: 0f01ed56a1e32a05e5ef96e4d779f34784af9a96
  Algorithm: SHA-256    | Result: d029f87e3d80f8fd9b1be67c7426b4cc1ff47b4a9d0a8461c826a59d8c5eb6cd
  Algorithm: BCrypt     | Result: $2b$12$a4/TCXejJDru5Os5y30GL.J.OtuAnUeEH0OPl95z2ck7Ue.hNrJRu
  Algorithm: ROT13      | Result: Rknzcyr
```

---

## License

This project is licensed under the MIT License — see the <a href="https://github.com/danielbg14/hashtools/blob/main/LICENSE">LICENSE</a> file for details.
