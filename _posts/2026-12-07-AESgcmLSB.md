---
title: AES-GCM encryption implementation on the LSB Steganography
---

Our previous implementation of LSB steganography had several flaws, one of which was that the message was not encrypted. Anyone who could decode our LSB algorithm could see the message. There was no second layer of defense. 

Today, we are going to add that second layer by implementing AES-GCM as the cipher and also use Argon2 as a password-based KDF (Key Derivation Function). Argon2id converts a user-provided password into a fixed-length 256-bit encryption key suitable for AES-256-GCM.

We're using Argon2id as an intermediate step because, although AES-GCM encrypts the message, the security of that encryption ultimately depends on the strength of its key. Since users may choose passwords with relatively low entropy, an attacker could attempt to guess the password and derive the encryption key, which makes it vulnerable to attacks like brute-forcing and dictionary attacks. Argon2id makes these guessing attempts more expensive through its memory and computational requirements. To implement these algorithms I am going to be using the crates `aes-gcm` and `argon2`.

If you want to implement it alongside, here is the `Cargo.toml`:
```toml
[package]
name = "lsb"
version = "0.1.0"
edition = "2024"

[dependencies]
aes-gcm = { version = "0.11.1", features = ["getrandom"] }
argon2 = "0.6.0"
image = "0.25.10"

```
# Encoder

## 1) Define encoder's function signature
```rust
use aes_gcm::{
    Aes256Gcm, Nonce,
    aead::{Aead, KeyInit, common::getrandom},
};
use argon2::Argon2;
use image::DynamicImage;
use std::error::Error;
use std::io;
use std::path::{Path, PathBuf};

pub fn encode(
    image: DynamicImage,
    input: &Path,
    mut output: PathBuf,
) -> Result<(), Box<dyn Error>> {
	output.set_extension("png");
}
```

Here, `image` is a `DynamicImage` of the image we want to encode, `input` is a `Path` to the file containing the message we want to encode and `output` is a `PathBuf` to the file where the encoded image will be stored.
The output is also set to always be in "PNG format". So if a user inputs "encoded.jpeg" or just "encoded", the output will still be "encoded.png"
## 2) Get the width, height and raw bytes of the image
```rust
    let (width, height) = (image.width(), image.height());
    let mut raw = image.to_rgb8().into_raw();
```
LSB requires us to work with the raw bytes and we will also need the width and height of the image to later save the image.
## 3) Get the message and password
```rust
    let message = std::fs::read(input)?;
    
    let mut password_input = String::new();
    println!("Input password:");
    io::stdin().read_line(&mut password_input)?;
    let password = password_input.trim().as_bytes();
```
We get the message from `input` file and then prompt the user to put in a password. We then remove the leading and trailing whitespace of the password and save it as bytes.
## 4) Generate salt
```rust
    let mut salt = [0u8; 16];
    getrandom::fill(&mut salt)?;
```
Argon2 requires a salt to produce unique hashes. `getrandom::fill` uses the operating system's cryptographically secure random number generator. We use 16 bytes because it is the recommended practical choice that provides more than enough protection against salt collisions. 

Since the salt is randomly generated during encryption, we will be storing it alongside the encrypted payload. This allows the decoder to retrieve the same salt and derive the correct encryption key during decryption.
## 5) Generate Argon2 key
```rust
    let mut key = [0u8; 32];
    Argon2::default().hash_password_into(password, &salt, &mut key)?;
```
Now, we generate a 32 bytes encryption key using `argon2` crate's `Argon2::hash_password_into()` function, user's password and the randomly generated salt.

`Argon2::default()` initializes an Argon2 instance using the crate's default configuration, including its default algorithm variant (Argon2id), memory cost, time cost, and parallelism settings.

We generate 32 bytes because AES-256 requires a 256-bit (32 bytes) encryption key.

