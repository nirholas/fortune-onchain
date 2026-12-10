# Fortune Onchain

Fortune Onchain (the `fortune-onchain` repository) is a static browser tool that wraps the text you type, whole, in a SHA-256 hashed JSON record as a `claim`, next to three fixed verification labels, and measures that record against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/fortune-onchain/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it does not generate fortunes. There is no fortune list, random source, seed or on-chain lookup in the code: the `claim` is the text you typed. What you can reproduce later is `contentHash`, the SHA-256 of that text. Nothing is verified, and nothing is written on chain.

## What it does

1. You edit a text box. Any text. The default is:

   ```
   Claim: I made this first.
   Canonical URL: https://example.com/artifact
   Context: permanent proof with a content digest.
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`proof`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your whole trimmed text as `claim` (so it appears in the JSON in plain form), plus `verification`, a fixed list of three labels (`contentHash`, `ownerSignature`, `blockTime`) that is the same for every input. Nothing is verified or looked up.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `fortune-onchain-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not generate or pick a fortune, derive a seed, verify a result, read or write the chain, sign, or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/fortune-onchain
cd fortune-onchain
npm test          # checks concept.json and app.js
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Fortune Onchain?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that stores your text in a hashed JSON object with fixed verification labels and shows how it sizes against Solana transaction v1.

### Does it generate fortunes?

No. The code contains no fortunes, no randomness and no seed. The default text is a three-line sample claim ("Claim: I made this first." and two more lines), and whatever you type replaces it. Any fortune would have to be written by you or another program.

### Can a result be verified later?

Only in the narrow sense that anyone with the same trimmed text can recompute its SHA-256 and compare it with `contentHash`. The `verification` array is a fixed list of labels (`contentHash`, `ownerSignature`, `blockTime`). No signature is made or checked and no block time is read, so there is nothing to verify against a chain.

### Is anything recorded on Solana?

No. The page has no network code. It prepares a JSON text that you copy or download.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

Free text. The whole trimmed text is stored as `claim`; nothing is parsed.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/fortune-onchain&type=Date)](https://www.star-history.com/#nirholas/fortune-onchain&Date)

<!-- three.ws:growth -->
## Support the project

If fortune-onchain saves you time, **[star it on GitHub](https://github.com/nirholas/fortune-onchain)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=fortune-onchain%3A%20Hash%20a%20text%20claim%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ffortune-onchain) · [Share on Bluesky](https://bsky.app/intent/compose?text=fortune-onchain%3A%20Hash%20a%20text%20claim%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter%20https%3A%2F%2Fgithub.com%2Fnirholas%2Ffortune-onchain) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ffortune-onchain) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Ffortune-onchain&t=fortune-onchain%3A%20Hash%20a%20text%20claim%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ffortune-onchain&title=fortune-onchain%3A%20Hash%20a%20text%20claim%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/fortune-onchain` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/fortune-onchain/issues) or [start a discussion](https://github.com/nirholas/fortune-onchain/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/fortune-onchain)](https://github.com/nirholas/fortune-onchain/graphs/contributors)

<!-- /three.ws:growth -->
