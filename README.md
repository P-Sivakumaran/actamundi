<p align="center"><img src="docs/images/home.png" alt="The ActaMundi front page, empty before anyone has published, with Politics, Culture and Ideas sections and a wallet Connect button" width="820"></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1f7a73?style=flat-square&labelColor=1a1814" alt="License: MIT"></a>
  <a href="https://github.com/P-Sivakumaran/actamundi/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/P-Sivakumaran/actamundi/ci.yml?branch=main&style=flat-square&labelColor=1a1814&color=1f7a73&label=ci" alt="CI"></a>
  <img src="https://img.shields.io/badge/built_with-Next.js_%C2%B7_libp2p_%C2%B7_Solidity-1f7a73?style=flat-square&labelColor=1a1814" alt="Built with Next.js, libp2p and Solidity">
  <a href="docs/DEVELOPMENT_PLAN.md"><img src="https://img.shields.io/badge/plan-read-1f7a73?style=flat-square&labelColor=1a1814" alt="Development plan"></a>
</p>

A news site with no publisher in the middle. Writers sign each article with their wallet, readers' browsers share it peer to peer, and claims in it can be checked on chain.

> [!WARNING]
> Not ready for real use. Articles don't yet load in a browser other than the one that published them, and the claim-checking contract still settles votes wrongly. [The development plan](docs/DEVELOPMENT_PLAN.md) tracks both.

## What it does

- Publishes articles signed by the writer's wallet. Each one is stored by its content hash, so a changed copy is refused.
- Shares articles, comments, follows and profiles between browsers over libp2p. Every entry is signed by the person who wrote it, and only they can change it.
- Lets a moderation board, named in the config, act on content. Each action is signed by a board member.
- Lets readers pay writers by the second through the `WriterSubscriptions` contract, and stop or top up at any time.
- Lets anyone submit a claim with evidence and a stake to the `TruthVerification` contract, for verifiers to score.
- Cleans every article's HTML before it's shown.

## Try it

You need Node.js 20 or later.

```sh
git clone https://github.com/P-Sivakumaran/actamundi.git
cd actamundi
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000. Connect a wallet to publish. The admin setup page needs MongoDB and a `SETUP_TOKEN`.

The contracts build and test on their own:

```sh
npm run contracts:compile
npm run contracts:test
```

[contracts/README.md](contracts/README.md) covers deploying them.

## Documentation

| Page | Read it to |
|---|---|
| [Development plan](docs/DEVELOPMENT_PLAN.md) | see what's done, what's open, and in what order |
| [Contracts](contracts/README.md) | build, test and deploy the contracts |
| [Moderation](lib/p2p/MODERATION.md) | understand how the board acts on content |
| [Social](lib/p2p/SOCIAL.md) | understand follows, comments and profiles |
| [Security](SECURITY.md) | report a problem |

## License

[MIT](LICENSE).

ActaMundi is built on [Next.js](https://nextjs.org), [libp2p](https://libp2p.io), [OrbitDB](https://orbitdb.org), [ethers](https://ethers.org), [OpenZeppelin](https://openzeppelin.com/contracts), [Hardhat](https://hardhat.org), [TipTap](https://tiptap.dev) and [DOMPurify](https://github.com/cure53/DOMPurify).