AES also supports other key sizes. Specifically, it supports three key sizes: AES-128 (**128-bits**), AES-192 (**192-bits**) and AES-256 (**256-bits**). We chose AES-256 because it provides the largest security margin.
## 6) Define the cipher context
```rust
    let cipher = Aes256Gcm::new_from_slice(&key)?;
```
AES by itself only defines how to encrypt and decrypt individual blocks. It doesn't define how to securely encrypt messages of arbitrary length. For that, we need a mode of operation.
Some examples include:
- ECB
- CBC
- CTR
- GCM

AES-GCM is one of those modes of operation.
It combines two things:
1. **Encryption:** Uses AES in counter mode (CTR) to encrypt the plaintext.
2. **Authentication:** Uses GHASH to generate an authentication tag that detects modifications to the cipher text.
   
This means AES-GCM provides two security properties:
- **Confidentiality:** Nobody without the key can read your message.
- **Integrity and authenticity:** Modifications to the encrypted message are detected during decryption.
  
That second property is particularly important.
If someone extracts your hidden payload from the image and modifies a few bits:
- **AES-CTR:** Decryption proceeds, potentially producing corrupted plaintext without reporting tampering.
- **AES-GCM:** Authentication fails, and decryption rejects the payload.

Here, we define `cipher` as the AES-256-GCM cipher using the 32-byte encryption key derived from Argon2. The `new_from_slice()` method takes the key as a byte slice and constructs a cipher instance that we can use to encrypt and authenticate our message.
## 7) Generate nonce
```rust
    let mut nonce_bytes = [0u8; 12];
    getrandom::fill(&mut nonce_bytes)?;
    let nonce = Nonce::try_from(nonce_bytes.as_slice())?;
```
Nonce stands for **Number Used Once**. AES-GCM requires a nonce for every encryption operation. A nonce ensures that encrypting the same message with the same key produces different cipher texts.

***Warning**: Reusing a nonce with the same key badly breaks AES-GCM:
it can reveal how the two plain texts relate to each other and allow an attacker to forge authentication tags. In our program, every encryption generates a fresh random salt (and therefore a different key) as well as a fresh random nonce, so this isn't a practical concern here.*

AES-GCM supports different nonce lengths, but **96 bits (12 bytes) is the recommended standard size**.

`Nonce::try_from()` converts the generated nonce bytes into the nonce type expected by AES-GCM.

We are going to store the raw nonce bytes inside our payload too because AES-256-GCM requires the same nonce during decryption that was used during encryption.
## 8) Encrypt the message
```rust
    let encrypted = cipher.encrypt(&nonce, message.as_ref())?;
```
Now, we take the cipher instance, generated nonce and the message to perform encryption.
## 9) Define payload
```rust
    let mut payload = (encrypted.len() as u32).to_be_bytes().to_vec();
    payload.extend_from_slice(&salt);
    payload.extend_from_slice(&nonce_bytes);
    payload.extend_from_slice(&encrypted);
```
Now, we define the payload (the things we are going to encode inside our image).

First, we store the length of the encrypted data as an unsigned 32-bit integer and convert it into a 4-byte array using big-endian byte order. This means the integer is represented by four bytes, with the most significant byte stored first.

Next, we append the salt and nonce, followed by the encrypted message. The encrypted data also includes the 16-byte authentication tag generated by AES-GCM.

The final payload is structured as follows:

`[4-byte length][16-byte salt][12-byte nonce][ciphertext + 16-byte authentication tag]`

