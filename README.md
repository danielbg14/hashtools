# Hash Tools

A set of tools for working with hashes: checking and generating them. Built in **Python** with a little help from ChatGPT!

---

## Features

* Detect if a hash matches common formats: Base64, Hex, MD5, SHA-1, SHA-256, Bcrypt
* Generate hashes from any string
* Command-line interface

---

## Installation

1. Clone the repository:

```bash
git clone https://github.com/danielbg14/hashtools.git
```

2. Navigate into the project directory:

```bash
cd hashtools
```

3. Install required dependencies:

```bash
pip install -r requirements.txt
```

---

## Usage

### 1️⃣ Hash Checker

Run the script to check the type of a hash:

```bash
python3 hash_check.py
```

**Example interaction:**

```
Input the hash: 5f4dcc3b5aa765d61d8327deb882cf99

Checking...

The hash you input is: One-way (format-match)

The hash is:
Base64: No
Hex: No
MD5: Yes
SHA-1: No
SHA-256: No
Bcrypt: No

Notes:
- Detected a common one-way hash format. This script does NOT attempt to crack hashes.
```

### 2️⃣ Hash Generator

Run the script to generate hashes/encodings from a string:

```bash
python3 hash_gen.py
```

**Example interaction:**

```
Enter your string: Example

Results:
Algorithm: Base64     | Result: RXhhbXBsZQ==
Algorithm: Hex        | Result: 4578616d706c65
Algorithm: MD5        | Result: 1a79a4d60de6718e8e5b326e338ae533
Algorithm: SHA-1      | Result: 847310e7e48e81b1cf61e69d16d9d42c823f40b7
Algorithm: SHA-256    | Result: 50d8582aabf88f3be39f3b9b9b0e1f27312e4ff2d9324d4c6d6f6dfd6c8e1b6e
Algorithm: Bcrypt     | Result: $2b$12$... (varies each run)
Algorithm: ROT13      | Result: Rknzcyr
```

> ⚠️ Note: Bcrypt hashes include a random salt, so the result will change every time.

---

## License

This project is licensed under the MIT License — see the [LICENSE](https://github.com/danielbg14/hashtools/blob/main/LICENSE) file for details.
