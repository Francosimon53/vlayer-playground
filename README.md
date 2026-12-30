# HIPAA scanner playground

A page to try a few patterns of [verification-layer](https://github.com/Francosimon53/verification-layer), the open-source HIPAA scanner, without installing anything: paste code and see what they find. It runs in the browser.

It is a demo. The full scanner has more than a hundred rules and runs on your computer. Finding nothing here does not mean that the code complies with HIPAA.

**Live:** [play.vlayer.app](https://play.vlayer.app) · **The scanner:** [vlayer.app/scanner](https://vlayer.app/scanner)

## Development

This is a [Next.js](https://nextjs.org) project.

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

Open [http://localhost:3000](http://localhost:3000) to see the playground.

## Tech Stack

- **Next.js 16** - React framework with App Router
- **Monaco Editor** - VS Code's editor component
- **Tailwind CSS 4** - Utility-first CSS
- **TypeScript** - Type-safe JavaScript

## Deploy

The easiest way to deploy is using [Vercel](https://vercel.com):

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Francosimon53/vlayer-playground)

## License

MIT License - see [LICENSE](LICENSE) for details.

## Contact

- **General:** [hello@vlayer.app](mailto:hello@vlayer.app)
- **Support:** [GitHub Issues](https://github.com/Francosimon53/verification-layer/issues)
