**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 온톨로지를 VFX로 그리면 — 자연어 분석과 LLM 연구실 · 온톨로지 편

온톨로지(설계도) → 트리플 → 지식 그래프(추론) → 시각화 → VFX식 3D 그래프(깊이·시간·빛)를 VFX 작업 공정 예시 하나로 따라가는 비전공자용 연구실 해설입니다.

- `index.html` — 한 파일로 완결 (외부 요청 없음)
- `kg/` — 지식 색인 원본(kg·refs·meta.json), 점검 보고서(오류 0), 개조 기록
- `IMG_spec.md` — 표지 그림 지시문

글 · 안상선 ((주)M-Robo 대표) · CC BY-NC 4.0

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="en"></a>

# Drawing an ontology as VFX — Natural language analysis and LLM lab · Ontology edition

A plain-language lab guide that follows one VFX workflow example from start to finish: ontology (blueprint) → triples → knowledge graph (inference) → visualization → VFX-style 3D graph (depth, time, light).

- `index.html` — a single self-contained file (no external requests)
- `kg/` — source knowledge index (kg, refs, meta.json), inspection report (0 errors), and revision log
- `IMG_spec.md` — cover image brief

By Ahn Sangsun (CEO, M-Robo Inc.) · CC BY-NC 4.0

## Languages

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or the matching code) to the address to open a specific language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="zh"></a>

# 用 VFX 画本体 — 自然语言分析与 LLM 研究室 · 本体篇

本文是面向非专业读者的实验室讲解，以一个 VFX 制作流程为例，依次说明：本体（设计图）→ 三元组 → 知识图谱（推理）→ 可视化 → VFX 式 3D 图谱（深度、时间、光）。

- `index.html` —— 单文件即可完整运行（无外部请求）
- `kg/` —— 知识索引原始数据（kg、refs、meta.json）、检查报告（错误 0）、改造记录
- `IMG_spec.md` —— 封面图说明

作者：Ahn Sangsun（M-Robo 公司 CEO） · CC BY-NC 4.0

## 语言

本系列提供韩语原版及 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，将自动跳转到对应语言版本。若通过译文地址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ja"></a>

# オントロジーをVFXで描くと — 自然言語分析とLLM研究室・オントロジー編

オントロジー（設計図）→ トリプル → ナレッジグラフ（推論）→ 可視化 → VFX風の3Dグラフ（奥行き・時間・光）を、VFX制作工程の例ひとつで追う、非専門家向けの研究室解説です。

- `index.html` — 1ファイルで完結（外部リクエストなし）
- `kg/` — 知識索引の原本（kg・refs・meta.json）、点検報告書（エラー0）、改修記録
- `IMG_spec.md` — 表紙画像の指示文

文 · Ahn Sangsun（株式会社M-Robo 代表）· CC BY-NC 4.0

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて訪れたとき、ブラウザの言語が対応言語であれば、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="uz"></a>

# Ontologiyani VFX bilan chizsak — Tabiiy til tahlili va LLM laboratoriyasi · Ontologiya boʻlimi

Ontologiya (loyiha chizmasi) → triplet → bilim grafi (xulosa chiqarish) → vizualizatsiya → VFX uslubidagi 3D graf (chuqurlik, vaqt, yorugʻlik) — bularni bitta VFX ish jarayoni misolida kuzatgan, dasturchi boʻlmaganlar uchun laboratoriya sharhi.

- `index.html` — bitta fayl, toʻliq (tashqi soʻrovlar yoʻq)
- `kg/` — bilimlar indeksining asl nusxasi (kg, refs, meta.json), tekshiruv hisoboti (xatolar 0), oʻzgartirish yozuvlari
- `IMG_spec.md` — muqova rasmi koʻrsatmasi

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · CC BY-NC 4.0

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta chet el tilidagi variant koʻrinishida oʻqish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagini yoki pastki oʻng burchakdagi 🌐 bannerni bosing. Tanlangan til brauzerda eslab qoling.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="ru"></a>

# Как рисовать онтологию в VFX — Лаборатория анализа естественного языка и LLM · раздел «Онтологии»

Онтология (чертёж) → триплеты → граф знаний (логический вывод) → визуализация → 3D-граф в стиле VFX (глубина, время, свет) — разбор на одном примере VFX-процесса, для тех, кто не из технической сферы.

- `index.html` — всё в одном файле (внешних запросов нет)
- `kg/` — исходные данные индекса знаний (kg, refs, meta.json), отчёт проверки (ошибок 0), журнал доработок
- `IMG_spec.md` — описание обложечного изображения

Автор: Ан Сангсун (генеральный директор M-Robo) · CC BY-NC 4.0

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код языка).
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->

---

<a id="vi"></a>

# Vẽ bản thể học bằng VFX — Phòng nghiên cứu phân tích ngôn ngữ tự nhiên và LLM · Phần bản thể học

Bài giải thích dành cho người không chuyên này đi theo một ví dụ quy trình VFX duy nhất: ontology (bản thiết kế) → bộ ba (triple) → đồ thị tri thức (suy luận) → trực quan hóa → đồ thị 3D kiểu VFX (chiều sâu, thời gian, ánh sáng).

- `index.html` — hoàn chỉnh trong một tệp (không có yêu cầu bên ngoài)
- `kg/` — bản gốc chỉ mục tri thức (kg, refs, meta.json), báo cáo kiểm tra (0 lỗi), nhật ký chỉnh sửa
- `IMG_spec.md` — hướng dẫn hình bìa

Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · CC BY-NC 4.0

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn mở bằng địa chỉ bản dịch thì sẽ mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ontology_kg_vfx/index.vi.html) |
<!-- /i18n:langtable -->
