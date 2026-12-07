# speaklog-audio

SpeakLog 練習錄音 mp3。紀錄在 speaklog。

- 錄音頁：<https://monkeyzero-log.github.io/speaklog-audio/>（GitHub Pages，從 `main` 的根目錄發布）
- whatever 網站（<https://monkeyzero-log.github.io/whatever-i-made/>）的「錄音」也讀這裡的 `recordings.json`

## 誰改什麼

| 檔案 | 誰改 |
| --- | --- |
| `<分類>/<書>/<章節>/*.mp3` | Grok bot，照 SpeakLog 交接清單的 `target.path` |
| `recordings.json` | Grok bot，每次推錄音時一起更新（格式見下面） |
| `index.html`、`.nojekyll`、這份 README | 電腦那邊的 Claude。Grok bot 不要改 |

## recordings.json

錄音頁和 whatever 網站都靠這份清單知道有哪些錄音。**格式錯了，兩邊的錄音都會消失**，所以一定要是合法的 JSON。

```json
{
  "version": 1,
  "recordings": [
    {
      "id": "r_20261207170734_6b0d",
      "date": "2026-12-07",
      "time": "17:07",
      "createdAt": "2026-12-07T17:07:34+08:00",
      "durationSec": 11.8,
      "type": "dialogue",
      "typeLabel": "對話",
      "seq": 1,
      "category": { "name": "英文", "slug": "en" },
      "book": { "name": "in use-Vacab", "slug": "in-use-vacab" },
      "chapter": { "name": "a", "slug": "a" },
      "note": "",
      "source": "app",
      "path": "en/in-use-vacab/a/2026-12-07_dialogue_01.mp3"
    }
  ]
}
```

每一筆都從 SpeakLog 交接清單 `manifest.json` 的 `recordings[]` 抄過來：

| 欄位 | 從哪裡來 |
| --- | --- |
| `id`、`createdAt`、`durationSec`、`type`、`typeLabel`、`seq`、`category`、`book`、`chapter`、`note`、`source` | 同名欄位，照抄 |
| `date` | `createdAt` 的日期部分，例如 `2026-12-07` |
| `time` | `createdAt` 的時和分，例如 `17:07` |
| `path` | `target.path` |

規則：

1. 依 `id` 合併：已有的那筆整筆換成新的，沒有的加上。不要刪掉已有的。
2. 依 `createdAt` 由舊到新排。
3. 和那次的 mp3 放在**同一個 commit**，先推這個倉庫，再推 speaklog。
4. `note` 照抄，不要潤飾。這份清單是公開的，任何人都看得到筆記。