This structure allows the decoder to determine how many encrypted bytes to extract and retrieve the salt and nonce needed for key derivation and decryption.
## 10) Handle edge case: payload too large
```rust
    if raw.len() < payload.len() * 8 {
        return Err("Message is too big".into());
    }
```
Before embedding the payload into the image, we check whether the image has enough capacity to store it. Since our LSB implementation uses one bit from each byte in the raw RGB image buffer, we multiply the payload length by 8 to calculate how many image bytes are required. If the raw image buffer is smaller than this requirement, the image cannot hold the entire payload, so we return an error instead of attempting to write beyond the buffer's bounds.
## 11) Perform LSB steganography
```rust
    let mut i = 0;
    for byte in payload.iter() {
        for bit in 0..8 {
            let msg_bit = (byte >> (7 - bit)) & 1;
            // clear the least significant bit, then set it to the message bit
            raw[i] = (raw[i] & !1) | msg_bit;
            i += 1;
        }
    }
```
The LSB logic is the same. We iterate through each byte of the payload and then through each of its 8 bits, extracting the bits from most significant to least significant using `(byte >> (7 - bit)) & 1`. For each bit, we clear the least significant bit of the corresponding image byte using `raw[i] & !1`, then replace it with the extracted message bit using the bitwise OR operator. We increment `i` to move to the next image byte. By modifying only the least significant bit of each image channel value, we can store the payload while making minimal changes to the original image's appearance.
## 12) Save image
```rust
    image::save_buffer(output, &raw, width, height, image::ColorType::Rgb8)?;
    Ok(())
```
For the final step, we save the modified image containing our hidden, encrypted payload to the specified output path. The `save_buffer()` function takes the output path, the modified raw pixel buffer, the image's width and height, and its color type (`Rgb8`, meaning each pixel contains three 8-bit color channels: red, green, and blue).
# Decoder
## 1) Define decoder's function signature
```rust
use aes_gcm::{
    Aes256Gcm, Nonce,
    aead::{Aead, KeyInit},
};
use argon2::Argon2;
use image::DynamicImage;
use std::error::Error;
use std::io;

pub fn decode(image: DynamicImage) -> Result<Vec<u8>, Box<dyn Error>> {}
```
Here, `image` is a `DynamicImage` representing the encoded image. The function returns a `Result` containing the decrypted message as a `Vec<u8>` if decoding succeeds, or an error if something goes wrong. We use `Vec<u8>` rather than `String` so that the decoder can also support arbitrary binary data, not just text.
## 2) Get the raw bytes and the password
```rust
	let raw = image.to_rgb8().into_raw();
    if raw.len() < 256 {
        return Err("Image is too small to contain a hidden message".into());
    }	
    println!("Input the password:");
    let mut user_password_input = String::new();
    io::stdin().read_line(&mut user_password_input)?;
    let user_input = user_password_input.trim().as_bytes();
```
Here, we get the raw bytes of the altered image and return an error if there are fewer than 256. We then prompt the user for their password and read a line of input from standard input. We then use `trim()` to remove leading and trailing whitespace, including the newline character, and convert the resulting string into bytes because Argon2 expects its password input as a byte slice.
## 3) Decode the length of encrypted message
```rust
    let mut length_bytes = [0u8; 4];
    for (chunk_idx, chunk) in raw[..32].as_chunks::<8>().0.iter().enumerate() {
        let mut byte = 0u8;
        for (bit_idx, &value) in chunk.iter().enumerate() {
            byte |= (value & 1) << (7 - bit_idx);
        }
        length_bytes[chunk_idx] = byte;
    }
    let length = u32::from_be_bytes(length_bytes) as usize;
```
During encoding, we stored the encrypted message's length in the first four bytes of the payload. Here, we extract the least significant bit (LSB) from each image channel byte and reconstruct those four bytes. We process eight channel bytes at a time to recover each original byte, preserving the MSB-first bit order used during encoding. Finally, `u32::from_be_bytes()` converts the recovered bytes from big-endian format into an integer representing the encrypted message's length.

