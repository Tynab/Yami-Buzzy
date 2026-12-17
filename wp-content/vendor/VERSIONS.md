# Vendored libraries

Pinned copies of the libraries the page used to load from cdnjs/jsdelivr, so the site keeps working when a CDN is blocked, down or changes a floating version tag. Files are unmodified copies from the npm packages listed below (checked against the registry integrity hash).

| Folder | npm package | License |
| --- | --- | --- |
| `fancybox-5.0.36` | `@fancyapps/ui@5.0.36` (`dist/fancybox/`) | see `LICENSE.md` |
| `lazysizes-5.3.2` | `lazysizes@5.3.2` | MIT |
| `remixicon-4.0.0` | `remixicon@4.0.0` (`fonts/`, woff2 + woff only) | Apache-2.0 |
| `swiper-11.2.10` | `swiper@11.2.10` | MIT |
| `be-vietnam-pro-5.3.1` | `@fontsource/be-vietnam-pro@5.3.1` (400, 700) | OFL-1.1 |
| `noto-serif-display-5.3.1` | `@fontsource/noto-serif-display@5.3.1` (400, 800) | OFL-1.1 |
| `windsong-5.3.1` | `@fontsource/windsong@5.3.1` (400) | OFL-1.1 |

The font folders hold only the `vietnamese`, `latin-ext` and `latin` woff2 files of the weights the page uses. Each `fonts.css` is the package's `@font-face` rules for those files, unchanged except that the `woff` fallback is dropped from `src`. Noto Serif Display ships 800 rather than 700 because the page's bold titles were drawn with 800 when it loaded the font from Google Fonts.

SHA-256:

```
862504070144a4b17a0e507cb065e52a8e243d9e3a522e2a1a9774beb5643a6e  fancybox-5.0.36/fancybox.umd.js
3d9120fa621da6d613c1698b7014ec6bdf4620366e8f2b7b547059f4b6f6272b  lazysizes-5.3.2/lazysizes.min.js
985f1224c0eeec99d367a9db35e58e44b21e7eb9ce45831b15b4c108e41fd97f  swiper-11.2.10/swiper-bundle.min.js
cccf165ed1b87949fb74a28d313ba8599b9bfbe56749f68ea40ffc3c97ef4c1a  fancybox-5.0.36/fancybox.css
f53b0f6c14c09b5c263713876dfe7185531a3a424a91d192dfee3c5fa03493dd  remixicon-4.0.0/remixicon.css
74ca6aae5468dbc924790c3b4d219a089b90a34bad53a0f7ca3a73e73b6f5ab8  swiper-11.2.10/swiper-bundle.min.css
75d262529ddfa2bc85701acbc59e3c1eb452db52bb9c8902ced0438ff60f2e1c  remixicon-4.0.0/remixicon.woff2
a27a526660a848cec3e83458e2bd0b8fc3b3795b01bf2f7e805990231b078255  remixicon-4.0.0/remixicon.woff
```

Fonts (SHA-256):

```
7ea05a381d8648b84b6a5630d8ea49b811b515eea4462e87e30c81d58484537e  be-vietnam-pro-5.3.1/fonts.css
03d1b589cff172e1a670b3573e731d3380bc326f80cf83b0d3504e3188e2e074  be-vietnam-pro-5.3.1/files/be-vietnam-pro-latin-400-normal.woff2
a193dd87699bd2e18ddf72dc271493ea82a23dad9f5c334d9f2a257b1e05fc30  be-vietnam-pro-5.3.1/files/be-vietnam-pro-latin-700-normal.woff2
f7a2811e471c2973a1179ce39da3ad6bb8082381aa8d1535ccfcbc3d6d78a052  be-vietnam-pro-5.3.1/files/be-vietnam-pro-latin-ext-400-normal.woff2
33d57e5bd840b03921568e08d2be1082d453e55f1ba55f421e41a1aa54e12601  be-vietnam-pro-5.3.1/files/be-vietnam-pro-latin-ext-700-normal.woff2
dc085e2fba3414e5c5bf1e6172f921a9f81c5859946a4ed3d63c1e470d96a9e2  be-vietnam-pro-5.3.1/files/be-vietnam-pro-vietnamese-400-normal.woff2
4f58af2d1c3e28a9ba14c51c82db2751d78344b75bdcb34de24a1031ebe59da6  be-vietnam-pro-5.3.1/files/be-vietnam-pro-vietnamese-700-normal.woff2
46619b34faf8eb2ac2f46d4fbea9414742cc72064e55269959b47e5c482714e5  noto-serif-display-5.3.1/fonts.css
c6319c298f6733178b391973cff931337653261ca41419f970b55087d44d905d  noto-serif-display-5.3.1/files/noto-serif-display-latin-400-normal.woff2
4d79e1d4b06abbcbe7969da941978739469fb8473703ad473f31d454afaa0b39  noto-serif-display-5.3.1/files/noto-serif-display-latin-800-normal.woff2
f53063cd3e7eecacd2021feb3845a1f81406aa191b804959f212a5495050aa55  noto-serif-display-5.3.1/files/noto-serif-display-latin-ext-400-normal.woff2
d0a2e40bfa54e4be389e63b189d9413687c5ce3bb22dcbb4337a6e4a4daa06c3  noto-serif-display-5.3.1/files/noto-serif-display-latin-ext-800-normal.woff2
9bd15de24cae80ab8685bece6576e55b9803dbc81e07483eaebc618c9b045688  noto-serif-display-5.3.1/files/noto-serif-display-vietnamese-400-normal.woff2
e83210cceb519724979ce326c46240f134e23f9c3915de3308446634c93bdf42  noto-serif-display-5.3.1/files/noto-serif-display-vietnamese-800-normal.woff2
d9884fb9fa0705a80da7232f5cbbf7f5a4547b837df817f89e2df762ed6ab574  windsong-5.3.1/fonts.css
b97f344355c64bdd7640c68a2fb60a91d1d470dd00f3eac40f0aff3c25174784  windsong-5.3.1/files/windsong-latin-400-normal.woff2
cea8a90d07f7fcd85050f85e4dd166878970eea10c49e6e4a97b0a135fc987cf  windsong-5.3.1/files/windsong-latin-ext-400-normal.woff2
580abfb8ae4b33ed4857ea00e0ff70f3f26312b84a37ec20edbdcec8ce7c2dd5  windsong-5.3.1/files/windsong-vietnamese-400-normal.woff2
```

To upgrade: `npm pack <package>@<version>`, copy the same files into a new `<name>-<version>/` folder, update the paths in `index.html` and this file, then delete the old folder.
