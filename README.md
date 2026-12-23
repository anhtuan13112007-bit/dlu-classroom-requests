# DLU RequestMaster v2.2 — Tài Liệu Kiến Trúc & Hướng Dẫn Bảo Trì

Website học tập và luyện tập chuyên sâu phần ngữ pháp **Câu yêu cầu trong lớp học tiếng Anh (Making Requests in the English Classroom)** dành cho sinh viên ngành **Sư phạm Tiếng Anh — Trường Đại học Đà Lạt (Dalat University)**.

- **Link chạy trực tuyến (GitHub Pages):** `https://anhtuan13112007-bit.github.io/dlu-classroom-requests/#arena`
- **Công nghệ:** Thuần **HTML5 / CSS3 / Vanilla ES6 JavaScript** (zero-build — mở trực tiếp `index.html` là chạy, không cần `npm install` hay build step).
- **Trạng thái API Key:** Đã **loại bỏ hoàn toàn** tính năng gọi API Key bên ngoài. Toàn bộ tính năng học tập chạy trực tiếp offline; riêng chế độ **Viết câu yêu cầu (`m5`)** và **Trợ lý (`m9`)** có nút **tạo & copy Prompt chuẩn** để dán thẳng vào **Gemini** (`https://gemini.google.com/app`).

---

## 1. Sơ Đồ Thư Mục & Trách Nhiệm Từng File

| File / Thư mục | Vai trò chính | Khi nào cần mở để sửa? |
| :--- | :--- | :--- |
| `index.html` | Khung giao diện tĩnh: Navbar, thanh tiến độ Mastery, lưới 4×3 gồm 12 thẻ chế độ (`m1`–`m12`), vùng `#workspace-stage`, footer. | Đổi tiêu đề, mô tả trên thẻ 12 chế độ, thêm/xóa nút trên Navbar, cập nhật tổng số câu hiển thị tĩnh. |
| `styles.css` | Toàn bộ CSS design tokens (`:root`, `[data-theme="light"]`), bố cục Obsidian Bento grid, Flashcard 3D, mảnh ghép xanh dương `.glue-word`, khung Prompt Gemini `.gemini-prompt-box`. | Đổi bảng màu, font, spacing, responsive breakpoint, giao diện sáng/tối. |
| `data.js` | Toàn bộ dữ liệu học liệu nằm trong biến toàn cục `window.DLU_DATA` (công thức, 16 câu mẫu, 67 bài tập, 40 từ/cụm IPA, tình huống nói, câu hỏi bẫy). | **Thêm/sửa/xóa câu yêu cầu, bài tập, từ vựng, ví dụ, giải thích.** |
| `app.js` | Toàn bộ logic ứng dụng: quản lý `state` & `localStorage`, phát âm Oxford UK (`AudioEngine`), trợ lý offline (`LocalPedagogicalAI`), tạo Prompt Gemini, chấm 3 tiêu chí (`evaluateRequest`), và hàm render cho 12 chế độ. | Sửa logic chấm điểm, sửa mẫu Prompt gửi Gemini, chỉnh hành vi nút bấm/phím tắt hoặc thêm chế độ mới. |
| `README.md` | Bản đồ kiến trúc & hướng dẫn chỉnh sửa nhanh (file này). | Cập nhật mỗi khi thay đổi cấu trúc dữ liệu hoặc tính năng. |
| `Link WEB GEHIHI.txt` | Lưu URL GitHub Pages của dự án. | Tham khảo nhanh đường dẫn deploy. |

---

## 2. Bản Đồ Chi Tiết `data.js` (`window.DLU_DATA`)

### 2.1. Thống kê dữ liệu hiện tại

