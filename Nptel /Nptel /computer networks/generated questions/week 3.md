HIGH PRIORITY: Must-know questions and concepts

Question 1
In the HTTP protocol, which method is specifically used by a client to request only the headers of a web resource, often to check the last-modified date against a local cache without downloading the entire object?
A. GET
B. HEAD
C. OPTIONS
D. PUT
Correct answer: B
Explanation: The HEAD method asks the server to return only the HTTP headers that a GET request would have obtained. This is useful for checking the size, type, or last-modified date of a resource to determine if a cached version is still valid.
Why the other options are incorrect: GET retrieves the entire object. OPTIONS asks for supported methods. PUT uploads a new file to the server.
Important concept or formula to remember: HEAD = Headers only (useful for cache checking). GET = Headers + Body.
One possible variation of the question: Which HTTP method is used to upload a new file and completely replace an existing file at a specified URL? (Answer: PUT).

Question 2
Consider a user attempting to load a web page containing one HTML file and 10 small JPEG images using Non-persistent HTTP (like early HTTP/1.0). How many TCP connections must be opened and closed to fetch the complete page?
A. 1 TCP connection
B. 10 TCP connections
C. 11 TCP connections
D. 22 TCP connections
Correct answer: C
Explanation: In non-persistent HTTP, a separate TCP connection must be initiated for *each* individual object requested. Since there is 1 HTML file + 10 JPEG images = 11 total objects, it requires 11 separate TCP connections.
Why the other options are incorrect: 1 connection would be used in Persistent HTTP.
Important concept or formula to remember: Non-persistent HTTP = 1 TCP connection per object. Persistent HTTP = Multiple objects over 1 TCP connection.
One possible variation of the question: What is the primary disadvantage of non-persistent HTTP regarding response time? (Answer: It requires 2 RTTs per object, adding significant latency).

Question 3
What is the phenomenon known as "Head-of-Line (HOL) Blocking" in HTTP/1.1?
A. When a router's buffer is full, causing all newly arriving packets to drop.
B. When the server requires a password before sending the first object.
C. When small requested objects must wait for a large object to finish transmitting over a single, in-order TCP connection.
D. When DNS fails to resolve the hostname, blocking the HTTP request entirely.
Correct answer: C
Explanation: In HTTP/1.1 (Persistent HTTP with pipelining), the server responds to GET requests in-order (First-Come-First-Served). If a very large object is requested first, subsequent smaller objects must wait behind it for transmission, causing Head-of-Line blocking.
Why the other options are incorrect: Option A is network queuing delay. Option B is authentication. Option D is DNS failure.
Important concept or formula to remember: HTTP/1.1 suffers from HOL blocking because it relies on a single TCP connection that enforces strict in-order delivery.
One possible variation of the question: How does HTTP/2 mitigate Head-of-Line blocking at the application layer? (Answer: By using binary framing and multiplexing streams, allowing interleaved frame transmission).

Question 4
How does HTTP/2 primarily differ from HTTP/1.1 in its handling of data formats?
A. HTTP/2 is a text-based protocol, whereas HTTP/1.1 is binary.
B. HTTP/2 uses binary framing, whereas HTTP/1.1 uses human-readable text.
C. HTTP/2 encrypts all headers by default, while HTTP/1.1 encrypts the payload.
D. HTTP/2 uses UDP, while HTTP/1.1 uses TCP.
Correct answer: B
Explanation: HTTP/1.1 exchanges data in human-readable text formats (ASCII/UTF-8). HTTP/2 uses a binary protocol, replacing text-based headers and payloads with compact, machine-efficient binary frames.
Why the other options are incorrect: Both HTTP/1.1 and HTTP/2 run over TCP (Option D is wrong; HTTP/3 runs over QUIC/UDP). Option A has it backward.
Important concept or formula to remember: HTTP/2 = Binary framing and Multiplexing.
One possible variation of the question: What technology is used in HTTP/2 to compress headers? (Answer: HPACK).

