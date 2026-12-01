# Secure Chat Application

## Description

This is a secure chat application developed with the Python programming language for CSUS course CSC154. The program allows multiple clients to communicate with each other using a TCP server while keeping their messages encrypted.

The server is capable of registering clients, storing their public keys, and forwarding encrypted messages to the correct recipients. Most importantly, the server does not have access to the clients' private keys or the original message contents. Therefore, additional security protects the user's private information, and the content they share.

This application also includes a malicious server mode to test whether clients can detect modified messages, incorrect recipients, and replay attacks. This is essentially used for security testing, ensuring the application can prevent actions with mal-intent.

## Files

`server.py`: This program will handle client connections, public-key requests, message forwarding, and malicious server testing.

`client.py`: This will allow users to register themselves into the system, exchange public keys, and send/receive encrypted messages.

`cryptographyUtil.py`: This contains the RSA and AES encryption/decryption functions, digital signatures, hashing, and replay protection.

`requirements.txt`: A list of the required Python package.

## Encryption and Security

The application uses the Python `cryptography` library and the following algorithms:

**RSA-2048:** Generates public and private key pairs for each user.

**AES-256-GCM:** Encrypts messages using a new AES key and nonce for every message.

**RSA-OAEP:** Encrypts the AES key using the recipient's public key.

**SHA-256:** Hashes the message information before signing.

**RSA-PSS:** Signs messages using the sender's private key and verifies signatures using the sender's public key. Each private RSA key is saved in a password-protected PEM file. The receiver verifies the message signature and checks its sequence number before decrypting and displaying the message.

## Requirements

- Python Language
- Python `cryptography` library

You can install the required library with the following Powershell command:

```powershell
pip install -r requirements.txt
```

## GUIDE: Running the Application (from powershell)

### 1. Starting Server

Open a terminal in the project directory and run:

```powershell
python server.py
```

The server will initialize and begin listening on `127.0.0.1`, port `5000`.

### 2. Starting the Clients

Open separate terminals for each client and run:

```powershell
python client.py
```
Each client will be prompted to enter a username and RSA key password when starting the program.

For my testing, I used three clients named Alice, Bob, and Carol.

If the user's RSA key files already exist, the program loads them using the password. Otherwise, it generates a new key pair.

### 3. Request Public Keys

Clients must have the sender's public key to verify incoming messages. If clients want to communicate with one another, they must obtain the necessary public keys first. Otherwise, the receiving client will reject the message because it cannot verify the sender's signature.

Each Client is prompted to enter the username of their recipient. Once it is entered, the client will receive that recipient's public key.

I.e. When sending a message, the client automatically requests the recipient's public key if it is not already stored.

### 4. Send Messages

Enter the recipient's username when prompted:

```text
Enter username of recipient (or 'exit' to quit): Bob
Enter your message: Hello Bob!
```

The client encrypts and signs the message before sending it to the server.

The receiving client verifies the signature ( with the key saved beforehand), checks for replay attacks, and decrypts the message. The server only forwards and logs the encrypted data.

Each client will have the opportunity to send more than one message. When they have completed their communication they may enter "exit" to leave the server and quit the program.
## Malicious Server Testing

The application includes four attacks for testing message security.

Start the server in malicious mode:

```powershell
python server.py mal
```

Select one of the following options:

1. **Modify ciphertext:** Changes one bit in the encrypted message. The receiver should reject it because signature verification fails.
2. **Modify message number:** Changes the message sequence number. The receiver should reject it because the signature no longer matches.
3. **Redirect message to Carol:** Forwards a message intended for Bob to Carol. Carol should reject it because the recipient is incorrect.
4. **Replay message:** Forwards the same message twice. The receiver should accept the first message and reject the second as a replay attack.

NOTE: Restart the server to select a different attack.

## Video Demo
[Watch a quick video of the application running here](https://www.youtube.com/watch?v=6XRH3Bq37Ok)

## Limitations

The application runs locally using `127.0.0.1` and is designed for demonstration purposes.

Clients must obtain a sender's public key before receiving their first message from that user. Messages received without the sender's public key are rejected.

Replay protection uses message sequence numbers stored in memory, so the message history is reset when a client restarts.