| Key trong `window.DLU_DATA` | Số lượng | Chi tiết |
| :--- | :---: | :--- |
| `meta` | 1 object | Thông tin trường, ngành, vai người nói (`a teacher teaching English at school`), loại bài kiểm tra. |
| `examCriteria` | 3 tiêu chí | `grammar`, `clarity`, `appropriateness`. |
| `formulas` | 4 công thức | Khẳng định, Phủ định, Nghi vấn lịch sự, Nghi vấn trang trọng (`Would you mind + V-ing`). |
| `examTip` | 1 object | Mẹo xử lý dấu `?` ở cuối đề gợi ý. |
| `blueGlueRules` | 4 nhóm | Cụm động từ, cụm giới từ, từ nối/mệnh đề, trạng từ cách thức. |
| `determinerRules` | 3 nhóm | Cách dùng `a/an`, `the`, `your`. |
| `qaAndCorrections` | 2 Q&A + 3 sửa lỗi | Giải đáp Câu 11, Câu 14 và sửa lỗi Câu 2, 8, 9. |
| `sample16Sentences` | **16 câu** | Câu mẫu từ Cẩm nang (`num: 1..16`, `prompt`, `sentence`, `blueParts`, `vi`, `note`). |
| `cefrExamples` | 5 bậc | Ví dụ minh họa `A1`, `A2`, `B1`, `B1+`, `B2`. |
| `exercises.type1` | **41 câu** | **Dạng 1A** (`t1-1`..`t1-9`), **Dạng 1B** (`t1-10`..`t1-21`), **Dạng 1C mở rộng B1–B1+** (`t1-22`..`t1-41`). Phân bố: `A1: 2`, `A2: 3`, `B1: 18`, `B1+: 12`, `B2: 6`. |
| `exercises.type2` | **12 câu** | Điền từ 1–2 chỗ trống (`blanks` gồm `answer`, `options`, tùy chọn `accepted`). |
| `exercises.type3` | **8 câu** | Tìm và sửa lỗi sai (`sentence`, `errorWord`, `correction`, `fixedSentence`). |
| `exercises.type4` | **6 câu** | Viết lại câu theo ràng buộc cấu trúc (`source`, `constraint`, `answer`, `acceptedAnswers`). |
| **Tổng bài tập (Dạng 1–4)** | **67 câu** | `41 + 12 + 8 + 6 = 67`. |
| **Tổng câu luyện Mode 5** | **57 câu** | `sample16Sentences` (16) + `exercises.type1` (41). Phân bố: `A1–A2: 10` (`A1: 2`, `A2: 8`), `B1: 25`, `B1+: 12`, `B2: 10`. **100% (57/57 câu)** đã có gợi ý nghĩa tiếng Việt (`vi`), mặc định ẩn và bật/tắt tùy chọn qua nút `#m5-toggle-vi`. |
| `vocabulary.coreWords` | **12 mục** | `cw-1`..`cw-12`. |
| `vocabulary.phrasalVerbs` | **16 mục** | `pv-1`..`pv-16`. |
| `vocabulary.prepositions` | **12 mục** | `pr-1`..`pr-12`. |
| **Tổng từ vựng** | **40 mục** | `12 + 16 + 12 = 40` (có IPA Oxford UK). |
| `speakingScenarios` | **6 tình huống** | `sp-1`..`sp-6` (A1–B2). |
| `contextDilemmas` | **4 tình huống** | `ctx-1`..`ctx-4`. |
| `designReferences` | **8 nguồn** | Danh sách web tham khảo hiển thị ở cuối trang. |

### 2.2. Schema mẫu để copy-paste thêm dữ liệu nhanh

#### Thêm câu viết yêu cầu mới vào `exercises.type1`
```js
{
  id: "t1-42",                 // Duy nhất, tăng dần
  part: "1C",                  // "1A" | "1B" | "1C"
  num: 42,                     // Số thứ tự hiển thị
  level: "B1",                 // "A1" | "A2" | "B1" | "B1+" | "B2"
  prompt: "check / notes / partner",
  answer: "Please check your notes with a partner.",
  acceptedAnswers: [
    "Please check your notes with a partner.",
    "Check your notes with a partner, please."
  ],
  blueTokens: ["Please", "your", "with a"],
  isQuestion: false,           // true nếu prompt kết thúc bằng "?"
  vi: "Vui lòng kiểm tra ghi chú cùng bạn.",
  explanation: "Giải thích ngắn về cấu trúc, mạo từ, giới từ."
}
```
> **Lưu ý:** Sau khi thêm vào `exercises.type1`, Mode 5 (`getM5FullPool()`) và Mode 8 (`totalWb`) **tự động cập nhật số câu**. Bạn chỉ cần sửa con số tĩnh ở `index.html` (thanh tiến độ, mô tả thẻ `m5` và `m8`) và `MODE_META.m8` trong `app.js` nếu muốn chữ hiển thị khớp 100%.