Question 5
Which underlying protocol does HTTP/3 utilize to provide multiplexing, reliable delivery, and integrated TLS 1.3 security?
A. TCP
B. SCTP
C. QUIC
D. IPSec
Correct answer: C
Explanation: HTTP/3 runs over QUIC, which is built on top of UDP. QUIC acts as a modern transport sublayer (implemented in user space) that provides reliability, multiplexing without cross-stream HOL blocking, and integrated TLS 1.3.
Why the other options are incorrect: HTTP/2 and HTTP/1.1 run over TCP. SCTP and IPSec are not the foundation of HTTP/3.
Important concept or formula to remember: HTTP/3 = QUIC (over UDP).
One possible variation of the question: Which transport-layer protocol does QUIC operate on top of? (Answer: UDP).

Question 6
In the SMTP protocol, which command is used by the client to indicate that it is ready to start sending the actual body of the email message?
A. HELO
B. MAIL FROM
C. RCPT TO
D. DATA
Correct answer: D
Explanation: The DATA command tells the SMTP server that the client is about to send the message body. The server usually responds with "354 Start mail input; end with <CRLF>.<CRLF>" to accept the data.
Why the other options are incorrect: HELO is the initial greeting. MAIL FROM identifies the sender. RCPT TO identifies the recipient.
Important concept or formula to remember: SMTP sequence: HELO -> MAIL FROM -> RCPT TO -> DATA -> QUIT.
One possible variation of the question: Which SMTP command specifies the recipient's email address? (Answer: RCPT TO).

Question 7
Which email access protocol is designed to keep emails on the server, synchronize folders across multiple devices, and allow selective fetching of message headers without downloading the full body?
A. SMTP
B. POP3
C. IMAP
D. MIME
Correct answer: C
Explanation: IMAP (Internet Message Access Protocol) stores emails centrally on the server, synchronizes folders (like Drafts, Sent, Custom folders) across devices, and allows users to fetch just headers to save bandwidth.
Why the other options are incorrect: POP3 typically downloads emails to the local machine and does not support remote folder synchronization across multiple devices. SMTP is for *sending* mail, not accessing a mailbox. MIME is an extension for sending multimedia attachments.
Important concept or formula to remember: POP3 = Download and (usually) delete. IMAP = Server-based synchronization and folder management.
One possible variation of the question: Which protocol was originally designed so that emails are downloaded to a single local machine and not easily managed across multiple devices? (Answer: POP3).

Question 8
In an email header, what is the significance of the "Received:" lines?
A. They indicate whether the recipient has read the email.
B. They show the chronological path the email took from the sender's mail server to the recipient's inbox.
C. They contain the digital signature verifying the email's content.
D. They list the email addresses of users BCC'd on the message.
Correct answer: B
Explanation: Each Mail Transfer Agent (MTA) or mail server that handles the email adds a "Received:" line to the header. When read from bottom to top, these lines trace the exact path the email took across the internet.
Why the other options are incorrect: Read receipts handle option A. DKIM handles option C. BCC recipients are stripped and not visible in standard headers (Option D).
Important concept or formula to remember: "Received:" headers trace the routing path; read them from bottom (origin) to top (final destination).
One possible variation of the question: How should you read the "Received" fields in an email header to trace its origin? (Answer: From bottom to top).

Question 9
Which email security mechanism specifically provides a digital signature to ensure that the content of the email has not been altered in transit?
A. SPF (Sender Policy Framework)
B. DKIM (DomainKeys Identified Mail)
C. DMARC
D. POP3
Correct answer: B
Explanation: DKIM attaches a cryptographic digital signature to the email. The receiving server uses the sender's public key (found via DNS) to verify the signature, ensuring the message content hasn't been "tinkered with."
Why the other options are incorrect: SPF verifies if the sending IP is authorized. DMARC provides a policy for what to do if SPF or DKIM fails. POP3 is an access protocol, not a security verification mechanism.
Important concept or formula to remember: SPF = IP Authorization. DKIM = Content Integrity (Signature). DMARC = Policy enforcement.
One possible variation of the question: Which email authentication protocol verifies if the sender's IP address is authorized to send mail for a specific domain? (Answer: SPF).

