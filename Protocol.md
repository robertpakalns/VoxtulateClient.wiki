# Protocol
Voxtulate Client uses `voxtulate://` protocol to open the client.

### Operation Principle
When a `voxtulate://url/to/page` link is clicked:
1. Voxtulate Client is launched first.
2. The client checks the config file to detect the base URL (`voxiom.io` or `historynotes.club`).
3. The client appends the part after `voxtulate://` to the base URL.
4. The client opens the page using the constructed full URL.

### Example
A user wants to open Voxtulate Client with `voxtulate://url/to/page` and `voxiom.io` base URL:
* Voxtulate Client is launched.
* The client detects the base URL (`voxiom.io`).
* The client extracts the part after `voxtulate://`, which is `url/to/page`.
* The client opens the page with `https://voxiom.io/url/to/page`.