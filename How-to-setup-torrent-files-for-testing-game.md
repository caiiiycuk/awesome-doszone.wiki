1. Obtain URL for the torrent file
2. Checkout tapp-launcher
3. Edit `index.html, replace placeholder with valid data
```
data-torrent-url=""
data-torrent-target-directory="/..."
```
4. Start the app from target domain (OPFS is per domain)
```
yarn run vite
```
5. Upload data using one of allowed methods

**Use OPFS Explorer extensions to check that data correctly populated.**

**IMPORTANT**: data-torrent-target-directory= should start with "/"