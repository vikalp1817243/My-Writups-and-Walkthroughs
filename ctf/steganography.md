---
description: Practice of concealing information
---

# Steganography

### 1. Introduction

**Steganography** is the practice of concealing information within ordinary, non-secret data so that the existence of the hidden information is not immediately apparent.

For example, secret text can be embedded inside an image file so that the image appears completely normal when viewed. Specialized tools and techniques can then be used to detect and extract the concealed information.

Steganography can involve hiding information in:

* Image files
* Audio files
* Video files
* Text documents
* File metadata
* Unused or appended file data

#### Steganography vs Cryptography

| **Steganography**                          | **Cryptography**                         |
| ------------------------------------------ | ---------------------------------------- |
| Hides the existence of information.        | Hides the meaning of information.        |
| Makes data appear ordinary.                | Makes data unreadable without a key.     |
| Example: Hiding a message inside an image. | Example: Encrypting a message using AES. |

Both techniques can be combined: a message can first be encrypted and then hidden inside another file.



***

### 2. Steganography Investigation Workflow

When investigating a suspicious file in a CTF, avoid immediately running random steganography tools. Follow a systematic process.

#### Step 1: Identify the file type

```bash
file target
```

Determine the actual file format rather than trusting its extension.

A file named `image.jpg` might actually contain another file format or have a misleading extension.

#### Step 2: Inspect metadata

```bash
exiftool target
```

Look for:

* Unusual comments or descriptions.
* Software and editing history.
* Unexpected metadata fields.
* Suspicious timestamps.
* Embedded thumbnails or unusual metadata values.

#### Step 3: Search for readable strings

```bash
strings target | less
```

Look for:

* Flags.
* Passwords.
* URLs.
* File paths.
* Base64-like strings.
* Suspicious text.

#### Step 4: Inspect hexadecimal data

```bash
hexdump -C target | less
```

Alternatively:

```bash
xxd target | less
```

Look for:

* File signatures (magic bytes).
* Unexpected file headers.
* Embedded content.
* Data appended after the expected file ending.

#### Step 5: Search for embedded files

```bash
binwalk target
```

Extract detected content:

```bash
binwalk -e target
```

#### Step 6: Perform file carving

If embedded files are suspected:

```bash
foremost -i target -o outdir
```

Alternative:

```bash
scalpel target -o outdir
```

File carving attempts to recover files using recognizable file structures and signatures.

#### Step 7: Investigate image-specific techniques

For PNG and BMP files:

```bash
zsteg target.png
```

Alternatively, use Stegsolve to inspect individual color channels and bitplanes.

#### Step 8: Check Steghide containers

```bash
steghide info target.jpg
```

Extract hidden content:

```bash
steghide extract -sf target.jpg
```

#### Step 9: Test password-protected payloads

If a Steghide container requires a passphrase:

```bash
stegseek target.jpg wordlist.txt
```

Another option:

```bash
stegcracker target.jpg rockyou.txt
```

Use wordlists only when there is a legitimate reason to suspect a password-protected payload.

#### Step 10: Investigate audio files

Convert MP3 to WAV:

```bash
ffmpeg -i file.mp3 out.wav
```

Open the resulting audio in:

* Audacity
* Sonic Visualiser

Inspect spectrograms, unusual frequencies, repeated patterns and possible encoded signals.

***

### 3. Common Steganography Tools

| Tool               | Purpose                                 | Example                             |
| ------------------ | --------------------------------------- | ----------------------------------- |
| `file`             | Identify file formats                   | `file target`                       |
| `exiftool`         | Inspect metadata                        | `exiftool target.jpg`               |
| `strings`          | Extract readable strings                | `strings target`                    |
| `xxd`              | Hexadecimal inspection                  | `xxd target`                        |
| `hexdump`          | Inspect binary data                     | `hexdump -C target`                 |
| `binwalk`          | Detect embedded files                   | `binwalk -e target`                 |
| `foremost`         | Recover files through carving           | `foremost -i target -o outdir`      |
| `scalpel`          | File carving                            | `scalpel target -o outdir`          |
| `zsteg`            | Analyze PNG/BMP steganography           | `zsteg target.png`                  |
| `Stegsolve`        | Visual bitplane and channel analysis    | GUI                                 |
| `steghide`         | Embed/extract hidden data               | `steghide extract -sf target.jpg`   |
| `stegseek`         | Recover Steghide passphrases            | `stegseek target.jpg wordlist.txt`  |
| `stegcracker`      | Attempt password recovery               | `stegcracker image.jpg rockyou.txt` |
| `wavsteg`          | WAV audio steganography                 | `wavsteg -h`                        |
| `ffmpeg`           | Audio/video conversion                  | `ffmpeg -i input.mp3 output.wav`    |
| `Audacity`         | Audio waveform and spectrogram analysis | GUI                                 |
| `Sonic Visualiser` | Advanced audio visualization            | GUI                                 |

***

### 4. Steghide: Practical Example

Steghide is a tool used to hide data inside supported cover files, including JPEG, BMP, WAV and AU formats.

#### Step 1: Prepare the secret file

Create a ZIP archive:

```bash
zip -r secret.zip secret_folder
```

#### Step 2: Embed the secret file

```bash
steghide embed -cf cover.jpg -ef secret.zip -sf cover_stego.jpg
```

Parameters:

| **Parameter** | **Meaning**       |
| ------------- | ----------------- |
| `embed`       | Embed hidden data |
| `-cf`         | Cover file        |
| `-ef`         | File to embed     |
| `-sf`         | Output stego file |

You will be prompted to enter a passphrase.

#### Step 3: Inspect the resulting file

