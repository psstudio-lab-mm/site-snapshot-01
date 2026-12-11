# jamilla-store.com offline snapshot

Open `index.html` for the frozen copy: it shows the store as it looked (products, prices, images, Arabic text), with links between pages working and no internet needed.

`js-copy/` is the same export with the store's own scripts kept. Opened with no internet, its product boxes can come up empty because those scripts rebuild the page from the store's server. Keep it for reference.

Both folders: 42 pages. `report.txt` in each lists what still needs the internet (social links, the checkout platform, web fonts, trackers). Every page carries `noindex, nofollow` so search engines stay away.
