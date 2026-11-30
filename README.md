# 阅读记录 Reading Records

**English** · [中文说明](#中文说明)

**Open it:** https://longwayeah.github.io/reading/

---

## English

A simple, bilingual (Chinese / English) reading tracker that runs in any web browser, including the Kindle's built-in browser. No account, no app, no installation.

### What it does

- **Reading timer** — tap *Start* when you begin and *Stop & save* when you finish. The start time, end time and duration are recorded. The timer keeps counting even if you close the page or your Kindle goes to sleep. Use *Switch* to change books in one tap.
- **Academic vs leisure** — each book or article is sorted as academic (articles, academic books) or leisure (novels, magazines, nonfiction), and all statistics are split between the two.
- **Statistics** — today, this week, this month and all-time totals, your reading streak, a monthly heatmap calendar, daily bar charts and a ranking of what you read each month.
- **Shelf** — reading now, a wish list (academic and leisure separately), and finished books with the date you finished. You can also add books you have already read.
- **Rating & reflection** — rate each book or article (1–5 stars) and write a sentence or two about it.
- **Rereads** — read something a second or third time with *Read again* (on the shelf under Finished, or on the book's page). Each read keeps its own dates, time, stars and reflection, shown together in a timeline on the book's page.
- **Pages** — after stopping the timer, optionally note which pages you read; the tracker remembers where you stopped.
- **Manual entries** — add a session by start and end time, or just the minutes (pages optional).
- **Edit info** — fix a title, author or type at any time. For magazines, the author field becomes *Topic / issue*.
- **Dates** — each book keeps its path: *Added → Plan to read by → Started → Finished*. The wish list is sorted by plan date and marks overdue ones *Due*.
- **Format** — mark each book as Digital, Print or Audio, and filter the shelf by format.
- **Sample books** — the tracker starts with a few examples; remove them any time under *Data → Remove sample books*.
- **Backup & restore** — copy all your data as text and restore it on another device.
- **Daily art** — a small strip on the overview shows today's painting and a bilingual quote; tap it for the full painting (`art.html`). A different public-domain painting every day, from the Art Institute of Chicago's open collection, paired with one of 366 bilingual quotes (Chinese classics and Western writers, leaning towards reading and learning) chosen to suit the painting. Tap *Hide* if you'd rather not see it.
- **Covers** — book covers are found online automatically (Google Books, Open Library); tap *Find cover online* to choose another, or upload your own. Books without a cover get a designed one.

### Privacy

Your records are stored **only in your own browser, on your own device**. Nothing is sent to GitHub or anywhere else, and no one else — including the author — can see your reading. Other people who open the same link get their own separate, empty tracker.

Because of this, records do **not** sync between devices, and clearing your browser data will erase them. Use **Data → Show backup** regularly and keep the text somewhere safe.

### Using it on a Kindle

1. Open the Kindle's web browser (usually under **⋮ → Experimental Browser**, or in Settings).
2. Go to the link above and **bookmark** it.
3. Before reading, open the bookmark and tap **Start**, then go back to your book. Afterwards, open the bookmark again and tap **Stop & save**.

Kindle does not let other apps read its reading data, so the timer is started and stopped by hand.

### Notes

- The page opens with a few sample books; they disappear when you add your first book.
- Importing Amazon's Kindle reading-session data (CSV) is experimental.
- Two files: `index.html` (the tracker) and `art.html` (daily art). Paintings come from the Art Institute of Chicago's open API (public domain, CC0), with a small Wikimedia Commons list as a backup; covers come from Google Books and Open Library. Everything else works offline once the page has loaded. Free to use.

---

## 中文说明

一个简单的中英双语阅读记录工具，可在任何浏览器中使用，包括 Kindle 自带的浏览器。无需注册、无需安装。

### 功能

- **阅读计时**：开始阅读时点“开始”，读完点“停止并记录”，自动记下开始时间、结束时间和时长。关掉页面或 Kindle 休眠都不影响计时。换书时点“换书”即可一键切换。
- **学术与休闲**：每本书或每篇文章按类型分为“学术”（论文、学术书）或“休闲”（小说、杂志、非虚构），所有统计都分开显示。
- **统计**：今日、本周、本月和累计时长，连续阅读天数，月度热力日历，每日柱状图，以及每月阅读排行。
- **书架**：在读、想读清单（学术和休闲分开）、读完（含完成日期）。也可以直接添加已经读完的书。
- **评分与读后感**：为每本书或每篇文章打 1–5 星，并写一两句读后感。
- **重读**：读第二遍、第三遍时点“再读一遍”（在书架“读完”里，或书的页面上）。每一遍都单独记录日期、时长、星级和读后感，并在书的页面上按时间线显示。
- **页码**：停止计时后可顺手记下这次读了哪几页（可不填），并记住上次读到哪一页。
- **手动记录**：可按开始/结束时间补记，或只填分钟数（页码可选）。
- **编辑信息**：随时修改书名、作者或类型。杂志的“作者”一栏会变成“主题 / 期号”。
- **日期**：每本书记录“加入 → 计划读 → 开始 → 读完”的日期。想读清单按计划日期排序，过期的会标“到期”。
- **形式**：标记电子、纸质或有声，书架可按形式筛选。
- **示例书**：开始时自带几本示例书，可随时在“数据 → 删除示例书”中删除。
- **备份与恢复**：一键导出全部数据，可在其他设备上恢复。
- **每日一画**：总览页上方有一小条，显示今天的名画和一句中英双语名言，点进去可看大图（`art.html`）。每天一幅不同的公有领域名画，来自芝加哥艺术博物馆的开放馆藏，并从 366 句中英双语名言（中国古典与西方作家，偏重读书与学习）中挑选与画作相配的一句。不想看可以点“隐藏”。
- **封面**：自动从网上（Google Books、Open Library）查找书的封面；点“在网上找封面”可换一张，也可以上传自己的图片。找不到封面的书会自动生成一个设计好的封面。

### 隐私

所有记录**只保存在你自己设备的浏览器里**，不会上传到 GitHub 或任何服务器，其他人（包括作者）都看不到。别人打开同一个链接，得到的是各自独立的空白记录。

因此不同设备之间**不会同步**，清除浏览器数据会删除记录。请定期在“数据 → 显示备份”中备份，并把文字保存好。

### 在 Kindle 上使用

1. 打开 Kindle 自带的浏览器（一般在“⋮ → 体验版网页浏览器”，或在设置中）。
2. 输入上面的网址，并**加入书签**。
3. 开始阅读前打开书签点“开始”，然后回到书里阅读；读完后再打开书签，点“停止并记录”。

Kindle 不允许其他程序读取它的阅读数据，所以计时需要手动开始和结束。

### 说明

- 首次打开会显示几本示例书，添加第一本书后自动清除。
- 导入亚马逊 Kindle 阅读数据（CSV）的功能为测试版。
- 共两个文件：`index.html`（阅读记录）和 `art.html`（每日一画）。名画来自芝加哥艺术博物馆开放接口（公有领域，CC0），并以维基共享资源（Wikimedia Commons）的少量名画作为备用；封面来自 Google Books 和 Open Library；其余功能在页面加载后无需联网。免费使用。

---

Made by Longhui Zou.
