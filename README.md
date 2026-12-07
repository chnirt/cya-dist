# Clean Your Ads

Chặn quảng cáo / mở tab casino / tracker trên site phim đã cấu hình.  
**Cài một lần** — rule + filter list (EasyList…) tự cập nhật.

> Source không public. Repo này chỉ có bản cài (`.zip` / `.crx`), `pack.json`, và hướng dẫn.

<p align="center">
  <img src="docs/popup.png" alt="Popup Clean Your Ads" width="320" />
</p>

## Cài nhanh (ZIP)

1. [**Tải clean-your-ads.zip**](https://github.com/chnirt/cya-dist/releases/latest/download/clean-your-ads.zip)
2. Giải nén ra folder **cố định** (vd. `~/Applications/clean-your-ads`) — giữ folder này
3. `chrome://extensions` → **Developer mode** → **Load unpacked** → chọn folder
4. Ghim icon CYA lên toolbar

## Sau khi cài — làm gì?

1. Mở MotChill / RoPhim / PhimMoi… → bấm icon CYA  
2. Để **bật hết** 4 nhóm: Site phim · Quảng cáo chung · Theo dõi · Phiền toái  
3. F5 nếu vẫn còn banner (list vừa tải)  
4. **Không** Remove / Load unpacked lại mỗi ngày

| Popup | Ý nghĩa |
|-------|---------|
| Nút lớn góc phải | Tắt/bật chặn **trên trang đang mở** |
| 4 nhóm tiếng Việt | Bật/tắt cả nhóm |
| Nâng cao | Từng EasyList / AdGuard… + **Cập nhật list ngay** |
| Cảnh báo đỏ | Site thu thập ngầm / fingerprint |

## Tự cập nhật

| Thứ | Tự? |
|-----|-----|
| Rule site phim (`pack.json`) | **Có** — vài giờ / mở popup ([raw](https://raw.githubusercontent.com/chnirt/cya-dist/main/pack.json)) |
| EasyList / EasyPrivacy / AdGuard… | **Có** — ~6 giờ hoặc nút Cập nhật list ngay |
| Code extension | Tải zip đè **cùng folder** → **Reload** trên `chrome://extensions` |

### Tuỳ chọn: CRX

Kéo `clean-your-ads.crx` vào Extensions (Developer mode). Chrome hỏi [`updates.xml`](https://raw.githubusercontent.com/chnirt/cya-dist/main/updates.xml). Máy chặn CRX → dùng ZIP.

## Releases

- Code: tag `v*` — zip / crx / pack  
- Rules mới nhất: [`pack.json` on main](https://raw.githubusercontent.com/chnirt/cya-dist/main/pack.json)

**Hiện tại:** extension **0.2.72** · pack **2026.3.5.72**
