# TuneBox

A private, ad-free music player that streams your own songs from a private GitHub repo. Works on phones and computers, no install needed.

This repo holds only the app. It contains no songs and no keys.

## How it works
- Open the TuneBox web address, go to **Add music → Your songs**, and connect your private songs repo with a read-only access token.
- Songs are listed from the repo's `songs` folder and stream when they play. Nothing is saved on the device.
- File names like `Song title - Artist.mp3` show as title and artist. To set an order, list file names one per line in `songs/order.txt`.
- To set up a phone, open **Add music → Set up your phone** on a connected device and scan the QR code. It carries the key, so keep it private.

## Privacy
Your key is stored only in the browser of each device you connect. It never goes into this repo. Anyone can open the app's address, but without a key it shows no songs.