## 4) Handle out-of-bounds index edge case
```rust
    if length > (raw.len() - 256) / 8 {
        return Err("Image is truncated or contains no hidden message".into());
    }
```
Before extracting the remaining payload, we check whether the image is large enough to contain it. The first 256 channel bytes hold the length, salt, and nonce, so `(raw.len() - 256) / 8` is the maximum number of encrypted bytes that can follow them. If the decoded length is larger than that, we return an error instead of attempting to access an invalid index. Because we compare by subtracting and dividing rather than multiplying the untrusted length, the check cannot overflow. The subtraction is also safe, since we have already verified that `raw.len()` is at least 256.
## 5) Decode salt
```rust
    let mut decoded_salt = [0u8; 16];
    for (chunk_idx, chunk) in raw[32..160].as_chunks::<8>().0.iter().enumerate() {
        let mut byte = 0u8;
        for (bit_idx, &value) in chunk.iter().enumerate() {
            byte |= (value & 1) << (7 - bit_idx);
        }
        decoded_salt[chunk_idx] = byte;
    }
```
Next, we extract the 16-byte salt that was stored immediately after the four-byte length header. Since each byte is encoded using eight image channel bytes, the salt occupies the next 128 channel bytes (positions 32 through 159). We extract the LSB from each channel byte and reconstruct the original salt, which will be used by Argon2 to derive the encryption key.
## 6) Derive Argon2 key
```rust
    let mut decoding_key = [0u8; 32];
    Argon2::default().hash_password_into(user_input, &decoded_salt, &mut decoding_key)?;
```
Here, we derive the 256-bit encryption key again using the password provided by the user and the salt extracted from the image. Because Argon2 uses the same password, salt, and configuration as during encoding, it should produce the same key. This allows us to decrypt the encrypted message without having to store the encryption key inside the image.
## 7) Define the decipher context
```rust
    let decipher = Aes256Gcm::new_from_slice(&decoding_key)?;
```
In this step, we initialize an AES-256-GCM cipher instance using the key derived by Argon2. This creates the decipher context that we will use to decrypt and authenticate the encrypted message.
## 8) Decode nonce
```rust
    let mut decoded_nonce_bytes = [0u8; 12];
    for (chunk_idx, chunk) in raw[160..256].as_chunks::<8>().0.iter().enumerate() {
        let mut byte = 0u8;
        for (bit_idx, &value) in chunk.iter().enumerate() {
            byte |= (value & 1) << (7 - bit_idx);
        }
        decoded_nonce_bytes[chunk_idx] = byte;
    }
    let decoded_nonce = Nonce::try_from(decoded_nonce_bytes.as_slice())?;
```
Next, we extract the 12-byte nonce stored after the salt. It occupies 96 image channel bytes (positions 160 through 255). We reconstruct the original nonce by extracting the LSB from each channel byte, following the same MSB-first order used during encoding. Finally, `Nonce::try_from()` converts the recovered bytes into the nonce type expected by AES-GCM.
## 9) Decode encrypted message
```rust
    let mut encrypted_bytes: Vec<u8> = Vec::with_capacity(length);
    for chunk in raw[256..(256 + length * 8)].as_chunks::<8>().0 {
        let mut byte = 0u8;
        for (bit_idx, &value) in chunk.iter().enumerate() {
            byte |= (value & 1) << (7 - bit_idx);
        }
        encrypted_bytes.push(byte);
    }
```
Now that we have recovered the length, salt, and nonce, we can extract the encrypted message itself. Starting at channel byte 256, we read eight channel bytes at a time and reconstruct each encrypted byte from their LSBs. We store the recovered bytes in a `Vec<u8>`, allocating enough capacity beforehand based on the encrypted message length. This gives us the complete cipher text, including the AES-GCM authentication tag appended during encryption.
## 10) Decrypt encrypted message
```rust
    let decrypted = decipher
        .decrypt(&decoded_nonce, encrypted_bytes.as_ref())
        .map_err(|_| "Decryption failed: incorrect password or corrupted payload")?;
    Ok(decrypted)
```
Finally, we decrypt and authenticate the extracted cipher text using the AES-256-GCM decipher instance and the recovered nonce. AES-GCM also verifies the authentication tag to ensure that the cipher text has not been modified and that the correct key was supplied. If authentication fails, the operation returns an error indicating that the password may be incorrect or the payload may have been corrupted. If authentication succeeds, `decrypt()` returns the original plaintext as a `Vec<u8>`, which we return to the caller.