```bash
steghide info cover_stego.jpg
```

#### Step 4: Extract the hidden content

```bash
steghide extract -sf cover_stego.jpg
```

Enter the correct passphrase when prompted.

The extracted file should be `secret.zip`, which can then be opened normally.

**Important:** Steghide is not a universal steganography detector. A negative result does not prove that a file contains no hidden information.

***

### 5. Audio Steganography

Audio files can conceal information using different techniques, including:

* Least Significant Bit (LSB) encoding.
* Frequency manipulation.
* Spectrogram-based encoding.
* Phase manipulation.
* Unusual patterns in the waveform.
* Appended binary data.

#### Step 1: Convert the audio

```bash
ffmpeg -i file.mp3 out.wav
```

WAV is useful for analysis because it can preserve uncompressed audio samples.

#### Step 2: Inspect the spectrogram

Open the file using Audacity or Sonic Visualiser.

A spectrogram represents audio frequencies over time.

Look for:

* Text or recognizable shapes.
* Unusual frequency patterns.
* Repeated signals.
* Suspicious high-frequency content.

#### Step 3: Examine waveform and phase

Inspect the waveform for unusual repeated patterns or unexpected silence.

#### Step 4: Investigate LSB encoding

For WAV files, one available tool is `wavsteg`.

Check its supported arguments:

```bash
wavsteg -h
```

Typical extraction and embedding workflows depend on the installed version of the tool.

#### Step 5: Check for appended data

```bash
hexdump -C out.wav | less
```

Investigate unexpected data beyond the expected file structure.

***

### 6. File Signatures (Magic Bytes)

Magic bytes are specific byte sequences used to identify file formats.

They are useful when:

* File extensions are misleading.
* Files contain embedded objects.
* A file has been modified or corrupted.
* You suspect appended or concatenated data.

| File Format | Hex Signature          | ASCII  |
| ----------- | ---------------------- | ------ |
| ZIP         | `50 4B 03 04`          | `PK..` |
| PNG         | `89 50 4E 47`          | —      |
| PDF         | `25 50 44 46`          | `%PDF` |
| JPEG        | `FF D8 FF`             | —      |
| GIF         | `47 49 46 38`          | `GIF8` |
| BMP         | `42 4D`                | `BM`   |
| RAR         | `52 61 72 21 1A 07 00` | `Rar!` |
| 7z          | `37 7A BC AF 27 1C`    | —      |
| EXE (PE)    | `4D 5A`                | `MZ`   |
| WAV         | `52 49 46 46`          | `RIFF` |
| MP3 (ID3)   | `49 44 33`             | `ID3`  |

**Note:** These are common signatures, not universal identifiers for every valid file. For example, not every MP3 begins with an ID3 tag.

***

### 7. Common CTF Investigation Scenarios

| Observation                                         | Possible Investigation     |
| --------------------------------------------------- | -------------------------- |
| Image looks normal but contains suspicious metadata | `exiftool`                 |
| File extension does not match actual format         | `file`, `xxd`              |
| Readable strings appear inside a binary file        | `strings`                  |
| ZIP or PDF signature appears inside another file    | `binwalk`, `foremost`      |
| PNG contains suspicious hidden bit patterns         | `zsteg`, Stegsolve         |
| JPEG might contain a Steghide payload               | `steghide`, `stegseek`     |
| Audio contains unusual frequency patterns           | Audacity, Sonic Visualiser |
| File size is unexpectedly large                     | `binwalk`, `hexdump`       |
| Suspicious content appears after the expected EOF   | Hex editor, `binwalk`      |
| Image might have been modified from an original     | Reverse-image search       |

#### Reverse Image Search

Sometimes the challenge provides a modified version of an existing image.

Compare it against potential originals using:

* Google Lens
* Google Images
* Yandex Images

An original image can help identify differences in metadata, dimensions, compression, or pixel content.

***

### 8. Additional Password Recovery Example

A Python 2-based brute-force script may appear in older CTF writeups:

```bash
python2 steg_brute.py -b -d /path/rockyou.txt -f image.jpg
```

This is a legacy example. Python 2 is end-of-life, and the script must be compatible with the installed environment.

Prefer maintained tools such as Stegseek where applicable.

***

### 9. Practical Command Cheat Sheet

```bash
# Identify file type
file target

# Inspect metadata
exiftool target

# Extract readable strings
strings target | less

# Hexadecimal inspection
hexdump -C target | less
xxd target | less

# Find and extract embedded files
binwalk target
binwalk -e target

# File carving
foremost -i target -o outdir

# PNG/BMP steganography
zsteg target.png

# Steghide inspection and extraction
steghide info target.jpg
steghide extract -sf target.jpg

# Steghide password recovery
stegseek target.jpg wordlist.txt

# Convert audio
ffmpeg -i input.mp3 output.wav

# WAV steganography help
wavsteg -h
```

***

### 10. Key Takeaways

1. Never trust a file extension; identify the actual file format first.
2. Always inspect metadata before attempting complex extraction.
3. Use `strings`, `xxd` and `hexdump` to investigate suspicious binary content.
4. Use `binwalk` and file carving when embedded files are suspected.
5. Use `zsteg` and Stegsolve for image bitplane investigation.
6. Use Steghide and Stegseek for supported password-protected containers.
7. Use spectrogram analysis for suspicious audio files.
8. A failed tool result does not mean that the file contains no hidden information.
9. Maintain a copy of the original evidence and perform analysis on a duplicate.

**Core principle:** Steganography investigation is not about running every available tool. It is about identifying anomalies, forming hypotheses, and selecting the appropriate tool to test them.
