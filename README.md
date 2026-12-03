# sawarna-tiles

Tile gambar peta (WebP) untuk Sawarna Smart Guide, dipisah dari repo utama agar tiap proyek Cloudflare Pages tetap di
bawah batas 20.000 file. Isi: `0 0-t38 0-t68 135 135-t38 135-t68 180 180-t38 180-t68 225 225-t38 225-t68 270 270-t38 270-t68 315 315-t38 315-t68 45 45-t38 45-t68 90 90-t38 90-t68 sawarna tanjung-layar`. Jangan disunting manual: dibuat `tools/render-tiles.mjs` di repo
`sawarna-smart-guide`, lalu disalin dengan `bash tools/salin-tile.sh` (pembagian di `tools/repo-tile.json`).

Cloudflare Pages: framework **None**, build command **kosong**, build output directory **/**.
Ilustrasi © KKN Sawarna · data © kontributor OpenStreetMap.