# Testing the code
## The message we are going to encode
message.txt:
```txt
Hello. You are reading the embedded message.
```
## The image where we will encode
 ![Saturn.png]({{ '/assets/image/AESgcmLSB/Saturn.png' | relative_url }})
 
## Implementation
main.rs:
```rust
use image::ImageReader;
use std::{
    error::Error,
    path::{Path, PathBuf},
};
mod decoder;
mod encoder;
fn main() -> Result<(), Box<dyn Error>> {
    //  encoding part
    let image = ImageReader::open("Saturn.png")?.decode()?;
    let input = Path::new("message.txt");
    let output = PathBuf::from("out");
    encoder::encode(image, input, output)?;

    // decoding part
    let altered = ImageReader::open("out.png")?.decode()?;
    let message_bytes = decoder::decode(altered)?;
    let message = String::from_utf8(message_bytes)?;
    println!("Message:");
    println!("{}", message);
    Ok(())
}
```
The encoder will output the altered image as `out.png`.
## Result:
```txt
❯ cargo run
   Compiling lsb v0.1.0
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 2.14s
     Running `target/debug/lsb`
Input password:
pass
Input the password:
pass
Message:
Hello. You are reading the embedded message.
```
This is the resulting image, out.png:

![out.png]({{ '/assets/image/AESgcmLSB/out.png' | relative_url }})

As you see, the implementation is working perfectly. The difference in image is imperceptible and we recover the original message. We can also verify if the encoder and the decoder work independently by running them separately.

main.rs:
First, we run the encoder to generate the encoded image, commenting out the decoder.
```rust
use image::ImageReader;
use std::{
    error::Error,
    path::{Path, PathBuf},
};
mod decoder;
mod encoder;
fn main() -> Result<(), Box<dyn Error>> {
    //  encoding part
    let image = ImageReader::open("Saturn.png")?.decode()?;
    let input = Path::new("message.txt");
    let output = PathBuf::from("out");
    encoder::encode(image, input, output)?;

    // // decoding part
    // let altered = ImageReader::open("out.png")?.decode()?;
    // let message_bytes = decoder::decode(altered)?;
    // let message = String::from_utf8(message_bytes)?;
    // println!("Message:");
    // println!("{}", message);
    Ok(())
}
```

(ignore the warning, it is just unused code warning)
```txt
❯ cargo run
   Compiling lsb v0.1.0
warning: function `decode` is never used
  --> src/decoder.rs:10:8
   |
10 | pub fn decode(image: DynamicImage) -> Result<Vec<u8>, Box<dyn Error>> {
   |        ^^^^^^
   |
   = note: `#[warn(dead_code)]` (part of `#[warn(unused)]`) on by default

warning: `lsb` (bin "lsb") generated 1 warning
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 1.96s
     Running `target/debug/lsb`
Input password:
pass
⏱  Command took: 5.483s
```

main.rs:
Then we run the decoder, commenting out the encoder.
```rust
use image::ImageReader;
use std::{
    error::Error,
    path::{Path, PathBuf},
};
mod decoder;
mod encoder;
fn main() -> Result<(), Box<dyn Error>> {
    // //  encoding part
    // let image = ImageReader::open("Saturn.png")?.decode()?;
    // let input = Path::new("message.txt");
    // let output = PathBuf::from("out");
    // encoder::encode(image, input, output)?;

    // decoding part
    let altered = ImageReader::open("out.png")?.decode()?;
    let message_bytes = decoder::decode(altered)?;
    let message = String::from_utf8(message_bytes)?;
    println!("Message:");
    println!("{}", message);
    Ok(())
}
```

(ignore the warnings, they are just unused code warnings)
```txt
❯ cargo run
   Compiling lsb v0.1.0
warning: unused imports: `PathBuf` and `Path`
 --> src/main.rs:4:12
  |
