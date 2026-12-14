# Scentify

A fragrance shop app with a scent finder quiz, built on Shopify's Storefront API.

> Based on [omaraldulimay/fragrance-courtyard-app](https://github.com/omaraldulimay/fragrance-courtyard-app) by Omar Abdullah, released under the MIT License. Renamed and polished by Vazir Singh.

## Screenshots

<p>
  <img src="docs/screenshots/01-home.png" width="220" />
  <img src="docs/screenshots/04-finder-result.png" width="220" />
  <img src="docs/screenshots/07-product.png" width="220" />
  <img src="docs/screenshots/08-cart.png" width="220" />
</p>

## Features

- Shop catalogue with filters and a product detail page
- Scent finder quiz that suggests fragrances by scent family
- Wishlist and cart

## Tech stack

React Native 0.88, Expo SDK 58, Expo Router, TypeScript, Zustand, TanStack Query, Shopify Storefront API

## Getting started

```bash
npm install
npx expo start          # or: npx expo start --web
```

To use your own store, copy `.env.example` to `.env` and set the Storefront API URL and public token.

Full setup details, architecture notes and scripts are in [docs/PROJECT_NOTES.md](docs/PROJECT_NOTES.md).

## Credits

This app started from [omaraldulimay/fragrance-courtyard-app](https://github.com/omaraldulimay/fragrance-courtyard-app) by Omar Abdullah. Thanks to the original author for publishing it under the MIT License.

## License

MIT. See [LICENSE](LICENSE). The original copyright notice is kept as the license requires.
