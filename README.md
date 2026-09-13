# workerd-android-arm64
Builds Cloudflare's [workerd](https://github.com/cloudflare/workerd) for linux-arm64 **without tcmalloc**, so it runs on kernels with a 39-bit virtual address space (Android/Termux proot, Raspberry Pi OS, ChromeOS). Stock builds crash with `MmapAligned() failed ... TCMalloc assumes a 48-bit virtual address space` (workerd #5020).

Use the binary with wrangler: `MINIFLARE_WORKERD_PATH=/path/to/workerd npx wrangler dev`.