Question 10
What is a critical performance advantage of QUIC (used in HTTP/3) over TCP regarding connection setup?
A. QUIC does not use encryption, saving processing time.
B. QUIC integrates the cryptographic handshake (TLS 1.3) into the connection setup, requiring only 1 RTT to establish a secure connection.
C. QUIC requires 3 RTTs, making it slower but significantly more reliable.
D. QUIC completely skips the connection setup and broadcasts packets to all servers.
Correct answer: B
Explanation: Traditional HTTPS (TCP + TLS) requires 1 RTT for the TCP handshake and 1-2 RTTs for the TLS handshake (Total 2-3 RTTs). QUIC integrates TLS 1.3 into its own connection setup, reducing the initial handshake to just 1 RTT (and even 0-RTT for resumed sessions).
Why the other options are incorrect: QUIC is heavily encrypted (A). It requires fewer RTTs, not more (C). It is not a broadcast protocol (D).
Important concept or formula to remember: QUIC Connection Setup = 1 RTT (combines transport and security handshakes).
One possible variation of the question: In traditional HTTPS (HTTP/2 over TCP + TLS 1.3), how many Round Trip Times (RTTs) does the TCP handshake take before the TLS handshake can even begin? (Answer: 1 RTT).

MEDIUM PRIORITY: Important supporting concepts

Question 11
In HTTP, which response status code indicates that the requested object has NOT been modified since the date specified in the client's "If-modified-since" header?
A. 200 OK
B. 301 Moved Permanently
C. 304 Not Modified
D. 404 Not Found
Correct answer: C
Explanation: When a browser uses a Conditional GET, it includes an "If-modified-since" date. If the server determines the object hasn't changed since that date, it replies with "304 Not Modified" and does *not* send the object body, saving bandwidth.
Why the other options are incorrect: 200 OK means the object is being sent. 301 means it moved. 404 means it doesn't exist.
Important concept or formula to remember: Conditional GET + 304 Not Modified = Bandwidth savings through browser caching.
One possible variation of the question: Which HTTP status code indicates a successful request where the object is returned in the response body? (Answer: 200 OK).

Question 12
Which of the following is NOT one of the four components required for maintaining user/server state using cookies?
A. A cookie header line in the HTTP response message.
B. A cookie header line in subsequent HTTP request messages.
C. A persistent, always-on TCP connection maintained by the client.
D. A back-end database at the website tracking the cookie IDs.
Correct answer: C
Explanation: Cookies do not maintain a persistent TCP connection; HTTP is fundamentally a stateless protocol. State is maintained logically by the client storing a text file (cookie) and sending that ID back in subsequent HTTP requests, which the server looks up in its backend database.
Why the other options are incorrect: Options A, B, and D, along with the "cookie file kept on the user's host," are the four actual components of the cookie system.
Important concept or formula to remember: Cookies bring "state" to a stateless protocol (HTTP) using headers and local storage, not constant physical network connections.
One possible variation of the question: Why were cookies introduced to the HTTP protocol? (Answer: Because HTTP is a stateless protocol and has no native notion of multi-step exchanges or user identity across transactions).

Question 13
What is the primary function of a Web Cache (Proxy Server)?
A. To convert HTTP/1.1 text protocols into HTTP/3 binary protocols.
B. To act as both a client and a server to satisfy client requests locally, reducing response time and traffic on the access link.
C. To encrypt all incoming emails using DKIM.
D. To permanently store the backend databases of websites.
Correct answer: B
Explanation: A web cache (proxy) intercepts HTTP requests from clients. If it has the requested object, it returns it immediately (acting as a server). If not, it requests the object from the origin server (acting as a client), caches it, and then sends it to the user.
Why the other options are incorrect: Proxies don't automatically convert protocol versions as their primary goal (A). They don't handle DKIM (C) or act as backend DBs (D).
Important concept or formula to remember: Web Caches reduce response time for the client and reduce bandwidth traffic on the institution's access link to the ISP.
One possible variation of the question: How does a web cache handle a request for an object it does NOT currently have in storage? (Answer: It acts as a client, requests the object from the origin server, stores a copy, and forwards it to the requesting client).

