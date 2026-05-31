# EA Đang Bán — Bản phân phối (.ex5)

Repo chứa **bản đã biên dịch (`.ex5`)** của các EA đang bán. Mã nguồn `.mq5` **không** được public (chứa secret license).

Mỗi EA yêu cầu **License Key** mua tại https://buyeaql.com và bị khóa theo tài khoản MT5.

## Danh sách EA

| EA | Loại tài khoản | Slug license |
|---|---|---|
| `EA_Thunder1_SL_USD` | TK chuẩn (USD/EUR…) | `ea-thunder1-sl` |
| `EA_Thunder1_SL_Cent` | TK Cent | `ea-thunder1-sl-cent` |
| `EA_Thunder3_USD` | TK chuẩn (USD/EUR…) | `ea-thunder3` |
| `EA_Thunder3_Cent` | TK Cent | `ea-thunder3-cent` |

## Cài đặt
1. Copy file `.ex5` vào `MQL5/Experts/` của terminal MT5.
2. Attach EA vào chart, dán **License Key** vào ô `LicenseKey`.
3. Vào *Tools → Options → Expert Advisors* → bật **Allow WebRequest** và thêm `https://buyeaql.com`.
4. (Tùy chọn) chỉnh `InpVolMultiplier` để nhân lot + ngưỡng chốt $ (nhập số tự do, vd 2, 3, 5, 10).

> ⚠️ Bản Cent chỉ chạy tài khoản Cent, bản USD cho tài khoản chuẩn. Dùng sai loại tài khoản EA sẽ tự dừng.