4 |     path::{Path, PathBuf},
  |            ^^^^  ^^^^^^^
  |
  = note: `#[warn(unused_imports)]` (part of `#[warn(unused)]`) on by default

warning: function `encode` is never used
  --> src/encoder.rs:11:8
   |
11 | pub fn encode(
   |        ^^^^^^
   |
   = note: `#[warn(dead_code)]` (part of `#[warn(unused)]`) on by default

warning: `lsb` (bin "lsb") generated 2 warnings (run `cargo fix --bin "lsb" -p lsb` to apply 1 suggestion)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 1.17s
     Running `target/debug/lsb`
Input the password:
pass
Message:
Hello. You are reading the embedded message.
```

As you see, the decoder successfully extracts and decrypts the message without needing to run the encoder again.
This confirms that the encoded image contains all the information required for decoding, including the encrypted payload, salt, and nonce. The decoder can independently reconstruct the encryption key using the user's password and the stored salt, then decrypt and authenticate the payload.

# Interesting use case:

This program isn't just limited to messages. We can make the program encode a script and then run the recovered script.
Let's take a Python script:
script.py:
```python
def fibonacci(n):
    a, b = 0, 1

    for _ in range(n):
        print(a, end=" ")
        a, b = b, a + b
        
        
fibonacci(20)
```
This script prints the first 20 Fibonacci numbers.

Encode this script into our image:
main.rs:
```rust
use image::ImageReader;
use std::{
    error::Error,
    path::{Path, PathBuf},
};
mod decoder;
mod encoder;
fn main() -> Result<(), Box<dyn Error>> {
    //  encoding part
    let image = ImageReader::open("Saturn.png")?.decode()?;
    let input = Path::new("script.py");
    let output = PathBuf::from("out");
    encoder::encode(image, input, output)?;

    // decoding part
    let altered = ImageReader::open("out.png")?.decode()?;
    let script = decoder::decode(altered)?;
    std::fs::write("recovered.py", script)?;
    Ok(())
}
```

Now, we run the program and then make the python interpreter run the recovered script:
```txt
❯ printf "pass\npass\n"| cargo run && python3 recovered.py
   Compiling lsb v0.1.0
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 2.72s
     Running `target/debug/lsb`
Input password:
Input the password:
0 1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987 1597 2584 4181 %                        ⏱  Command took: 4.800s
```

```txt
.
├── Cargo.lock
├── Cargo.toml
├── Saturn.png
├── message.txt
├── out.png
├── recovered.py
├── script.py
├── src
└── target
```
As you see, the script is recovered and runs successfully.
*(`printf "pass\npass\n"` provides the password when asked by the program, `|` sends input to the program's stdin and `&&` makes sure Python runs only if `cargo run` succeeds.)*

***Caution:** only run recovered scripts if you trust whoever sent them. Successful decryption shows that the payload was encrypted by someone who knows the password and hasn't been modified since, but not that the code is safe to run.*

# How much can you hide?
Since our current implementation stores a lot more in the payload than our previous implementation, there is a slight reduction in storage (though it should not matter a lot).

Each payload consists of a 4-byte length header, a 16-byte salt, a 12-byte nonce, and the encrypted message (which includes a 16-byte AES-GCM authentication tag).

Since we store one bit per RGB channel byte, the total capacity is `width * height * 3 / 8` bytes. After accounting for the 32-byte header (4 + 16 + 12) and the 16-byte authentication tag, the maximum original message size is:
```txt
( width * height * 3 / 8 ) - 48
```
For a 1920 × 1080 RGB image, this gives us a maximum message size of **777,552 bytes (759.3 KiB)**
# Limitations
- **It's fragile.** Resizing, cropping, screenshotting or converting to JPEG or another lossy format wipes the message out.
- **It's detectable.** Overwriting LSBs with message bits makes the low bits statistically "too random". Tools using chi-square tests or RS analysis can flag such images, even though your eyes can't.

For the next improvement, I will be randomizing the embedding positions.