#### Thêm từ / cụm từ mới vào `vocabulary` (`coreWords` | `phrasalVerbs` | `prepositions`)
```js
{
  id: "pv-17",                 // Tiền tố: cw- | pv- | pr-
  term: "turn down",           // Chỉ ghi tiếng Anh thuần (dùng "/" cho từ đồng nghĩa)
  pos: "phr. v",               // n | v | phr. v | prep. phr | colloc.
  ipa: "/tɜːn daʊn/",
  meaning: "vặn nhỏ (âm lượng)",
  example: "Could you turn down the volume slightly?"
}
```

---

## 3. Bản Đồ Kiến Trúc `app.js`

Toàn bộ code được gói trong IIFE `(function () { "use strict"; ... })();`.

### 3.1. State & Lưu trữ cục bộ (`localStorage`)
- **Key lưu trữ:** `dlu_request_master_v2` (tương thích ngược đọc `dlu_request_master_v1`).
- **`state` (lưu vào `localStorage`):** `theme`, `xrayBlue`, `gridCollapsed`, `deckFilter`, `shuffleOrder`, `m5ShowVi` (mặc định `false` — ẩn gợi ý nghĩa tiếng Việt ở Mode 5, tùy chọn bật/tắt bằng nút `#m5-toggle-vi`), `xp`, `streak`, `solvedExercises`, `srsRatings` (`"easy"` / `"medium"` / `"hard"`).
- **`mState` (state tạm trong phiên):** index hiện tại của từng mode (`m1Idx`..`m12Cat`), `m5LevelFilter` (`"all"` | `"A1-A2"` | `"B1"` | `"B1+"` | `"B2"`), `m5TypedVal` (giữ nguyên câu đang gõ khi bấm hiện gợi ý), `m5HintLevel`, lịch sử hỏi đáp `m9History`, dữ liệu bài kiểm tra `m11*`.

### 3.2. Các Engine & Hàm Helper chính

| Tên hàm / object | Chức năng |
| :--- | :--- |
| `LocalPedagogicalAI.answer(prompt)` | Trợ lý sư phạm offline 100%: đóng vai học sinh (Mode 10), phân tích nhanh từ vựng (Mode 12), sinh 5 câu ôn từ Hộp Quên, mẹo nhớ Phrasal Verbs & bẫy giới từ (Mode 9). |
| `copyTextToClipboard(text)` | Sao chép văn bản an toàn qua `navigator.clipboard.writeText`, tự fallback sang `<textarea>` ẩn + `document.execCommand("copy")` khi mở bằng `file://`. |
| `buildGeminiGradingPrompt(item, userText)` | Tạo Prompt chuẩn tiếng Việt để dán vào Gemini chấm chi tiết bài viết câu yêu cầu ở Mode 5 theo **Ngữ pháp sai ở đâu**, **Phù hợp ngữ cảnh chưa**, **Có sai từ vựng không**, **Đề xuất câu chuẩn + cách diễn đạt tự nhiên**, và **Chấm điểm thang 10** (`Ngữ pháp /4 + Ngữ cảnh /3 + Từ vựng /3 = Tổng /10`). |
| `buildGeminiQAPrompt(question)` | Tạo Prompt hỏi đáp ngữ pháp lớp học để copy sang Gemini ở Mode 9. |
| `AudioEngine.speak(text, rateOverride)` | Đọc tiếng Anh ưu tiên giọng Anh-Anh (`en-GB`) qua `window.speechSynthesis`. |
| `evaluateRequest(userInput, item)` | Chấm nhanh 3 tiêu chí cục bộ (`Grammar`, `Clarity`, `Appropriateness`) và trả về `diffHtml` tô xanh từ thiếu. |
| `getM5FullPool()` / `getM5Pool(levelFilter)` | Gộp 16 câu mẫu + toàn bộ `exercises.type1` và lọc theo cấp độ (`all`, `A1-A2`, `B1`, `B1+`, `B2`). |
| `rebuildShuffledOrder()` / `getActiveDeckItems()` | Xáo trộn bộ từ theo Fisher-Yates khi bật `state.shuffleOrder`. |
| `highlightBlueGlue(sentence, blueParts)` | Tô xanh dương các mảnh ghép ngữ pháp cố định (`.glue-word`), bật/tắt bằng nút `#xray-toggle-btn`. |
| `clearAllTimers()` | Xóa mọi `setInterval` (Mode 2 `30s`, Mode 6 `90s`, Mode 7 `60s`) trước khi chuyển chế độ. |

