# zkl-full-local-ipfs-gateway

Web demo from November 2024 that stores a file on your own IPFS node and passes the link to a second wallet on the same page. It is an experiment for [zk-Lokomotive](https://github.com/zklambda/zk-lokomotive-core), built with Svelte.

**Status:** demo. The file is not encrypted, and the list of files disappears when you close the page.

## How it works

1. Connect two Solflare wallets, one as the sender and one as the receiver. The page creates an encryption key pair for each.
2. Pick a file of up to 50 MB. The page uploads it to your node at `127.0.0.1:5001`, together with a small JSON file that holds its name, size, type and the wallet address.
3. The page encrypts the link for the receiver with TweetNaCl and adds the file to the receiver's list.

## Run it

You need Node.js and [IPFS](https://docs.ipfs.tech/install/). Allow the page to talk to your node, then start the node:

```bash
ipfs config --json API.HTTPHeaders.Access-Control-Allow-Origin '["http://localhost:5173"]'
ipfs config --json API.HTTPHeaders.Access-Control-Allow-Methods '["PUT", "POST"]'
ipfs daemon
```

Start the page in a second terminal and open `http://localhost:5173`:

```bash
npm install
npm run dev
```

Leave the IPFS API on `127.0.0.1`. Anyone who can reach it controls your node.

## Known limits

- **The file is stored unencrypted.** Anyone who has the CID can read it once your node shares it.
- **The receiver cannot open the link.** The page stores the text `[object Object]` instead of the encrypted link, so the Decrypt button fails.
- **Both wallets are on one page.** Nothing reaches a receiver on another computer.
- **There is no replication.** The gateway with backup nodes (`src/lib/storage`) and `docker-compose.yml` are commented out, and so is the Arweave upload.

## License

[MIT](LICENSE).
