# File-Integrity-Checker-
A Python-based File Integrity Checker that uses SHA-256 hashing to detect unauthorized file modifications and verify file integrity. A beginner-friendly cybersecurity project demonstrating cryptographic hashing and file security.

import hashlib
import os

def calculate_hash(path):
    sha = hashlib.sha256()
    with open(path, "rb") as file:
        for chunk in iter(lambda: file.read(4096), b""):
            sha.update(chunk)
    return sha.hexdigest()

path = input("Enter file path: ")

if os.path.isfile(path):
    original = calculate_hash(path)
    print("Original SHA-256:", original)

    input("Modify the file, then press Enter to check: ")
    current = calculate_hash(path)

    if original == current:
        print("File is safe. No changes detected!")
    else:
        print("WARNING! File has been modified!")
else:
    print("File not found!")
    
