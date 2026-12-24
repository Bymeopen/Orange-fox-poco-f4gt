# OrangeFox Recovery: POCO F4 GT (ingres)

Build tidak resmi lewat GitHub Actions.

## Cara build
1. Tab **Actions** > **Recovery OFOX Build** > **Run workflow** (hanya pemilik repo).
2. Pilih manifest, branch device tree, dan varian. Default: `fox_16.0`, `OFOX_New`, `Default`.
3. Hasil ada di **Releases**. Kalau gagal, unduh artifact `build-log-*`.

## Sumber dan kredit
- Workflow dan penempatan patch: [kingD2N/OFOX-PROJECT-](https://github.com/kingD2N/OFOX-PROJECT-), commit `409380e`.
- Device tree (diambil saat build): [kingD2N/device_xiaomi_ingres_recovery](https://github.com/kingD2N/device_xiaomi_ingres_recovery).
- Patch haptic: menurut sumbernya berasal dari [yudharn/OrangeFox-For-Marble](https://github.com/yudharn/OrangeFox-For-Marble).

Gunakan dengan risiko sendiri. Flash recovery hanya pada perangkat `ingres` dengan bootloader terbuka.
