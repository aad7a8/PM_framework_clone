# PM_framework_clone

來源:<https://pm.chiba.tw/>

完整鏡像備份於 `mirror/pm.chiba.tw/`,可直接離線瀏覽並跳轉所有頁面。

## 內容

| 項目 | 數量 |
|---|---|
| 頁面 (index.html) | 71(對應 sitemap 全部) |
| `frameworks/` | 62 個方法論 |
| `category/` | 7 個分類頁(execution / growth / ideation / problem-definition / systems-thinking / user-insight / validation) |
| 其他 | 首頁、`roadmap/`、`skills/`(10 個 `.md` 摘要) |
| 總檔案 | 86 個,約 2.0 MB |

## 使用方式

直接點開 `mirror/pm.chiba.tw/index.html` 即可瀏覽,站內連結已轉為相對路徑。

若瀏覽器對 `file://` 有限制,可啟動本地伺服器:

```bash
cd mirror/pm.chiba.tw
python3 -m http.server 8080
# 開 http://localhost:8080/
```

外部資源(Google Fonts)仍會即時抓取;離線時字體會 fallback,版面不破。

## 重新抓取

```bash
mkdir -p mirror && cd mirror
wget \
  --mirror \
  --page-requisites \
  --convert-links \
  --adjust-extension \
  --no-parent \
  --domains=pm.chiba.tw \
  --restrict-file-names=unix \
  -e robots=off \
  --wait=0.3 --random-wait \
  -U "Mozilla/5.0" \
  https://pm.chiba.tw/
```

關鍵旗標:

- `--mirror`:遞迴 + 時間戳更新
- `--page-requisites`:抓齊 CSS / JS / 圖片
- `--convert-links`:站內連結改寫為本地相對路徑(離線跳轉的關鍵)
- `--adjust-extension`:無副檔名的 HTML 補 `.html`
- `--domains=pm.chiba.tw` + `--no-parent`:只在站內
