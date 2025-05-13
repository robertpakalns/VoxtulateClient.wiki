Voxtulate Client uses deeplinks with the `voxtulate:` protocol to open the client.

# URL Scheme
`voxtulate://?url=path/to/page`

# How It Works?
When a link like `voxtulate://?url=path/to/page` is opened:
1. Voxtulate Client launches.
2. The client checks the config file to determine the base URL (`voxiom.io` or `historynotes.club`).
3. The client extracts the path from the `url` query parameter.
4. The client appends the path to the base URL.
4. The client opens the constructed URL in the client.

# Example
Opening Voxtulate Client with `voxtulate://?url=experimental#q4adm` and `voxiom.io` base URL:
* Voxtulate Client launches.
* The client determines the base URL (`voxiom.io`).
* The client extracts the path (`experimental#q4adm`).
* The client opens the page `https://voxiom.io/experimental#q4adm` in the client.