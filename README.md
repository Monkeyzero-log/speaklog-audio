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
      "series": { "name": "In Use", "slug": "in-use" },
      "book": { "name": "單字 初級", "slug": "vocab-1" },
      "chapter": { "name": "Unit 1", "slug": "unit-1" },
      "note": "",
      "source": "app",
      "path": "en/in-use/vocab-1/unit-1/2026-12-07_dialogue_3f9a0c1e.mp3",
      "transcript": "總結：練習了 Unit 1 的對話。\nA: Hello...\nB: ..."
    }
  ]
}
```

每一筆都從 SpeakLog 交接清單 `manifest.json` 的 `recordings[]` 抄過來：

| 欄位 | 從哪裡來 |
| --- | --- |
| `id`、`createdAt`、`durationSec`、`type`、`typeLabel`、`seq`、`category`、`series`、`book`、`chapter`、`note`、`source` | 同名欄位，照抄。`series` 不在系列裡是 `null`；交接清單沒有這個欄位時也寫 `null` |
| `date` | `createdAt` 的日期部分，例如 `2026-12-07` |
| `time` | `createdAt` 的時和分，例如 `17:07` |
| `path` | `target.path`。書在系列裡時會多一層資料夾，例如 `en/in-use/vocab-1/unit-1/…`，照抄就好 |
| `transcript` | Grok bot 聽錄音寫的文字稿（字串）。想放總結的話，寫在第一行，用「總結：」開頭，換行後再寫文字稿。換行在 JSON 裡寫成 `\n`。還沒寫就是 `null` |

規則：

1. 依 `id` 合併：已有的那筆整筆換成新的（`transcript` 除外，見第 5 點），沒有的加上。不要刪掉已有的。
2. 依 `createdAt` 由舊到新排。
3. 和那次的 mp3 放在**同一個 commit**，先推這個倉庫，再推 speaklog。
4. `note` 照抄（現在一律是空字串）。網站不再顯示筆記。
5. **已有的 `transcript` 要留著。** 合併時，那筆在清單裡已經有文字稿（不是 `null`、不是空字串），就保留原來的，不要被新上傳的蓋掉，也不要改成 `null`。只有主人明確叫你改那段文字稿時才改。
6. 這份清單是公開的，任何人都看得到**文字稿**。錄音裡有不想公開的內容（別人的名字、私事），寫文字稿時先問主人。
7. 舊的資料可能沒有 `series` 或 `transcript`，不用補，網站會照舊顯示。

網站怎麼顯示：
- 位置寫成「系列 › 書 › 章節」，沒有系列就是「書 › 章節」。錄音頁前面還會加上分類。
- 文字稿顯示在播放器下面。短的直接顯示；長的收起來，按「文字稿」才打開。第一行是「總結：」的話，總結會一直顯示在外面。
