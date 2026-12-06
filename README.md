# Clean Your Ads

Chặn quảng cáo trên site phim đã cấu hình. **Cài một lần** — rule tự cập nhật từ Releases ở repo này.

> Source code không public. Repo này chỉ chứa bản cài (`.zip` / `.crx`) và `pack.json`.

## Cài nhanh

1. [**Tải clean-your-ads.zip**](https://github.com/chnirt/cya-dist/releases/download/v0.2.48/clean-your-ads.zip) (hoặc [latest](https://github.com/chnirt/cya-dist/releases/latest/download/clean-your-ads.zip))
2. Giải nén ra folder cố định (vd. `~/Applications/clean-your-ads`)
3. `chrome://extensions` → bật **Developer mode** → **Load unpacked** → chọn folder đó
4. Xong — **không** Remove/Load lại mỗi ngày

| Thứ | Tự cập nhật? |
|-----|----------------|
| Rule (`pack.json`) | **Có** — mở popup / vài giờ một lần |
| Code extension | Tải zip đè cùng folder → **Reload** trên `chrome://extensions` |

### Tuỳ chọn: CRX

Kéo `clean-your-ads.crx` vào `chrome://extensions` (Developer mode). Chrome hỏi [`updates.xml`](https://raw.githubusercontent.com/chnirt/cya-dist/main/updates.xml). Một số máy chặn CRX ngoài Store → dùng ZIP.

## Releases

- Latest code: tag `v*` — `clean-your-ads.zip`, `clean-your-ads.crx`, `pack.json`
- Latest rules: [`pack.json` on `main`](https://raw.githubusercontent.com/chnirt/cya-dist/main/pack.json) (extension tự kéo)

Hiện tại: extension **0.2.48** · pack **2026.3.5.60**