### 3.3. Bảng tra cứu 12 Chế độ (`MODE_META` & Router)

| Mã | Tên thẻ trên UI | Hàm render trong `app.js` | Nguồn dữ liệu chính |
| :--- | :--- | :--- | :--- |
| `m1` | Flashcard | `renderMode1Flashcard(stage)` | `getActiveDeckItems()` (40 mục) |
| `m2` | Trắc nghiệm | `renderMode2Quiz(stage, rebuild)` | `getActiveDeckItems()` / `exercises.type2` |
| `m3` | Listening | `renderMode3Listening(stage)` | `getActiveDeckItems()` |
| `m4` | Gõ nghĩa & Từ | `renderMode4ActiveRecall(stage)` | `getActiveDeckItems()` |
| `m5` | Viết câu yêu cầu | `renderMode5SentenceWrite(stage)` | `getM5Pool()` (16 mẫu + 41 bài = 57 câu) + `buildGeminiGradingPrompt()` |
| `m6` | Nối từ | `renderMode6SpeedMatch(stage, reset)` | `getActiveDeckItems()` (6 cặp/vòng) |
| `m7` | Minigame | `renderMode7Minigames(stage)` | `getActiveDeckItems()`, `sample16Sentences`, `tfStatements` |
| `m8` | Ngữ pháp & Đề 67 câu | `renderMode8GrammarAndWorkbook(stage)` | `formulas`, `blueGlueRules`, `sample16Sentences`, `qaAndCorrections`, `exercises.type1–4` |
| `m9` | Trợ lý Nội bộ & Prompt | `renderMode9AITutor(stage)` | `LocalPedagogicalAI` + `buildGeminiQAPrompt()` |
| `m10` | Speaking & Roleplay | `renderMode10SpeakingRoleplay(stage)` | `speakingScenarios` + `LocalPedagogicalAI` |
| `m11` | Bài kiểm tra | `renderMode11Exam(stage, reset)` | Sinh ngẫu nhiên 10 câu từ `vocabulary`, `exercises.type2`, `exercises.type1` |
| `m12` | Sổ từ vựng | `renderMode12Dictionary(stage)` | `getAllVocabItems()` + `LocalPedagogicalAI` |

---

## 4. Bản Đồ `index.html` & `styles.css`

### 4.1. Các DOM ID tĩnh quan trọng trong `index.html`
- **Navbar:** `#global-deck-filter`, `#opt-hard-count`, `#nav-known`, `#nav-hard`, `#nav-xp`, `#nav-streak`, `#voice-speed`, `#theme-toggle`.
- **Thanh tiến độ & toolbar:** `#mastery-percent`, `#mastery-fill`, `#xray-toggle-btn`, `#toggle-grid-btn`.
- **Lưới chế độ:** `#modes-grid` (chứa 12 nút `[data-mode="m1"]` .. `[data-mode="m12"]`).
- **Workspace:** `#workspace-shell`, `#ws-cat-badge`, `#ws-title`, `#ws-right-hud`, `#global-shuffle-toggle`, `#global-reshuffle-btn`, `#global-random-btn`, `#ws-shortcut-note`, `#workspace-stage`.
- **Tham khảo:** `#references-grid`.

### 4.2. Design Tokens chính trong `styles.css`
- **Nền tối (mặc định):** `--bg-primary: #07080c`, `--bg-card: #111318`, `--bg-card-hover: #171a22`, `--bg-input: #090b10`.
- **Nền sáng:** `[data-theme="light"]` đổi sang `#f8fafc` / `#ffffff`.
- **Màu nhấn:** `--accent-amber: #f59e0b`, `--accent-orange: #ff9f43`, `--accent-purple: #a855f7`, `--gradient-amber`, `--gradient-cta`, `--gradient-ai`.
- **Mảnh ghép ngữ pháp xanh dương:** `.glue-word` (`--glue-bg`, `--glue-text`, `--glue-border`). Tắt tô màu bằng class `.xray-off` gắn trên `<body>`.
- **Hộp Prompt Gemini:** `.gemini-prompt-box`, `.gemini-prompt-header`, `.gemini-prompt-textarea`, `.gemini-prompt-actions`.
- **Badge cấp độ:** `.badge-a1`, `.badge-a2`, `.badge-b1`, `.badge-b1plus`, `.badge-b2`.

