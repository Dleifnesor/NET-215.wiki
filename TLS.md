<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TLS Handshake and Pre-Master Secret Explained</h1>
<p>This document explains how TLS (Transport Layer Security) provides encryption for HTTPS communication, including a detailed table of the handshake steps and the role of the pre-master secret.</p>
<h2>What is TLS?</h2>
<p>Transport Layer Security (TLS) is a cryptographic protocol that secures communication over a network. It is widely used in HTTPS to protect the confidentiality and integrity of data between a web client and server. TLS uses both:</p>
<ul>
<li>
<p><strong>Asymmetric encryption</strong>: for secure key exchange</p>
</li>
<li>
<p><strong>Symmetric encryption</strong>: for encrypting actual data transferred after the handshake</p>
</li>
</ul>
<h2>TLS Handshake Overview</h2>
<p>TLS handshake is the process that establishes a secure connection between a client and a server. Below is a detailed step-by-step breakdown of how it works:</p>

Step | Action | Description
-- | -- | --
1 | TCP Handshake | Client and server perform a standard 3-way handshake (SYN, SYN-ACK, ACK)
2 | Client Hello | Client sends a message listing supported TLS versions, a random number (R1), and a session ID
3 | Server Hello | Server responds with chosen TLS version, its own random number (R2), and its digital certificate (with public key)
4 | Server Hello Done | Server signals it has completed its part of the handshake
5 | Pre-Master Secret | Client generates a pre-master secret, encrypts it using the server's public key, and sends it to the server
6 | Master Secret Generation | Both client and server derive a master secret using: the pre-master secret, R1, and R2
7 | Change Cipher Spec & Finished | Both sides confirm cipher spec and exchange 'Finished' messages, encrypted with the derived key


<p>After this process, the TLS connection is established and symmetric encryption is used to securely exchange data.</p>
<h2>What is the Pre-Master Secret?</h2>
<p>The <strong>pre-master secret</strong> is a randomly generated value created by the client and encrypted using the server's public key. Only the server can decrypt it, ensuring confidentiality.</p>
<p>Once the server decrypts the pre-master secret, both the client and server use it, along with the two random numbers (R1 and R2), to derive the <strong>master secret</strong>. This master secret is then used to generate the symmetric session keys that will encrypt and decrypt the data during the session.</p>
<h3>Formula (Simplified):</h3>
<pre><code>master_secret = PRF(pre_master_secret, "master secret", R1 + R2)
</code></pre>
<p>Where <code inline="">PRF</code> is a pseudo-random function defined by the TLS specification.</p>
<h2>Summary</h2>
<p>TLS secures data by using public-key cryptography to securely negotiate a shared secret (the master key), which is then used with symmetric encryption for efficient data transfer. The pre-master secret plays a crucial role in generating this shared key securely.</p>
<p>This mechanism ensures confidentiality, integrity, and authentication—cornerstones of secure communication over the internet.</p></body></html><!--EndFragment-->
</body>
</html>