Question 14
In HTTP/2, how does the protocol manage flow control (dictating how much data the sender is allowed to transmit)?
A. By relying entirely on TCP's congestion window.
B. Using the WINDOW_UPDATE frame sent by both client and server.
C. Using the GOAWAY frame to pause transmission.
D. By modifying the SETTINGS frame dynamically during transfer.
Correct answer: B
Explanation: HTTP/2 implements its own application-layer flow control using the WINDOW_UPDATE frame. Both the client and server use this frame to communicate how much data they are prepared to receive on a specific stream or the entire connection.
Why the other options are incorrect: While TCP has flow control, HTTP/2 adds stream-level flow control (A). GOAWAY terminates the connection, it doesn't throttle it (C). SETTINGS defines initial parameters, not dynamic flow control during transfer (D).
Important concept or formula to remember: WINDOW_UPDATE frame = HTTP/2 Flow Control.
One possible variation of the question: Which HTTP/2 frame is used by a server to indicate that it is terminating the connection and will not accept new streams? (Answer: GOAWAY Frame).

Question 15
In the context of IMAP, which command is used by the client to retrieve the headers (but not the full body) of a specific message?
A. RETR 1
B. SELECT INBOX
C. FETCH 1 BODY[HEADER]
D. STORE 1 +FLAGS (\Seen)
Correct answer: C
Explanation: The IMAP command `FETCH 1 BODY[HEADER]` specifically instructs the server to send only the headers of message #1. This allows selective downloading, which is a key advantage of IMAP.
Why the other options are incorrect: RETR is a POP3 command, not IMAP (A). SELECT INBOX chooses the folder (B). STORE updates flags like read/unread (D).
Important concept or formula to remember: IMAP allows selective fetching (e.g., headers only) to save bandwidth, unlike POP3 which traditionally downloads the whole message.
One possible variation of the question: Which IMAP command is used to mark a message as read or flagged on the server? (Answer: STORE).

CHALLENGING: Tricky questions, numerical problems, and conceptual traps

Question 16
Assume a user clicks a hyperlink to download a small web page (an HTML file containing no images). Assuming Non-persistent HTTP is used, and ignoring processing, queuing, and transmission delays, what is the total response time to fetch this object?
A. 1 RTT
B. 2 RTT
C. 3 RTT
D. 4 RTT
Correct answer: B
Explanation: Non-persistent HTTP response time = 2 RTT + file transmission time. 
- 1st RTT: Initiate the TCP connection (SYN -> SYN/ACK -> ACK).
- 2nd RTT: Send the HTTP GET request and receive the first few bytes of the HTTP response.
Ignoring transmission time, the delay is exactly 2 RTTs.
Why the other options are incorrect: 1 RTT only completes the TCP handshake.
Important concept or formula to remember: Non-persistent HTTP requires 2 RTTs per object requested.
One possible variation of the question: If a webpage consists of 1 base HTML file and 3 images, how many RTTs are required to fetch the entire page using strictly non-persistent HTTP with no parallel connections? (Answer: 4 objects * 2 RTTs = 8 RTTs).

