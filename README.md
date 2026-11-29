# 阅读记录 Reading Records

A simple, bilingual (中文 / English) reading tracker that runs in any web browser — including the Kindle's built-in browser. No account, no app, no installation.

一个简单的中英双语阅读记录工具，可在任何浏览器中使用，包括 Kindle 自带的浏览器。无需注册、无需安装。

**Open it 打开：** https://longwayeah.github.io/reading/

---

## What it does 功能

- **Reading timer 阅读计时** — tap *Start* when you begin, *Stop & save* when you finish. Start time, end time and duration are recorded. The timer keeps counting even if you close the page or your Kindle goes to sleep. One-tap *Switch* when you change books.
  点“开始”计时，读完点“停止并记录”，自动记下开始、结束时间和时长；关掉页面或设备休眠也不影响计时。换书一键切换。
- **Academic vs leisure 学术与休闲** — each book or article is sorted as academic (articles, academic books) or leisure (novels, magazines, nonfiction), and all statistics are split between the two.
  按类型自动分为“学术”与“休闲”，所有统计都分开显示。
- **Statistics 统计** — today, this week, this month, all-time totals, reading streak, a monthly heatmap calendar, daily bar charts and a ranking of what you read each month.
  今日、本周、本月、累计时长，连续阅读天数，月度热力日历、每日柱状图和每月阅读排行。
- **Shelf 书架** — reading now, a wish list (academic and leisure separately), and finished books with the date you finished.
  在读、想读清单（学术 / 休闲分开）、读完（含完成日期）。
- **Rating & reflection 评分与读后感** — rate each book or article (★1–5) and write a sentence or two about it.
  为每本书或每篇文章打分，并写一两句读后感。
- **Manual entries 手动记录** — add a session by start and end time, or just the minutes.
  可按开始/结束时间或分钟数补记。
- **Backup & restore 备份与恢复** — copy all your data as text and restore it on another device.
  一键导出全部数据，可在其他设备上恢复。

## Privacy 隐私

Your records are stored **only in your own browser, on your own device**. Nothing is sent to GitHub or anywhere else, and no one else — including the author — can see your reading. Other people who open the same link get their own separate, empty tracker.

所有记录**只保存在你自己设备的浏览器里**，不会上传到 GitHub 或任何服务器，其他人（包括作者）都看不到。别人打开同一个链接，得到的是各自独立的空白记录。

Because of this, records do **not** sync between devices, and clearing your browser data will erase them. Use **数据 Data → 显示备份 Show backup** regularly and keep the text somewhere safe.

因此不同设备之间**不会同步**；清除浏览器数据会删除记录。请定期在“数据 → 显示备份”中备份。

## Using it on a Kindle 在 Kindle 上使用

1. Open the Kindle's web browser (usually under **⋮ → Experimental Browser** or in Settings).
   打开 Kindle 自带的浏览器（一般在“⋮ → 体验版网页浏览器”或设置中）。
2. Go to the link above and **bookmark** it.
   输入上面的网址并**加入书签**。
3. Before reading, open the bookmark and tap **Start**; go back to your book; afterwards, open the bookmark again and tap **Stop & save**.
   开始阅读前打开书签点“开始”，回到书里阅读；读完后再打开书签点“停止并记录”。

Kindle does not let other apps read its reading data, so the timer is started and stopped by hand.
Kindle 不允许其他程序读取阅读数据，所以计时需要手动开始和结束。

## Notes 说明

- The page opens with a few sample books; they disappear when you add your first book.
  首次打开会显示几本示例书，添加第一本书后自动清除。
- Importing Amazon's Kindle reading-session data (CSV) is experimental.
  导入亚马逊 Kindle 阅读数据（CSV）功能为测试版。
- Single file (`index.html`), no external services. Free to use.
  单个 HTML 文件，不依赖任何外部服务，免费使用。

Made by Longhui Zou.