---

## 5. Hướng Dẫn Chỉnh Sửa Nhanh (Cookbook)

1. **Muốn thêm câu yêu cầu luyện tập:** Mở `data.js` → tìm comment `// Dạng 1C (Mở rộng B1–B1+): 22–41` → thêm object theo schema ở Mục 2.2 → cập nhật số tĩnh `41` / `67` trong `index.html` và `MODE_META.m8` trong `app.js`.
2. **Muốn chỉnh nội dung Prompt chấm điểm gửi Gemini:** Mở `app.js` → tìm hàm `buildGeminiGradingPrompt` → sửa tiêu chí hoặc thang điểm trực tiếp trong mảng `lines`.
3. **Muốn chỉnh Prompt hỏi đáp ngữ pháp ở Mode 9:** Mở `app.js` → tìm hàm `buildGeminiQAPrompt`.
4. **Muốn đổi màu chủ đạo hoặc kích thước ô Prompt:** Mở `styles.css` → sửa biến trong `:root` hoặc class `.gemini-prompt-textarea`.
5. **Kiểm tra nhanh trước khi đẩy lên GitHub Pages (PowerShell):**
   ```powershell
   node --check data.js
   node --check app.js
   ```
   Sau đó mở `index.html` trên trình duyệt (hoặc push/upload 5 file `index.html`, `styles.css`, `data.js`, `app.js`, `README.md` lên nhánh `main` của repo GitHub Pages).

---

## 6. Lịch Sử Phiên Bản (Changelog)

- **v2.2 (2026-12-23):**
  - Bổ sung **20 câu yêu cầu cấp độ B1 & B1+** (`t1-22`..`t1-41`, Dạng `1C`: **10 câu B1 + 10 câu B1+**) nâng tổng `exercises.type1` lên **41 câu**, tổng bộ đề lên **67 câu** và Mode 5 lên **57 câu**.
  - Bổ sung **bộ lọc cấp độ A1–B2** trong Mode 5 (`Tất cả`, `A1–A2`, `B1`, `B1+`, `B2`) và giữ nguyên nội dung đang gõ khi bấm hiện thêm từ gợi ý hoặc bật/tắt gợi ý nghĩa.
  - Chuyển **gợi ý nghĩa tiếng Việt (`vi`)** ở Mode 5 thành **tùy chọn Hiện/Ẩn** (mặc định **ẩn** qua `state.m5ShowVi = false`, lưu trong `localStorage`, nút `#m5-toggle-vi` — **👁️ Hiện gợi ý nghĩa / 🙈 Ẩn gợi ý nghĩa**). Đồng thời bổ sung đầy đủ trường `vi` cho toàn bộ 21 câu gốc `t1-1`..`t1-21` (đạt **57/57 câu** có `vi`).
  - **Loại bỏ hoàn toàn tính năng gọi API Key** (xóa nút Navbar `#open-ai-modal-btn`, modal `#ai-modal`, `AI_PROVIDERS`, `AIEngine`, logic `fetch` API ngoài). Chuyển Mode 9/10/12 dùng trực tiếp `LocalPedagogicalAI` offline.
  - Thay nút **Nhờ AI chấm & nhận xét** ở Mode 5 bằng nút **📋 Tạo & Copy Prompt chấm điểm Gemini** — tự động tạo & sao chép Prompt chi tiết yêu cầu Gemini chỉ rõ lỗi **Ngữ pháp**, mức độ phù hợp **Ngữ cảnh**, lỗi **Từ vựng**, gợi ý câu chuẩn và **chấm trên thang điểm 10**, kèm nút mở thẳng Gemini.
  - Thêm nút **📋 Copy Prompt sang Gemini** ở Mode 9.
  - Viết lại toàn bộ `README.md` chi tiết làm bản đồ kiến trúc & hướng dẫn bảo trì.
- **v2.1:** Bổ sung gõ từ trực tiếp trên Flashcard (`m1`), chế độ che từ, xáo trộn Fisher-Yates, nút `Từ ngẫu nhiên` / `Câu ngẫu nhiên`.
- **v2.0:** Ra mắt giao diện Obsidian Bento 12 chế độ học tập.