Question 17
How does QUIC (HTTP/3) solve the "Head-of-Line (HOL) Blocking" problem that plagues HTTP/2 over TCP?
A. By forcing all packets to arrive exactly in order, eliminating sequence numbers.
B. By multiplexing streams independently over UDP, meaning a lost packet in Stream 1 only delays Stream 1, while Streams 2 and 3 continue unaffected.
C. By increasing the size of the TCP receive buffer.
D. By stopping transmission entirely until the lost packet is recovered using Forward Error Correction.
Correct answer: B
Explanation: TCP enforces strict in-order delivery; if a packet is lost, *all* multiplexed HTTP/2 streams are blocked waiting for retransmission. QUIC runs over UDP and handles streams independently. If a packet belonging to Stream A is lost, only Stream A pauses for retransmission. Streams B and C continue receiving data without interruption.
Why the other options are incorrect: TCP causes HOL blocking because it forces in-order delivery across the whole connection (A). Buffer sizes don't fix the protocol logic (C). Stopping transmission entirely is exactly what HOL blocking does, which QUIC fixes (D).
Important concept or formula to remember: TCP = Connection-level HOL blocking. QUIC = Stream-level independence.
One possible variation of the question: In HTTP/2 over TCP, what happens to Stream 2 if a packet belonging to Stream 1 is lost in transit? (Answer: Stream 2 is blocked (delayed) until Stream 1's lost packet is retransmitted and received).

Question 18
You are analyzing an email header to verify its authenticity. You check the "Authentication-Results" field and see the following:
`spf=fail`
`dkim=fail`
`dmarc=fail (p=reject)`
Based on the DMARC policy, what should the receiving mail server do with this email?
A. Deliver it to the inbox normally, as DMARC is only informational.
B. Route it to the spam/junk folder (Quarantine).
C. Completely reject and drop the email.
D. Forward the email to the system administrator.
Correct answer: C
Explanation: The header explicitly states `dmarc=fail (p=reject)`. The `p=reject` policy instructs the receiving server to completely reject/block the email if it fails DMARC authentication (which it did, because both SPF and DKIM failed).
Why the other options are incorrect: `p=none` is informational (A). `p=quarantine` would send it to spam (B).
Important concept or formula to remember: DMARC enforces policies (none, quarantine, reject) based on the pass/fail results of SPF and DKIM.
One possible variation of the question: If a sender's IP address does not match the allowed IP addresses listed in the domain's DNS records, which authentication check will fail? (Answer: SPF).

Question 19
An HTTP/2 connection utilizes "Stream IDs" to identify which frames belong to which request/response pair. Which of the following statements about Stream IDs is correct?
A. The client uses even numbers; the server uses odd numbers.
B. The client uses odd numbers; the server uses even numbers.
C. Both client and server use random 32-bit hashes for Stream IDs.
D. Stream IDs are not used in HTTP/2; they are exclusive to HTTP/3.
Correct answer: B
Explanation: In the HTTP/2 connection lifecycle, the client initiates streams using odd-numbered IDs (1, 3, 5...), while the server initiates streams (like server push) using even-numbered IDs (2, 4, 6...). Stream 0 is reserved for connection-level control frames (like SETTINGS or WINDOW_UPDATE).
Why the other options are incorrect: Option A reverses the rule. Stream IDs are strictly sequential integers, not random hashes (C).
Important concept or formula to remember: Client = Odd Stream IDs. Server = Even Stream IDs. Stream 0 = Control.
One possible variation of the question: In HTTP/2, which Stream ID is reserved for connection-level control frames like SETTINGS and WINDOW_UPDATE? (Answer: Stream 0).

Question 20
A client wants to send an email with a heavy PDF attachment and non-English characters in the subject line. Since standard SMTP only supports 7-bit ASCII characters, what extension must be used to format this email correctly?
A. POP3
B. IMAPS
C. MIME
D. HPACK
Correct answer: C
Explanation: MIME (Multipurpose Internet Mail Extensions) extends the basic SMTP protocol to support non-text attachments (images, PDFs, audio), multi-part messages, and extended character sets (non-ASCII characters).
Why the other options are incorrect: POP3 and IMAPS are for retrieving mail, not formatting outgoing mail. HPACK is the header compression mechanism for HTTP/2.
Important concept or formula to remember: SMTP = Raw ASCII text only. MIME = Multimedia attachments and foreign characters.
One possible variation of the question: What is the purpose of a "Multi-Part Message" in MIME? (Answer: It enables a single email to contain multiple parts, such as a plain text version and an HTML version simultaneously).