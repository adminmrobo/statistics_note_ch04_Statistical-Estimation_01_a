**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 점추정과 신뢰구간 — 연구실 저울로 모평균 잡기

**2. 통계적 추정 · 2.1.a** 해설 페이지

> 과자 100개만 재고, 1만 개의 평균 무게를 어디까지 말할 수 있을까?

페이지 주소: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/

박사·하루·초파리 연구원·주판봇 네 캐릭터와 함께 표본을 직접 뽑아 보면서 점추정, 표본평균의 분포, 신뢰구간을 배우는 인터랙티브 해설 페이지입니다.

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## 이 페이지에서 하는 것

| 칸 | 내용 | 직접 돌려 보는 실험 |
|---|---|---|
| ① 모집단·표본·통계량 | 모수는 모르는 값, 통계량은 계산한 값 | 과자 1만 개 히스토그램 위에 표본 올리기 |
| ② 점추정 | 모평균 ≈ 표본평균, 표본분산은 n − 1로 나누는 이유 | 반복 점추정, 분산 나누기 비교 (2,000번) |
| ③ 표본평균의 분포 | 표준오차 σ/√n | 표본평균 100개 쌓기 |
| ④ 신뢰구간 | x̄ ± z·σ/√n, 신뢰수준 90·95·99% | 구간 100개 만들기, 고리 던지기 |
| 대결 | 신뢰수준은 높을수록 좋을까? (95% vs 99%) | 200번 반복 계산으로 승패 결정 |

확인 퀴즈 10문항, 용어 말풍선, 지식 색인, 온톨로지·서지 꾸러미(JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP)가 들어 있습니다.

## 파일

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- 서버, 설치, 외부 라이브러리가 필요 없습니다. 외부 요청은 글꼴(IBM Plex Sans KR) 하나뿐입니다.
- `index.html`을 내려받아 더블클릭해도 그대로 열립니다.

## GitHub Pages로 공개하기

1. 저장소 `statistics_note_ch04_Statistical-Estimation_01_a`에 이 폴더의 파일을 모두 올립니다. `.nojekyll`(숨김 파일)도 함께 올립니다.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. 저장소 **Settings → Pages**에서 Source를 **Deploy from a branch**, Branch를 **main / (root)**로 고르고 Save를 누릅니다.
3. 1~2분 뒤 위 페이지 주소에서 열립니다.

## 이 페이지 인용하기

안상선 (2026). 점추정과 신뢰구간 — 연구실 저울로 모평균 잡기. AI 연구실 해설 대시보드 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/

## 출처와 표시

- 주 자료: 강의 노트 「2.1.a 통계적 추정 : 점추정과 신뢰구간」 (Notion, mrobo2016)
- 신뢰구간 해석: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- 캐릭터 그림: adminmrobo/fruitfly-lab-expressions (커밋 ea5da3f). 페이지 안에 넣었으므로 외부에서 불러오지 않습니다.
- 과자 무게 등 시뮬레이션 데이터는 설명용 모형입니다. 실제 데이터가 아닙니다.

저자: 안상선 · AI 보조 제작

라이선스: _정해지면 적어 넣을 것_

---

<a id="en"></a>

# Point estimates and confidence intervals — estimating the population mean with the lab scale

**2. Statistical Estimation · 2.1.a** explainer page

> If we weigh only 100 cookies, how far can we say the average weight of 10,000 cookies is known?

Page address: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html

An interactive explainer page where you draw samples yourself, alongside four characters (the Doctor, Haru, the Fruit Fly Researcher, and AbaBot), to learn point estimation, the distribution of sample means, and confidence intervals.

## Language

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if the browser language is supported, it moves you to that language version. Opening a translated address opens it as is.
- Append something like `?lang=en` to the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## What this page does

| Section | Content | Experiments you can run |
|---|---|---|
| ① Population, sample, and statistic | A parameter is an unknown value; a statistic is a computed value | Place a sample on the 10,000-cookie histogram |
| ② Point estimation | Population mean ≈ sample mean; why the sample variance divides by n − 1 | Repeated point estimation, comparing division by n and n−1 (2,000 times) |
| ③ Distribution of sample means | Standard error σ/√n | Stack 100 sample means |
| ④ Confidence intervals | x̄ ± z·σ/√n, confidence levels 90, 95, 99% | Build 100 intervals and try ring toss |
| Showdown | Is a higher confidence level always better? (95% vs 99%) | Decided by 200 repeated calculations |

Includes a 10-question check quiz, term tooltips, a knowledge index, and an ontology & bibliography package (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, and RIS ZIP).

## Files

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- No server, installation, or external libraries are needed. The only external request is the font (IBM Plex Sans KR).
- You can download `index.html` and double-click to open it directly.

## Publishing with GitHub Pages

1. Upload all files in this folder to the repository `statistics_note_ch04_Statistical-Estimation_01_a`, including the hidden `.nojekyll` file.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. In the repository's **Settings → Pages**, set Source to **Deploy from a branch**, choose Branch **main / (root)**, and press Save.
3. After 1–2 minutes it will open at the page address above.

## Cite this page

Ahn Sangsun (2026). Point estimates and confidence intervals — estimating the population mean with the lab scale. AI Lab Explainer Dashboard 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html

## Sources and attribution

- Main source: lecture note "2.1.a Statistical Estimation: Point Estimation and Confidence Intervals" (Notion, mrobo2016)
- Confidence interval interpretation: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Character images: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Embedded in the page, so nothing is loaded from outside.
- Simulated data such as cookie weights is a teaching model, not real data.

Author: Ahn Sangsun · produced with AI assistance

License: _to be filled in once decided_

---

<a id="zh"></a>

# 点估计与置信区间 —— 用实验室的秤估计总体均值

**2. 统计推断 · 2.1.a** 解说页面

> 只称了100块饼干，能对1万块饼干的平均重量说到什么程度？

页面地址：https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html

这是一个交互式解说页面，与博士、助手、果蝇研究员、算盘宝四个角色一起亲自抽取样本，学习点估计、样本均值的分布和置信区间。

## 语言

本系列提供韩语原版及6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，会切换到该语言版本。若直接通过译文地址访问，则直接打开。
- 在网址末尾添加`?lang=en`等形式，可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## 本页可做什么

| 板块 | 内容 | 可亲自操作的实验 |
|---|---|---|
| ① 总体、样本与统计量 | 参数是未知的值，统计量是计算得到的值 | 在1万块饼干直方图上放置样本 |
| ② 点估计 | 总体均值 ≈ 样本均值，样本方差为何除以n − 1 | 重复点估计，比较方差的除法（2,000次） |
| ③ 样本均值的分布 | 标准误 σ/√n | 堆积100个样本均值 |
| ④ 置信区间 | x̄ ± z·σ/√n，置信水平90·95·99% | 构造100个区间，套圈 |
| 对决 | 置信水平是否越高越好？（95% vs 99%） | 通过200次重复计算决定胜负 |

包含确认测验10题、术语气泡、知识索引，以及本体·文献包（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP）。

## 文件

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- 无需服务器、安装或外部库。唯一的外部请求是字体（IBM Plex Sans KR）。
- 下载`index.html`后双击即可直接打开。

## 通过GitHub Pages公开

1. 将仓库`statistics_note_ch04_Statistical-Estimation_01_a`中的本文件夹所有文件上传，同时上传`.nojekyll`（隐藏文件）。
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. 在仓库 **Settings → Pages** 中，将Source设为 **Deploy from a branch**，Branch选择 **main / (root)**，然后点击Save。
3. 1~2分钟后可通过上方页面地址打开。

## 引用本页

安相善（2026）。点估计与置信区间——用实验室的秤估计总体均值。AI实验室解说仪表板 2.1.a，v1.0。https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html

## 出处与标注

- 主要资料：讲义「2.1.a 统计推断：点估计与置信区间」（Notion，mrobo2016）
- 置信区间解释：Neyman, J.（1937）。*Philosophical Transactions of the Royal Society of London. Series A*。DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- 角色插图：adminmrobo/fruitfly-lab-expressions（提交 ea5da3f）。已嵌入页面，不从外部加载。
- 饼干重量等模拟数据为说明用模型，并非真实数据。

作者：安相善 · AI辅助制作

许可：_确定后填写_

---

<a id="ja"></a>

# 点推定と信頼区間 — 研究室の秤で母平均をつかむ

**2. 統計的推定 · 2.1.a** 解説ページ

> お菓子100個だけ量って、1万個の平均重量をどこまで言えるだろう?

ページのアドレス: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html

博士・ハル・ショウジョウバエ研究員・アバボットの4人と一緒に標本を実際に抜きながら、点推定・標本平均の分布・信頼区間を学ぶインタラクティブ解説ページです。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## このページでやること

| 欄 | 内容 | 自分で動かして試す実験 |
|---|---|---|
| ① 母集団・標本・統計量 | 母数はわからない値、統計量は計算した値 | お菓子1万個のヒストグラムの上に標本をのせる |
| ② 点推定 | 母平均 ≈ 標本平均、標本分散をn − 1で割る理由 | 点推定を繰り返し、分散の割り方を比べる (2,000回) |
| ③ 標本平均の分布 | 標準誤差 σ/√n | 標本平均を100個積む |
| ④ 信頼区間 | x̄ ± z·σ/√n、信頼水準 90・95・99% | 信頼区間を100個作る、輪投げ |
| 対決 | 信頼水準は高いほどよいか? (95% vs 99%) | 200回の繰り返し計算で勝敗を決める |

確認クイズ10問、用語の吹き出し、知識索引、オントロジー・書誌パッケージ(JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS のZIP)が入っています。

## ファイル

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- サーバー、インストール、外部ライブラリは不要です。外部への通信はフォント(IBM Plex Sans KR)1つだけです。
- `index.html` をダウンロードしてダブルクリックすれば、そのまま開けます。

## GitHub Pagesで公開する

1. リポジトリ `statistics_note_ch04_Statistical-Estimation_01_a` にこのフォルダのファイルをすべてアップロードします。`.nojekyll`(隠しファイル)も一緒にアップロードします。
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. リポジトリの **Settings → Pages** で、Source を **Deploy from a branch**、Branch を **main / (root)** に選び、Save を押します。
3. 1〜2分後に上のページアドレスで開けます。

## このページを引用する

アン・サンソン(2026). 点推定と信頼区間 — 研究室の秤で母平均をつかむ. AI研究室 解説ダッシュボード 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html

## 出典と表示

- 主な資料: 講義ノート「2.1.a 統計的推定 : 点推定と信頼区間」(Notion, mrobo2016)
- 信頼区間の解釈: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- キャラクター画像: adminmrobo/fruitfly-lab-expressions (コミット ea5da3f)。ページ内に組み込んでいるため、外部から読み込みません。
- お菓子の重量などのシミュレーションデータは説明用のモデルです。実際のデータではありません。

著者: アン・サンソン · AI補助による制作

ライセンス: _決まったら記入すること_

---

<a id="uz"></a>

# Nuqtaviy baho va ishonch oraligʻi — laboratoriya tarozisi bilan populyatsiya oʻrtachasini topish

**2. Statistik baholash · 2.1.a** tushuntirish sahifasi

> Faqat 100 ta pechenye tortib, 10 000 ta pechenyening oʻrtacha ogʻirligi haqida qayergacha gapira olamiz?

Sahifa manzili: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html

Doktor, Yordamchi, meva pashshasi tadqiqotchisi va AbaBot bilan birga namuna olib, nuqtaviy baho, namuna oʻrtachasi taqsimoti va ishonch oraligʻini oʻrganadigan interaktiv tushuntirish sahifasi.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variant bilan koʻrish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili bilan kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Bu sahifada nima qilinadi

| Boʻlim | Mazmun | Oʻzingiz ishga tushiradigan tajribalar |
|---|---|---|
| ① Populyatsiya, namuna va statistika | Parametr — nomaʼlum qiymat, statistika — hisoblangan qiymat | 10 000 ta pechenye gistogrammasi ustiga namuna qoʻyish |
| ② Nuqtaviy baho | Populyatsiya oʻrtachasi ≈ namuna oʻrtachasi, dispersiyani n − 1 ga boʻlish sababi | Takroriy nuqta bahosi, dispersiyani bo'lish solishtirishi (2.000 marta) |
| ③ Namuna oʻrtachasi taqsimoti | Standart xato σ/√n | 100 ta namuna oʻrtachasini toʻplash |
| ④ Ishonch oraligʻi | x̄ ± z·σ/√n, ishonch darajasi 90, 95, 99% | 100 ta oraliq tuzish, halqa tashlash |
| Bellashuv | Ishonch darajasi qanchalik yuqori boʻlsa yaxshimi? (95% va 99%) | 200 marta takroriy hisoblash orqali gʻalaba aniqlanadi |

10 ta tekshiruv savoli, atamalar izohi, bilimlar indeksi va ontologiya/bibliografiya toʻplami (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP) mavjud.

## Fayllar

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Server, oʻrnatish yoki tashqi kutubxona kerak emas. Tashqi soʻrov faqat shrift (IBM Plex Sans KR) uchun.
- `index.html` ni yuklab olib ikki marta bosish bilan ham ochiladi.

## GitHub Pages orqali ochiq qilish

1. `statistics_note_ch04_Statistical-Estimation_01_a` omboriga bu papkaning hamma fayllarini yuklang. `.nojekyll` (yashirin fayl) ham kiradi.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. Ombor **Settings → Pages** boʻlimida Source ni **Deploy from a branch**, Branch ni **main / (root)** qilib Save bosing.
3. 1–2 daqiqadan keyin yuqoridagi sahifa manzilida ochiladi.

## Bu sahifani iqtibos keltirish

Ahn Sangsun (2026). Nuqtaviy baho va ishonch oraligʻi — laboratoriya tarozisi bilan populyatsiya oʻrtachasini topish. AI laboratoriyasi tushuntirish paneli 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html

## Manbalar va koʻrsatish

- Asosiy manba: ma'ruza konspekti «2.1.a Statistik baholash: nuqtaviy baho va ishonch oraligʻi» (Notion, mrobo2016)
- Ishonch oraligʻini talqin qilish: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Personaj rasmlari: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Sahifa ichiga joylashtirilgan, tashqaridan yuklanmaydi.
- Pechenye ogʻirligi kabi simulyatsiya maʼlumotlari tushuntirish modeli. Haqiqiy maʼlumot emas.

Muallif: Ahn Sangsun · AI yordamida tayyorlangan

Litsenziya: _tayyor boʻlganda yozing_

---

<a id="ru"></a>

# Точечная оценка и доверительный интервал — оцениваем среднее генеральной совокупности на весах лаборатории

Страница пояснений **2. Статистическое оценивание · 2.1.a**

> Если взвесить только 100 печений, что можно сказать о среднем весе 10 000 печений?

Адрес страницы: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html

Интерактивная страница-пояснение, где вместе с Доктором, ассистентом, исследователем-дрозофилой и АбаБотом вы сами берёте выборки и изучаете точечную оценку, распределение выборочного среднего и доверительный интервал.

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в меню вверху выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на этом языке. Если вы зашли по адресу перевода, он откроется сразу.
- Добавьте в конце адреса `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Что делается на этой странице

| Шаг | Содержание | Опыты, которые можно запустить самим |
|---|---|---|
| ① Генеральная совокупность, выборка, статистика | Параметр неизвестен, статистика вычислена | Наложить выборку на гистограмму 10 000 печений |
| ② Точечная оценка | Генеральное среднее ≈ выборочное среднее, почему делим на n − 1 | Повторная точечная оценка, сравнение деления на дисперсию (2 000 раз) |
| ③ Распределение выборочного среднего | Стандартная ошибка σ/√n | Накопить 100 выборочных средних |
| ④ Доверительный интервал | x̄ ± z·σ/√n, уровни доверия 90, 95 и 99% | Построить 100 интервалов, бросать кольца |
| Поединок | Чем выше уровень доверия, тем лучше? (95% против 99%) | Победитель определяется по 200 повторам вычислений |

Включены: 10 вопросов проверочного теста, всплывающие пояснения терминов, указатель знаний и пакет онтологии и библиографии (ZIP с JSON-LD, Turtle, CSV, CSL-JSON, BibTeX и RIS).

## Файлы

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Не требуется сервер, установка или внешние библиотеки. Внешний запрос только один — шрифт (IBM Plex Sans KR).
- Можно скачать `index.html` и открыть двойным щелчком.

## Публикация на GitHub Pages

1. Загрузите файлы этой папки в репозиторий `statistics_note_ch04_Statistical-Estimation_01_a`, включая `.nojekyll` (скрытый файл).
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. В репозитории откройте **Settings → Pages**, в Source выберите **Deploy from a branch**, в Branch — **main / (root)** и нажмите Save.
3. Через 1–2 минуты страница откроется по адресу выше.

## Процитировать эту страницу

Ан Сансун (2026). Точечная оценка и доверительный интервал — оценка среднего генеральной совокупности лабораторными весами. Пояснения AI-лаборатории 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html

## Источники и указания

- Основной материал: конспект лекции «2.1.a Статистическая оценка: точечная оценка и доверительные интервалы» (Notion, mrobo2016)
- Интерпретация доверительного интервала: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Изображения персонажей: adminmrobo/fruitfly-lab-expressions (коммит ea5da3f). Они встроены в страницу и не загружаются извне.
- Данные симуляции, включая вес печений, — модельные данные для объяснения, а не реальные данные.

Автор: Ан Сансун · создано с помощью ИИ

Лицензия: _указать, когда будет определена_

---

<a id="vi"></a>

# Ước lượng điểm và khoảng tin cậy — bắt trung bình tổng thể bằng cân phòng thí nghiệm

Trang giải thích **2. Ước lượng thống kê · 2.1.a**

> Chỉ cân 100 cái bánh quy, vậy có thể nói gì về khối lượng trung bình của 10.000 cái?

Địa chỉ trang: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html

Trang giải thích tương tác: cùng bốn nhân vật Tiến sĩ, Haru, Ruồi giấm và AbaBot lấy mẫu trực tiếp để học ước lượng điểm, phân phối trung bình mẫu và khoảng tin cậy.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc banner 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Mở xem |
|---|---|---|
| 한국어 | `index.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung trang này

| Ô | Nội dung | Thí nghiệm bạn tự chạy |
|---|---|---|
| ① Tổng thể · mẫu · thống kê | Tham số là giá trị chưa biết, thống kê là giá trị đã tính | Đặt mẫu lên biểu đồ 10.000 cái bánh quy |
| ② Ước lượng điểm | Trung bình tổng thể ≈ trung bình mẫu; vì sao phương sai mẫu chia cho n − 1 | So sánh ước lượng điểm lặp lại và chia phương sai (2.000 lần) |
| ③ Phân bố trung bình mẫu | Sai số chuẩn σ/√n | Gom 100 trung bình mẫu |
| ④ Khoảng tin cậy | x̄ ± z·σ/√n, mức tin cậy 90, 95, 99% | Tạo 100 khoảng tin cậy, ném vòng |
| Thử thách | Mức tin cậy càng cao càng tốt sao? (95% vs 99%) | Quyết định thắng thua bằng 200 lần tính lặp lại |

Trang có 10 câu kiểm tra, bong bóng giải thích thuật ngữ, chỉ mục tri thức và gói bản thể học · thư mục (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP).

## Tệp

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Không cần máy chủ, cài đặt hay thư viện ngoài. Chỉ có một yêu cầu bên ngoài: phông chữ (IBM Plex Sans KR).
- Tải `index.html` về và nhấp đúp là mở được ngay.

## Công bố bằng GitHub Pages

1. Tải toàn bộ tệp trong thư mục này lên kho `statistics_note_ch04_Statistical-Estimation_01_a`. Cũng tải lên `.nojekyll` (tệp ẩn).
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. Vào **Settings → Pages** của kho, chọn Source là **Deploy from a branch**, Branch là **main / (root)** rồi Save.
3. Sau 1–2 phút sẽ mở được ở địa chỉ trang trên.

## Trích dẫn trang này

Ahn Sangsun (2026). Ước lượng điểm và khoảng tin cậy — dùng cân phòng thí nghiệm để ước lượng trung bình tổng thể. Bảng giải thích Phòng thí nghiệm AI 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html

## Nguồn và ghi công

- Tài liệu chính: ghi chú bài giảng 「2.1.a Ước lượng thống kê: ước lượng điểm và khoảng tin cậy」 (Notion, mrobo2016)
- Diễn giải khoảng tin cậy: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Hình nhân vật: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Đã đưa vào trong trang nên không tải từ bên ngoài.
- Dữ liệu mô phỏng như khối lượng bánh là mô hình minh họa, không phải dữ liệu thực.

Tác giả: Ahn Sangsun · có hỗ trợ bởi AI

Giấy phép: _ghi khi đã quyết định_

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Point estimates and confidence intervals — estimating the population mean with the lab scale

**2. Statistical Estimation · 2.1.a** explainer page

> If we weigh only 100 cookies, how far can we say the average weight of 10,000 cookies is known?

Page address: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html

An interactive explainer page where you draw samples yourself, alongside four characters (the Doctor, Haru, the Fruit Fly Researcher, and AbaBot), to learn point estimation, the distribution of sample means, and confidence intervals.

## Language

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if the browser language is supported, it moves you to that language version. Opening a translated address opens it as is.
- Append something like `?lang=en` to the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## What this page does

| Section | Content | Experiments you can run |
|---|---|---|
| ① Population, sample, and statistic | A parameter is an unknown value; a statistic is a computed value | Place a sample on the 10,000-cookie histogram |
| ② Point estimation | Population mean ≈ sample mean; why the sample variance divides by n − 1 | Repeated point estimation, comparing division by n and n−1 (2,000 times) |
| ③ Distribution of sample means | Standard error σ/√n | Stack 100 sample means |
| ④ Confidence intervals | x̄ ± z·σ/√n, confidence levels 90, 95, 99% | Build 100 intervals and try ring toss |
| Showdown | Is a higher confidence level always better? (95% vs 99%) | Decided by 200 repeated calculations |

Includes a 10-question check quiz, term tooltips, a knowledge index, and an ontology & bibliography package (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, and RIS ZIP).

## Files

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- No server, installation, or external libraries are needed. The only external request is the font (IBM Plex Sans KR).
- You can download `index.html` and double-click to open it directly.

## Publishing with GitHub Pages

1. Upload all files in this folder to the repository `statistics_note_ch04_Statistical-Estimation_01_a`, including the hidden `.nojekyll` file.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. In the repository's **Settings → Pages**, set Source to **Deploy from a branch**, choose Branch **main / (root)**, and press Save.
3. After 1–2 minutes it will open at the page address above.

## Cite this page

Ahn Sangsun (2026). Point estimates and confidence intervals — estimating the population mean with the lab scale. AI Lab Explainer Dashboard 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html

## Sources and attribution

- Main source: lecture note "2.1.a Statistical Estimation: Point Estimation and Confidence Intervals" (Notion, mrobo2016)
- Confidence interval interpretation: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Character images: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Embedded in the page, so nothing is loaded from outside.
- Simulated data such as cookie weights is a teaching model, not real data.

Author: Ahn Sangsun · produced with AI assistance

License: _to be filled in once decided_

---

<a id="en"></a>

# Point estimates and confidence intervals — estimating the population mean with the lab scale

**2. Statistical Estimation · 2.1.a** explainer page

> If we weigh only 100 cookies, how far can we say the average weight of 10,000 cookies is known?

Page address: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html

An interactive explainer page where you draw samples yourself, alongside four characters (the Doctor, Haru, the Fruit Fly Researcher, and AbaBot), to learn point estimation, the distribution of sample means, and confidence intervals.

## Language

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if the browser language is supported, it moves you to that language version. Opening a translated address opens it as is.
- Append something like `?lang=en` to the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## What this page does

| Section | Content | Experiments you can run |
|---|---|---|
| ① Population, sample, and statistic | A parameter is an unknown value; a statistic is a computed value | Place a sample on the 10,000-cookie histogram |
| ② Point estimation | Population mean ≈ sample mean; why the sample variance divides by n − 1 | Repeated point estimation, comparing division by n and n−1 (2,000 times) |
| ③ Distribution of sample means | Standard error σ/√n | Stack 100 sample means |
| ④ Confidence intervals | x̄ ± z·σ/√n, confidence levels 90, 95, 99% | Build 100 intervals and try ring toss |
| Showdown | Is a higher confidence level always better? (95% vs 99%) | Decided by 200 repeated calculations |

Includes a 10-question check quiz, term tooltips, a knowledge index, and an ontology & bibliography package (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, and RIS ZIP).

## Files

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- No server, installation, or external libraries are needed. The only external request is the font (IBM Plex Sans KR).
- You can download `index.html` and double-click to open it directly.

## Publishing with GitHub Pages

1. Upload all files in this folder to the repository `statistics_note_ch04_Statistical-Estimation_01_a`, including the hidden `.nojekyll` file.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. In the repository's **Settings → Pages**, set Source to **Deploy from a branch**, choose Branch **main / (root)**, and press Save.
3. After 1–2 minutes it will open at the page address above.

## Cite this page

Ahn Sangsun (2026). Point estimates and confidence intervals — estimating the population mean with the lab scale. AI Lab Explainer Dashboard 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html

## Sources and attribution

- Main source: lecture note "2.1.a Statistical Estimation: Point Estimation and Confidence Intervals" (Notion, mrobo2016)
- Confidence interval interpretation: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Character images: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Embedded in the page, so nothing is loaded from outside.
- Simulated data such as cookie weights is a teaching model, not real data.

Author: Ahn Sangsun · produced with AI assistance

License: _to be filled in once decided_

---

<a id="zh"></a>

# 点估计与置信区间 —— 用实验室的秤估计总体均值

**2. 统计推断 · 2.1.a** 解说页面

> 只称了100块饼干，能对1万块饼干的平均重量说到什么程度？

页面地址：https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html

这是一个交互式解说页面，与博士、助手、果蝇研究员、算盘宝四个角色一起亲自抽取样本，学习点估计、样本均值的分布和置信区间。

## 语言

本系列提供韩语原版及6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，会切换到该语言版本。若直接通过译文地址访问，则直接打开。
- 在网址末尾添加`?lang=en`等形式，可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## 本页可做什么

| 板块 | 内容 | 可亲自操作的实验 |
|---|---|---|
| ① 总体、样本与统计量 | 参数是未知的值，统计量是计算得到的值 | 在1万块饼干直方图上放置样本 |
| ② 点估计 | 总体均值 ≈ 样本均值，样本方差为何除以n − 1 | 重复点估计，比较方差的除法（2,000次） |
| ③ 样本均值的分布 | 标准误 σ/√n | 堆积100个样本均值 |
| ④ 置信区间 | x̄ ± z·σ/√n，置信水平90·95·99% | 构造100个区间，套圈 |
| 对决 | 置信水平是否越高越好？（95% vs 99%） | 通过200次重复计算决定胜负 |

包含确认测验10题、术语气泡、知识索引，以及本体·文献包（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP）。

## 文件

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- 无需服务器、安装或外部库。唯一的外部请求是字体（IBM Plex Sans KR）。
- 下载`index.html`后双击即可直接打开。

## 通过GitHub Pages公开

1. 将仓库`statistics_note_ch04_Statistical-Estimation_01_a`中的本文件夹所有文件上传，同时上传`.nojekyll`（隐藏文件）。
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. 在仓库 **Settings → Pages** 中，将Source设为 **Deploy from a branch**，Branch选择 **main / (root)**，然后点击Save。
3. 1~2分钟后可通过上方页面地址打开。

## 引用本页

安相善（2026）。点估计与置信区间——用实验室的秤估计总体均值。AI实验室解说仪表板 2.1.a，v1.0。https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html

## 出处与标注

- 主要资料：讲义「2.1.a 统计推断：点估计与置信区间」（Notion，mrobo2016）
- 置信区间解释：Neyman, J.（1937）。*Philosophical Transactions of the Royal Society of London. Series A*。DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- 角色插图：adminmrobo/fruitfly-lab-expressions（提交 ea5da3f）。已嵌入页面，不从外部加载。
- 饼干重量等模拟数据为说明用模型，并非真实数据。

作者：安相善 · AI辅助制作

许可：_确定后填写_

---

<a id="ja"></a>

# 点推定と信頼区間 — 研究室の秤で母平均をつかむ

**2. 統計的推定 · 2.1.a** 解説ページ

> お菓子100個だけ量って、1万個の平均重量をどこまで言えるだろう?

ページのアドレス: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html

博士・ハル・ショウジョウバエ研究員・アバボットの4人と一緒に標本を実際に抜きながら、点推定・標本平均の分布・信頼区間を学ぶインタラクティブ解説ページです。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## このページでやること

| 欄 | 内容 | 自分で動かして試す実験 |
|---|---|---|
| ① 母集団・標本・統計量 | 母数はわからない値、統計量は計算した値 | お菓子1万個のヒストグラムの上に標本をのせる |
| ② 点推定 | 母平均 ≈ 標本平均、標本分散をn − 1で割る理由 | 点推定を繰り返し、分散の割り方を比べる (2,000回) |
| ③ 標本平均の分布 | 標準誤差 σ/√n | 標本平均を100個積む |
| ④ 信頼区間 | x̄ ± z·σ/√n、信頼水準 90・95・99% | 信頼区間を100個作る、輪投げ |
| 対決 | 信頼水準は高いほどよいか? (95% vs 99%) | 200回の繰り返し計算で勝敗を決める |

確認クイズ10問、用語の吹き出し、知識索引、オントロジー・書誌パッケージ(JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS のZIP)が入っています。

## ファイル

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- サーバー、インストール、外部ライブラリは不要です。外部への通信はフォント(IBM Plex Sans KR)1つだけです。
- `index.html` をダウンロードしてダブルクリックすれば、そのまま開けます。

## GitHub Pagesで公開する

1. リポジトリ `statistics_note_ch04_Statistical-Estimation_01_a` にこのフォルダのファイルをすべてアップロードします。`.nojekyll`(隠しファイル)も一緒にアップロードします。
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. リポジトリの **Settings → Pages** で、Source を **Deploy from a branch**、Branch を **main / (root)** に選び、Save を押します。
3. 1〜2分後に上のページアドレスで開けます。

## このページを引用する

アン・サンソン(2026). 点推定と信頼区間 — 研究室の秤で母平均をつかむ. AI研究室 解説ダッシュボード 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html

## 出典と表示

- 主な資料: 講義ノート「2.1.a 統計的推定 : 点推定と信頼区間」(Notion, mrobo2016)
- 信頼区間の解釈: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- キャラクター画像: adminmrobo/fruitfly-lab-expressions (コミット ea5da3f)。ページ内に組み込んでいるため、外部から読み込みません。
- お菓子の重量などのシミュレーションデータは説明用のモデルです。実際のデータではありません。

著者: アン・サンソン · AI補助による制作

ライセンス: _決まったら記入すること_

---

<a id="uz"></a>

# Nuqtaviy baho va ishonch oraligʻi — laboratoriya tarozisi bilan populyatsiya oʻrtachasini topish

**2. Statistik baholash · 2.1.a** tushuntirish sahifasi

> Faqat 100 ta pechenye tortib, 10 000 ta pechenyening oʻrtacha ogʻirligi haqida qayergacha gapira olamiz?

Sahifa manzili: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html

Doktor, Yordamchi, meva pashshasi tadqiqotchisi va AbaBot bilan birga namuna olib, nuqtaviy baho, namuna oʻrtachasi taqsimoti va ishonch oraligʻini oʻrganadigan interaktiv tushuntirish sahifasi.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variant bilan koʻrish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili bilan kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Bu sahifada nima qilinadi

| Boʻlim | Mazmun | Oʻzingiz ishga tushiradigan tajribalar |
|---|---|---|
| ① Populyatsiya, namuna va statistika | Parametr — nomaʼlum qiymat, statistika — hisoblangan qiymat | 10 000 ta pechenye gistogrammasi ustiga namuna qoʻyish |
| ② Nuqtaviy baho | Populyatsiya oʻrtachasi ≈ namuna oʻrtachasi, dispersiyani n − 1 ga boʻlish sababi | Takroriy nuqta bahosi, dispersiyani bo'lish solishtirishi (2.000 marta) |
| ③ Namuna oʻrtachasi taqsimoti | Standart xato σ/√n | 100 ta namuna oʻrtachasini toʻplash |
| ④ Ishonch oraligʻi | x̄ ± z·σ/√n, ishonch darajasi 90, 95, 99% | 100 ta oraliq tuzish, halqa tashlash |
| Bellashuv | Ishonch darajasi qanchalik yuqori boʻlsa yaxshimi? (95% va 99%) | 200 marta takroriy hisoblash orqali gʻalaba aniqlanadi |

10 ta tekshiruv savoli, atamalar izohi, bilimlar indeksi va ontologiya/bibliografiya toʻplami (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP) mavjud.

## Fayllar

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Server, oʻrnatish yoki tashqi kutubxona kerak emas. Tashqi soʻrov faqat shrift (IBM Plex Sans KR) uchun.
- `index.html` ni yuklab olib ikki marta bosish bilan ham ochiladi.

## GitHub Pages orqali ochiq qilish

1. `statistics_note_ch04_Statistical-Estimation_01_a` omboriga bu papkaning hamma fayllarini yuklang. `.nojekyll` (yashirin fayl) ham kiradi.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. Ombor **Settings → Pages** boʻlimida Source ni **Deploy from a branch**, Branch ni **main / (root)** qilib Save bosing.
3. 1–2 daqiqadan keyin yuqoridagi sahifa manzilida ochiladi.

## Bu sahifani iqtibos keltirish

Ahn Sangsun (2026). Nuqtaviy baho va ishonch oraligʻi — laboratoriya tarozisi bilan populyatsiya oʻrtachasini topish. AI laboratoriyasi tushuntirish paneli 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html

## Manbalar va koʻrsatish

- Asosiy manba: ma'ruza konspekti «2.1.a Statistik baholash: nuqtaviy baho va ishonch oraligʻi» (Notion, mrobo2016)
- Ishonch oraligʻini talqin qilish: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Personaj rasmlari: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Sahifa ichiga joylashtirilgan, tashqaridan yuklanmaydi.
- Pechenye ogʻirligi kabi simulyatsiya maʼlumotlari tushuntirish modeli. Haqiqiy maʼlumot emas.

Muallif: Ahn Sangsun · AI yordamida tayyorlangan

Litsenziya: _tayyor boʻlganda yozing_

---

<a id="ru"></a>

# Точечная оценка и доверительный интервал — оцениваем среднее генеральной совокупности на весах лаборатории

Страница пояснений **2. Статистическое оценивание · 2.1.a**

> Если взвесить только 100 печений, что можно сказать о среднем весе 10 000 печений?

Адрес страницы: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html

Интерактивная страница-пояснение, где вместе с Доктором, ассистентом, исследователем-дрозофилой и АбаБотом вы сами берёте выборки и изучаете точечную оценку, распределение выборочного среднего и доверительный интервал.

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в меню вверху выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на этом языке. Если вы зашли по адресу перевода, он откроется сразу.
- Добавьте в конце адреса `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Что делается на этой странице

| Шаг | Содержание | Опыты, которые можно запустить самим |
|---|---|---|
| ① Генеральная совокупность, выборка, статистика | Параметр неизвестен, статистика вычислена | Наложить выборку на гистограмму 10 000 печений |
| ② Точечная оценка | Генеральное среднее ≈ выборочное среднее, почему делим на n − 1 | Повторная точечная оценка, сравнение деления на дисперсию (2 000 раз) |
| ③ Распределение выборочного среднего | Стандартная ошибка σ/√n | Накопить 100 выборочных средних |
| ④ Доверительный интервал | x̄ ± z·σ/√n, уровни доверия 90, 95 и 99% | Построить 100 интервалов, бросать кольца |
| Поединок | Чем выше уровень доверия, тем лучше? (95% против 99%) | Победитель определяется по 200 повторам вычислений |

Включены: 10 вопросов проверочного теста, всплывающие пояснения терминов, указатель знаний и пакет онтологии и библиографии (ZIP с JSON-LD, Turtle, CSV, CSL-JSON, BibTeX и RIS).

## Файлы

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Не требуется сервер, установка или внешние библиотеки. Внешний запрос только один — шрифт (IBM Plex Sans KR).
- Можно скачать `index.html` и открыть двойным щелчком.

## Публикация на GitHub Pages

1. Загрузите файлы этой папки в репозиторий `statistics_note_ch04_Statistical-Estimation_01_a`, включая `.nojekyll` (скрытый файл).
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. В репозитории откройте **Settings → Pages**, в Source выберите **Deploy from a branch**, в Branch — **main / (root)** и нажмите Save.
3. Через 1–2 минуты страница откроется по адресу выше.

## Процитировать эту страницу

Ан Сансун (2026). Точечная оценка и доверительный интервал — оценка среднего генеральной совокупности лабораторными весами. Пояснения AI-лаборатории 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html

## Источники и указания

- Основной материал: конспект лекции «2.1.a Статистическая оценка: точечная оценка и доверительные интервалы» (Notion, mrobo2016)
- Интерпретация доверительного интервала: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Изображения персонажей: adminmrobo/fruitfly-lab-expressions (коммит ea5da3f). Они встроены в страницу и не загружаются извне.
- Данные симуляции, включая вес печений, — модельные данные для объяснения, а не реальные данные.

Автор: Ан Сансун · создано с помощью ИИ

Лицензия: _указать, когда будет определена_

---

<a id="vi"></a>

# Ước lượng điểm và khoảng tin cậy — bắt trung bình tổng thể bằng cân phòng thí nghiệm

Trang giải thích **2. Ước lượng thống kê · 2.1.a**

> Chỉ cân 100 cái bánh quy, vậy có thể nói gì về khối lượng trung bình của 10.000 cái?

Địa chỉ trang: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html

Trang giải thích tương tác: cùng bốn nhân vật Tiến sĩ, Haru, Ruồi giấm và AbaBot lấy mẫu trực tiếp để học ước lượng điểm, phân phối trung bình mẫu và khoảng tin cậy.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc banner 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Mở xem |
|---|---|---|
| 한국어 | `index.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung trang này

| Ô | Nội dung | Thí nghiệm bạn tự chạy |
|---|---|---|
| ① Tổng thể · mẫu · thống kê | Tham số là giá trị chưa biết, thống kê là giá trị đã tính | Đặt mẫu lên biểu đồ 10.000 cái bánh quy |
| ② Ước lượng điểm | Trung bình tổng thể ≈ trung bình mẫu; vì sao phương sai mẫu chia cho n − 1 | So sánh ước lượng điểm lặp lại và chia phương sai (2.000 lần) |
| ③ Phân bố trung bình mẫu | Sai số chuẩn σ/√n | Gom 100 trung bình mẫu |
| ④ Khoảng tin cậy | x̄ ± z·σ/√n, mức tin cậy 90, 95, 99% | Tạo 100 khoảng tin cậy, ném vòng |
| Thử thách | Mức tin cậy càng cao càng tốt sao? (95% vs 99%) | Quyết định thắng thua bằng 200 lần tính lặp lại |

Trang có 10 câu kiểm tra, bong bóng giải thích thuật ngữ, chỉ mục tri thức và gói bản thể học · thư mục (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP).

## Tệp

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Không cần máy chủ, cài đặt hay thư viện ngoài. Chỉ có một yêu cầu bên ngoài: phông chữ (IBM Plex Sans KR).
- Tải `index.html` về và nhấp đúp là mở được ngay.

## Công bố bằng GitHub Pages

1. Tải toàn bộ tệp trong thư mục này lên kho `statistics_note_ch04_Statistical-Estimation_01_a`. Cũng tải lên `.nojekyll` (tệp ẩn).
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. Vào **Settings → Pages** của kho, chọn Source là **Deploy from a branch**, Branch là **main / (root)** rồi Save.
3. Sau 1–2 phút sẽ mở được ở địa chỉ trang trên.

## Trích dẫn trang này

Ahn Sangsun (2026). Ước lượng điểm và khoảng tin cậy — dùng cân phòng thí nghiệm để ước lượng trung bình tổng thể. Bảng giải thích Phòng thí nghiệm AI 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html

## Nguồn và ghi công

- Tài liệu chính: ghi chú bài giảng 「2.1.a Ước lượng thống kê: ước lượng điểm và khoảng tin cậy」 (Notion, mrobo2016)
- Diễn giải khoảng tin cậy: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Hình nhân vật: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Đã đưa vào trong trang nên không tải từ bên ngoài.
- Dữ liệu mô phỏng như khối lượng bánh là mô hình minh họa, không phải dữ liệu thực.

Tác giả: Ahn Sangsun · có hỗ trợ bởi AI

Giấy phép: _ghi khi đã quyết định_

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 点估计与置信区间 —— 用实验室的秤估计总体均值

**2. 统计推断 · 2.1.a** 解说页面

> 只称了100块饼干，能对1万块饼干的平均重量说到什么程度？

页面地址：https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html

这是一个交互式解说页面，与博士、助手、果蝇研究员、算盘宝四个角色一起亲自抽取样本，学习点估计、样本均值的分布和置信区间。

## 语言

本系列提供韩语原版及6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，会切换到该语言版本。若直接通过译文地址访问，则直接打开。
- 在网址末尾添加`?lang=en`等形式，可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## 本页可做什么

| 板块 | 内容 | 可亲自操作的实验 |
|---|---|---|
| ① 总体、样本与统计量 | 参数是未知的值，统计量是计算得到的值 | 在1万块饼干直方图上放置样本 |
| ② 点估计 | 总体均值 ≈ 样本均值，样本方差为何除以n − 1 | 重复点估计，比较方差的除法（2,000次） |
| ③ 样本均值的分布 | 标准误 σ/√n | 堆积100个样本均值 |
| ④ 置信区间 | x̄ ± z·σ/√n，置信水平90·95·99% | 构造100个区间，套圈 |
| 对决 | 置信水平是否越高越好？（95% vs 99%） | 通过200次重复计算决定胜负 |

包含确认测验10题、术语气泡、知识索引，以及本体·文献包（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP）。

## 文件

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- 无需服务器、安装或外部库。唯一的外部请求是字体（IBM Plex Sans KR）。
- 下载`index.html`后双击即可直接打开。

## 通过GitHub Pages公开

1. 将仓库`statistics_note_ch04_Statistical-Estimation_01_a`中的本文件夹所有文件上传，同时上传`.nojekyll`（隐藏文件）。
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. 在仓库 **Settings → Pages** 中，将Source设为 **Deploy from a branch**，Branch选择 **main / (root)**，然后点击Save。
3. 1~2分钟后可通过上方页面地址打开。

## 引用本页

安相善（2026）。点估计与置信区间——用实验室的秤估计总体均值。AI实验室解说仪表板 2.1.a，v1.0。https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html

## 出处与标注

- 主要资料：讲义「2.1.a 统计推断：点估计与置信区间」（Notion，mrobo2016）
- 置信区间解释：Neyman, J.（1937）。*Philosophical Transactions of the Royal Society of London. Series A*。DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- 角色插图：adminmrobo/fruitfly-lab-expressions（提交 ea5da3f）。已嵌入页面，不从外部加载。
- 饼干重量等模拟数据为说明用模型，并非真实数据。

作者：安相善 · AI辅助制作

许可：_确定后填写_

---

<a id="en"></a>

# Point estimates and confidence intervals — estimating the population mean with the lab scale

**2. Statistical Estimation · 2.1.a** explainer page

> If we weigh only 100 cookies, how far can we say the average weight of 10,000 cookies is known?

Page address: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html

An interactive explainer page where you draw samples yourself, alongside four characters (the Doctor, Haru, the Fruit Fly Researcher, and AbaBot), to learn point estimation, the distribution of sample means, and confidence intervals.

## Language

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if the browser language is supported, it moves you to that language version. Opening a translated address opens it as is.
- Append something like `?lang=en` to the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## What this page does

| Section | Content | Experiments you can run |
|---|---|---|
| ① Population, sample, and statistic | A parameter is an unknown value; a statistic is a computed value | Place a sample on the 10,000-cookie histogram |
| ② Point estimation | Population mean ≈ sample mean; why the sample variance divides by n − 1 | Repeated point estimation, comparing division by n and n−1 (2,000 times) |
| ③ Distribution of sample means | Standard error σ/√n | Stack 100 sample means |
| ④ Confidence intervals | x̄ ± z·σ/√n, confidence levels 90, 95, 99% | Build 100 intervals and try ring toss |
| Showdown | Is a higher confidence level always better? (95% vs 99%) | Decided by 200 repeated calculations |

Includes a 10-question check quiz, term tooltips, a knowledge index, and an ontology & bibliography package (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, and RIS ZIP).

## Files

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- No server, installation, or external libraries are needed. The only external request is the font (IBM Plex Sans KR).
- You can download `index.html` and double-click to open it directly.

## Publishing with GitHub Pages

1. Upload all files in this folder to the repository `statistics_note_ch04_Statistical-Estimation_01_a`, including the hidden `.nojekyll` file.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. In the repository's **Settings → Pages**, set Source to **Deploy from a branch**, choose Branch **main / (root)**, and press Save.
3. After 1–2 minutes it will open at the page address above.

## Cite this page

Ahn Sangsun (2026). Point estimates and confidence intervals — estimating the population mean with the lab scale. AI Lab Explainer Dashboard 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html

## Sources and attribution

- Main source: lecture note "2.1.a Statistical Estimation: Point Estimation and Confidence Intervals" (Notion, mrobo2016)
- Confidence interval interpretation: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Character images: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Embedded in the page, so nothing is loaded from outside.
- Simulated data such as cookie weights is a teaching model, not real data.

Author: Ahn Sangsun · produced with AI assistance

License: _to be filled in once decided_

---

<a id="zh"></a>

# 点估计与置信区间 —— 用实验室的秤估计总体均值

**2. 统计推断 · 2.1.a** 解说页面

> 只称了100块饼干，能对1万块饼干的平均重量说到什么程度？

页面地址：https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html

这是一个交互式解说页面，与博士、助手、果蝇研究员、算盘宝四个角色一起亲自抽取样本，学习点估计、样本均值的分布和置信区间。

## 语言

本系列提供韩语原版及6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，会切换到该语言版本。若直接通过译文地址访问，则直接打开。
- 在网址末尾添加`?lang=en`等形式，可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## 本页可做什么

| 板块 | 内容 | 可亲自操作的实验 |
|---|---|---|
| ① 总体、样本与统计量 | 参数是未知的值，统计量是计算得到的值 | 在1万块饼干直方图上放置样本 |
| ② 点估计 | 总体均值 ≈ 样本均值，样本方差为何除以n − 1 | 重复点估计，比较方差的除法（2,000次） |
| ③ 样本均值的分布 | 标准误 σ/√n | 堆积100个样本均值 |
| ④ 置信区间 | x̄ ± z·σ/√n，置信水平90·95·99% | 构造100个区间，套圈 |
| 对决 | 置信水平是否越高越好？（95% vs 99%） | 通过200次重复计算决定胜负 |

包含确认测验10题、术语气泡、知识索引，以及本体·文献包（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP）。

## 文件

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- 无需服务器、安装或外部库。唯一的外部请求是字体（IBM Plex Sans KR）。
- 下载`index.html`后双击即可直接打开。

## 通过GitHub Pages公开

1. 将仓库`statistics_note_ch04_Statistical-Estimation_01_a`中的本文件夹所有文件上传，同时上传`.nojekyll`（隐藏文件）。
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. 在仓库 **Settings → Pages** 中，将Source设为 **Deploy from a branch**，Branch选择 **main / (root)**，然后点击Save。
3. 1~2分钟后可通过上方页面地址打开。

## 引用本页

安相善（2026）。点估计与置信区间——用实验室的秤估计总体均值。AI实验室解说仪表板 2.1.a，v1.0。https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html

## 出处与标注

- 主要资料：讲义「2.1.a 统计推断：点估计与置信区间」（Notion，mrobo2016）
- 置信区间解释：Neyman, J.（1937）。*Philosophical Transactions of the Royal Society of London. Series A*。DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- 角色插图：adminmrobo/fruitfly-lab-expressions（提交 ea5da3f）。已嵌入页面，不从外部加载。
- 饼干重量等模拟数据为说明用模型，并非真实数据。

作者：安相善 · AI辅助制作

许可：_确定后填写_

---

<a id="ja"></a>

# 点推定と信頼区間 — 研究室の秤で母平均をつかむ

**2. 統計的推定 · 2.1.a** 解説ページ

> お菓子100個だけ量って、1万個の平均重量をどこまで言えるだろう?

ページのアドレス: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html

博士・ハル・ショウジョウバエ研究員・アバボットの4人と一緒に標本を実際に抜きながら、点推定・標本平均の分布・信頼区間を学ぶインタラクティブ解説ページです。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## このページでやること

| 欄 | 内容 | 自分で動かして試す実験 |
|---|---|---|
| ① 母集団・標本・統計量 | 母数はわからない値、統計量は計算した値 | お菓子1万個のヒストグラムの上に標本をのせる |
| ② 点推定 | 母平均 ≈ 標本平均、標本分散をn − 1で割る理由 | 点推定を繰り返し、分散の割り方を比べる (2,000回) |
| ③ 標本平均の分布 | 標準誤差 σ/√n | 標本平均を100個積む |
| ④ 信頼区間 | x̄ ± z·σ/√n、信頼水準 90・95・99% | 信頼区間を100個作る、輪投げ |
| 対決 | 信頼水準は高いほどよいか? (95% vs 99%) | 200回の繰り返し計算で勝敗を決める |

確認クイズ10問、用語の吹き出し、知識索引、オントロジー・書誌パッケージ(JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS のZIP)が入っています。

## ファイル

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- サーバー、インストール、外部ライブラリは不要です。外部への通信はフォント(IBM Plex Sans KR)1つだけです。
- `index.html` をダウンロードしてダブルクリックすれば、そのまま開けます。

## GitHub Pagesで公開する

1. リポジトリ `statistics_note_ch04_Statistical-Estimation_01_a` にこのフォルダのファイルをすべてアップロードします。`.nojekyll`(隠しファイル)も一緒にアップロードします。
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. リポジトリの **Settings → Pages** で、Source を **Deploy from a branch**、Branch を **main / (root)** に選び、Save を押します。
3. 1〜2分後に上のページアドレスで開けます。

## このページを引用する

アン・サンソン(2026). 点推定と信頼区間 — 研究室の秤で母平均をつかむ. AI研究室 解説ダッシュボード 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html

## 出典と表示

- 主な資料: 講義ノート「2.1.a 統計的推定 : 点推定と信頼区間」(Notion, mrobo2016)
- 信頼区間の解釈: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- キャラクター画像: adminmrobo/fruitfly-lab-expressions (コミット ea5da3f)。ページ内に組み込んでいるため、外部から読み込みません。
- お菓子の重量などのシミュレーションデータは説明用のモデルです。実際のデータではありません。

著者: アン・サンソン · AI補助による制作

ライセンス: _決まったら記入すること_

---

<a id="uz"></a>

# Nuqtaviy baho va ishonch oraligʻi — laboratoriya tarozisi bilan populyatsiya oʻrtachasini topish

**2. Statistik baholash · 2.1.a** tushuntirish sahifasi

> Faqat 100 ta pechenye tortib, 10 000 ta pechenyening oʻrtacha ogʻirligi haqida qayergacha gapira olamiz?

Sahifa manzili: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html

Doktor, Yordamchi, meva pashshasi tadqiqotchisi va AbaBot bilan birga namuna olib, nuqtaviy baho, namuna oʻrtachasi taqsimoti va ishonch oraligʻini oʻrganadigan interaktiv tushuntirish sahifasi.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variant bilan koʻrish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili bilan kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Bu sahifada nima qilinadi

| Boʻlim | Mazmun | Oʻzingiz ishga tushiradigan tajribalar |
|---|---|---|
| ① Populyatsiya, namuna va statistika | Parametr — nomaʼlum qiymat, statistika — hisoblangan qiymat | 10 000 ta pechenye gistogrammasi ustiga namuna qoʻyish |
| ② Nuqtaviy baho | Populyatsiya oʻrtachasi ≈ namuna oʻrtachasi, dispersiyani n − 1 ga boʻlish sababi | Takroriy nuqta bahosi, dispersiyani bo'lish solishtirishi (2.000 marta) |
| ③ Namuna oʻrtachasi taqsimoti | Standart xato σ/√n | 100 ta namuna oʻrtachasini toʻplash |
| ④ Ishonch oraligʻi | x̄ ± z·σ/√n, ishonch darajasi 90, 95, 99% | 100 ta oraliq tuzish, halqa tashlash |
| Bellashuv | Ishonch darajasi qanchalik yuqori boʻlsa yaxshimi? (95% va 99%) | 200 marta takroriy hisoblash orqali gʻalaba aniqlanadi |

10 ta tekshiruv savoli, atamalar izohi, bilimlar indeksi va ontologiya/bibliografiya toʻplami (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP) mavjud.

## Fayllar

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Server, oʻrnatish yoki tashqi kutubxona kerak emas. Tashqi soʻrov faqat shrift (IBM Plex Sans KR) uchun.
- `index.html` ni yuklab olib ikki marta bosish bilan ham ochiladi.

## GitHub Pages orqali ochiq qilish

1. `statistics_note_ch04_Statistical-Estimation_01_a` omboriga bu papkaning hamma fayllarini yuklang. `.nojekyll` (yashirin fayl) ham kiradi.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. Ombor **Settings → Pages** boʻlimida Source ni **Deploy from a branch**, Branch ni **main / (root)** qilib Save bosing.
3. 1–2 daqiqadan keyin yuqoridagi sahifa manzilida ochiladi.

## Bu sahifani iqtibos keltirish

Ahn Sangsun (2026). Nuqtaviy baho va ishonch oraligʻi — laboratoriya tarozisi bilan populyatsiya oʻrtachasini topish. AI laboratoriyasi tushuntirish paneli 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html

## Manbalar va koʻrsatish

- Asosiy manba: ma'ruza konspekti «2.1.a Statistik baholash: nuqtaviy baho va ishonch oraligʻi» (Notion, mrobo2016)
- Ishonch oraligʻini talqin qilish: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Personaj rasmlari: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Sahifa ichiga joylashtirilgan, tashqaridan yuklanmaydi.
- Pechenye ogʻirligi kabi simulyatsiya maʼlumotlari tushuntirish modeli. Haqiqiy maʼlumot emas.

Muallif: Ahn Sangsun · AI yordamida tayyorlangan

Litsenziya: _tayyor boʻlganda yozing_

---

<a id="ru"></a>

# Точечная оценка и доверительный интервал — оцениваем среднее генеральной совокупности на весах лаборатории

Страница пояснений **2. Статистическое оценивание · 2.1.a**

> Если взвесить только 100 печений, что можно сказать о среднем весе 10 000 печений?

Адрес страницы: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html

Интерактивная страница-пояснение, где вместе с Доктором, ассистентом, исследователем-дрозофилой и АбаБотом вы сами берёте выборки и изучаете точечную оценку, распределение выборочного среднего и доверительный интервал.

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в меню вверху выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на этом языке. Если вы зашли по адресу перевода, он откроется сразу.
- Добавьте в конце адреса `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Что делается на этой странице

| Шаг | Содержание | Опыты, которые можно запустить самим |
|---|---|---|
| ① Генеральная совокупность, выборка, статистика | Параметр неизвестен, статистика вычислена | Наложить выборку на гистограмму 10 000 печений |
| ② Точечная оценка | Генеральное среднее ≈ выборочное среднее, почему делим на n − 1 | Повторная точечная оценка, сравнение деления на дисперсию (2 000 раз) |
| ③ Распределение выборочного среднего | Стандартная ошибка σ/√n | Накопить 100 выборочных средних |
| ④ Доверительный интервал | x̄ ± z·σ/√n, уровни доверия 90, 95 и 99% | Построить 100 интервалов, бросать кольца |
| Поединок | Чем выше уровень доверия, тем лучше? (95% против 99%) | Победитель определяется по 200 повторам вычислений |

Включены: 10 вопросов проверочного теста, всплывающие пояснения терминов, указатель знаний и пакет онтологии и библиографии (ZIP с JSON-LD, Turtle, CSV, CSL-JSON, BibTeX и RIS).

## Файлы

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Не требуется сервер, установка или внешние библиотеки. Внешний запрос только один — шрифт (IBM Plex Sans KR).
- Можно скачать `index.html` и открыть двойным щелчком.

## Публикация на GitHub Pages

1. Загрузите файлы этой папки в репозиторий `statistics_note_ch04_Statistical-Estimation_01_a`, включая `.nojekyll` (скрытый файл).
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. В репозитории откройте **Settings → Pages**, в Source выберите **Deploy from a branch**, в Branch — **main / (root)** и нажмите Save.
3. Через 1–2 минуты страница откроется по адресу выше.

## Процитировать эту страницу

Ан Сансун (2026). Точечная оценка и доверительный интервал — оценка среднего генеральной совокупности лабораторными весами. Пояснения AI-лаборатории 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html

## Источники и указания

- Основной материал: конспект лекции «2.1.a Статистическая оценка: точечная оценка и доверительные интервалы» (Notion, mrobo2016)
- Интерпретация доверительного интервала: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Изображения персонажей: adminmrobo/fruitfly-lab-expressions (коммит ea5da3f). Они встроены в страницу и не загружаются извне.
- Данные симуляции, включая вес печений, — модельные данные для объяснения, а не реальные данные.

Автор: Ан Сансун · создано с помощью ИИ

Лицензия: _указать, когда будет определена_

---

<a id="vi"></a>

# Ước lượng điểm và khoảng tin cậy — bắt trung bình tổng thể bằng cân phòng thí nghiệm

Trang giải thích **2. Ước lượng thống kê · 2.1.a**

> Chỉ cân 100 cái bánh quy, vậy có thể nói gì về khối lượng trung bình của 10.000 cái?

Địa chỉ trang: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html

Trang giải thích tương tác: cùng bốn nhân vật Tiến sĩ, Haru, Ruồi giấm và AbaBot lấy mẫu trực tiếp để học ước lượng điểm, phân phối trung bình mẫu và khoảng tin cậy.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc banner 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Mở xem |
|---|---|---|
| 한국어 | `index.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung trang này

| Ô | Nội dung | Thí nghiệm bạn tự chạy |
|---|---|---|
| ① Tổng thể · mẫu · thống kê | Tham số là giá trị chưa biết, thống kê là giá trị đã tính | Đặt mẫu lên biểu đồ 10.000 cái bánh quy |
| ② Ước lượng điểm | Trung bình tổng thể ≈ trung bình mẫu; vì sao phương sai mẫu chia cho n − 1 | So sánh ước lượng điểm lặp lại và chia phương sai (2.000 lần) |
| ③ Phân bố trung bình mẫu | Sai số chuẩn σ/√n | Gom 100 trung bình mẫu |
| ④ Khoảng tin cậy | x̄ ± z·σ/√n, mức tin cậy 90, 95, 99% | Tạo 100 khoảng tin cậy, ném vòng |
| Thử thách | Mức tin cậy càng cao càng tốt sao? (95% vs 99%) | Quyết định thắng thua bằng 200 lần tính lặp lại |

Trang có 10 câu kiểm tra, bong bóng giải thích thuật ngữ, chỉ mục tri thức và gói bản thể học · thư mục (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP).

## Tệp

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Không cần máy chủ, cài đặt hay thư viện ngoài. Chỉ có một yêu cầu bên ngoài: phông chữ (IBM Plex Sans KR).
- Tải `index.html` về và nhấp đúp là mở được ngay.

## Công bố bằng GitHub Pages

1. Tải toàn bộ tệp trong thư mục này lên kho `statistics_note_ch04_Statistical-Estimation_01_a`. Cũng tải lên `.nojekyll` (tệp ẩn).
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. Vào **Settings → Pages** của kho, chọn Source là **Deploy from a branch**, Branch là **main / (root)** rồi Save.
3. Sau 1–2 phút sẽ mở được ở địa chỉ trang trên.

## Trích dẫn trang này

Ahn Sangsun (2026). Ước lượng điểm và khoảng tin cậy — dùng cân phòng thí nghiệm để ước lượng trung bình tổng thể. Bảng giải thích Phòng thí nghiệm AI 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html

## Nguồn và ghi công

- Tài liệu chính: ghi chú bài giảng 「2.1.a Ước lượng thống kê: ước lượng điểm và khoảng tin cậy」 (Notion, mrobo2016)
- Diễn giải khoảng tin cậy: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Hình nhân vật: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Đã đưa vào trong trang nên không tải từ bên ngoài.
- Dữ liệu mô phỏng như khối lượng bánh là mô hình minh họa, không phải dữ liệu thực.

Tác giả: Ahn Sangsun · có hỗ trợ bởi AI

Giấy phép: _ghi khi đã quyết định_

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 点推定と信頼区間 — 研究室の秤で母平均をつかむ

**2. 統計的推定 · 2.1.a** 解説ページ

> お菓子100個だけ量って、1万個の平均重量をどこまで言えるだろう?

ページのアドレス: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html

博士・ハル・ショウジョウバエ研究員・アバボットの4人と一緒に標本を実際に抜きながら、点推定・標本平均の分布・信頼区間を学ぶインタラクティブ解説ページです。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## このページでやること

| 欄 | 内容 | 自分で動かして試す実験 |
|---|---|---|
| ① 母集団・標本・統計量 | 母数はわからない値、統計量は計算した値 | お菓子1万個のヒストグラムの上に標本をのせる |
| ② 点推定 | 母平均 ≈ 標本平均、標本分散をn − 1で割る理由 | 点推定を繰り返し、分散の割り方を比べる (2,000回) |
| ③ 標本平均の分布 | 標準誤差 σ/√n | 標本平均を100個積む |
| ④ 信頼区間 | x̄ ± z·σ/√n、信頼水準 90・95・99% | 信頼区間を100個作る、輪投げ |
| 対決 | 信頼水準は高いほどよいか? (95% vs 99%) | 200回の繰り返し計算で勝敗を決める |

確認クイズ10問、用語の吹き出し、知識索引、オントロジー・書誌パッケージ(JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS のZIP)が入っています。

## ファイル

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- サーバー、インストール、外部ライブラリは不要です。外部への通信はフォント(IBM Plex Sans KR)1つだけです。
- `index.html` をダウンロードしてダブルクリックすれば、そのまま開けます。

## GitHub Pagesで公開する

1. リポジトリ `statistics_note_ch04_Statistical-Estimation_01_a` にこのフォルダのファイルをすべてアップロードします。`.nojekyll`(隠しファイル)も一緒にアップロードします。
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. リポジトリの **Settings → Pages** で、Source を **Deploy from a branch**、Branch を **main / (root)** に選び、Save を押します。
3. 1〜2分後に上のページアドレスで開けます。

## このページを引用する

アン・サンソン(2026). 点推定と信頼区間 — 研究室の秤で母平均をつかむ. AI研究室 解説ダッシュボード 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html

## 出典と表示

- 主な資料: 講義ノート「2.1.a 統計的推定 : 点推定と信頼区間」(Notion, mrobo2016)
- 信頼区間の解釈: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- キャラクター画像: adminmrobo/fruitfly-lab-expressions (コミット ea5da3f)。ページ内に組み込んでいるため、外部から読み込みません。
- お菓子の重量などのシミュレーションデータは説明用のモデルです。実際のデータではありません。

著者: アン・サンソン · AI補助による制作

ライセンス: _決まったら記入すること_

---

<a id="en"></a>

# Point estimates and confidence intervals — estimating the population mean with the lab scale

**2. Statistical Estimation · 2.1.a** explainer page

> If we weigh only 100 cookies, how far can we say the average weight of 10,000 cookies is known?

Page address: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html

An interactive explainer page where you draw samples yourself, alongside four characters (the Doctor, Haru, the Fruit Fly Researcher, and AbaBot), to learn point estimation, the distribution of sample means, and confidence intervals.

## Language

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if the browser language is supported, it moves you to that language version. Opening a translated address opens it as is.
- Append something like `?lang=en` to the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## What this page does

| Section | Content | Experiments you can run |
|---|---|---|
| ① Population, sample, and statistic | A parameter is an unknown value; a statistic is a computed value | Place a sample on the 10,000-cookie histogram |
| ② Point estimation | Population mean ≈ sample mean; why the sample variance divides by n − 1 | Repeated point estimation, comparing division by n and n−1 (2,000 times) |
| ③ Distribution of sample means | Standard error σ/√n | Stack 100 sample means |
| ④ Confidence intervals | x̄ ± z·σ/√n, confidence levels 90, 95, 99% | Build 100 intervals and try ring toss |
| Showdown | Is a higher confidence level always better? (95% vs 99%) | Decided by 200 repeated calculations |

Includes a 10-question check quiz, term tooltips, a knowledge index, and an ontology & bibliography package (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, and RIS ZIP).

## Files

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- No server, installation, or external libraries are needed. The only external request is the font (IBM Plex Sans KR).
- You can download `index.html` and double-click to open it directly.

## Publishing with GitHub Pages

1. Upload all files in this folder to the repository `statistics_note_ch04_Statistical-Estimation_01_a`, including the hidden `.nojekyll` file.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. In the repository's **Settings → Pages**, set Source to **Deploy from a branch**, choose Branch **main / (root)**, and press Save.
3. After 1–2 minutes it will open at the page address above.

## Cite this page

Ahn Sangsun (2026). Point estimates and confidence intervals — estimating the population mean with the lab scale. AI Lab Explainer Dashboard 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html

## Sources and attribution

- Main source: lecture note "2.1.a Statistical Estimation: Point Estimation and Confidence Intervals" (Notion, mrobo2016)
- Confidence interval interpretation: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Character images: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Embedded in the page, so nothing is loaded from outside.
- Simulated data such as cookie weights is a teaching model, not real data.

Author: Ahn Sangsun · produced with AI assistance

License: _to be filled in once decided_

---

<a id="zh"></a>

# 点估计与置信区间 —— 用实验室的秤估计总体均值

**2. 统计推断 · 2.1.a** 解说页面

> 只称了100块饼干，能对1万块饼干的平均重量说到什么程度？

页面地址：https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html

这是一个交互式解说页面，与博士、助手、果蝇研究员、算盘宝四个角色一起亲自抽取样本，学习点估计、样本均值的分布和置信区间。

## 语言

本系列提供韩语原版及6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，会切换到该语言版本。若直接通过译文地址访问，则直接打开。
- 在网址末尾添加`?lang=en`等形式，可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## 本页可做什么

| 板块 | 内容 | 可亲自操作的实验 |
|---|---|---|
| ① 总体、样本与统计量 | 参数是未知的值，统计量是计算得到的值 | 在1万块饼干直方图上放置样本 |
| ② 点估计 | 总体均值 ≈ 样本均值，样本方差为何除以n − 1 | 重复点估计，比较方差的除法（2,000次） |
| ③ 样本均值的分布 | 标准误 σ/√n | 堆积100个样本均值 |
| ④ 置信区间 | x̄ ± z·σ/√n，置信水平90·95·99% | 构造100个区间，套圈 |
| 对决 | 置信水平是否越高越好？（95% vs 99%） | 通过200次重复计算决定胜负 |

包含确认测验10题、术语气泡、知识索引，以及本体·文献包（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP）。

## 文件

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- 无需服务器、安装或外部库。唯一的外部请求是字体（IBM Plex Sans KR）。
- 下载`index.html`后双击即可直接打开。

## 通过GitHub Pages公开

1. 将仓库`statistics_note_ch04_Statistical-Estimation_01_a`中的本文件夹所有文件上传，同时上传`.nojekyll`（隐藏文件）。
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. 在仓库 **Settings → Pages** 中，将Source设为 **Deploy from a branch**，Branch选择 **main / (root)**，然后点击Save。
3. 1~2分钟后可通过上方页面地址打开。

## 引用本页

安相善（2026）。点估计与置信区间——用实验室的秤估计总体均值。AI实验室解说仪表板 2.1.a，v1.0。https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html

## 出处与标注

- 主要资料：讲义「2.1.a 统计推断：点估计与置信区间」（Notion，mrobo2016）
- 置信区间解释：Neyman, J.（1937）。*Philosophical Transactions of the Royal Society of London. Series A*。DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- 角色插图：adminmrobo/fruitfly-lab-expressions（提交 ea5da3f）。已嵌入页面，不从外部加载。
- 饼干重量等模拟数据为说明用模型，并非真实数据。

作者：安相善 · AI辅助制作

许可：_确定后填写_

---

<a id="ja"></a>

# 点推定と信頼区間 — 研究室の秤で母平均をつかむ

**2. 統計的推定 · 2.1.a** 解説ページ

> お菓子100個だけ量って、1万個の平均重量をどこまで言えるだろう?

ページのアドレス: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html

博士・ハル・ショウジョウバエ研究員・アバボットの4人と一緒に標本を実際に抜きながら、点推定・標本平均の分布・信頼区間を学ぶインタラクティブ解説ページです。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## このページでやること

| 欄 | 内容 | 自分で動かして試す実験 |
|---|---|---|
| ① 母集団・標本・統計量 | 母数はわからない値、統計量は計算した値 | お菓子1万個のヒストグラムの上に標本をのせる |
| ② 点推定 | 母平均 ≈ 標本平均、標本分散をn − 1で割る理由 | 点推定を繰り返し、分散の割り方を比べる (2,000回) |
| ③ 標本平均の分布 | 標準誤差 σ/√n | 標本平均を100個積む |
| ④ 信頼区間 | x̄ ± z·σ/√n、信頼水準 90・95・99% | 信頼区間を100個作る、輪投げ |
| 対決 | 信頼水準は高いほどよいか? (95% vs 99%) | 200回の繰り返し計算で勝敗を決める |

確認クイズ10問、用語の吹き出し、知識索引、オントロジー・書誌パッケージ(JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS のZIP)が入っています。

## ファイル

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- サーバー、インストール、外部ライブラリは不要です。外部への通信はフォント(IBM Plex Sans KR)1つだけです。
- `index.html` をダウンロードしてダブルクリックすれば、そのまま開けます。

## GitHub Pagesで公開する

1. リポジトリ `statistics_note_ch04_Statistical-Estimation_01_a` にこのフォルダのファイルをすべてアップロードします。`.nojekyll`(隠しファイル)も一緒にアップロードします。
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. リポジトリの **Settings → Pages** で、Source を **Deploy from a branch**、Branch を **main / (root)** に選び、Save を押します。
3. 1〜2分後に上のページアドレスで開けます。

## このページを引用する

アン・サンソン(2026). 点推定と信頼区間 — 研究室の秤で母平均をつかむ. AI研究室 解説ダッシュボード 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html

## 出典と表示

- 主な資料: 講義ノート「2.1.a 統計的推定 : 点推定と信頼区間」(Notion, mrobo2016)
- 信頼区間の解釈: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- キャラクター画像: adminmrobo/fruitfly-lab-expressions (コミット ea5da3f)。ページ内に組み込んでいるため、外部から読み込みません。
- お菓子の重量などのシミュレーションデータは説明用のモデルです。実際のデータではありません。

著者: アン・サンソン · AI補助による制作

ライセンス: _決まったら記入すること_

---

<a id="uz"></a>

# Nuqtaviy baho va ishonch oraligʻi — laboratoriya tarozisi bilan populyatsiya oʻrtachasini topish

**2. Statistik baholash · 2.1.a** tushuntirish sahifasi

> Faqat 100 ta pechenye tortib, 10 000 ta pechenyening oʻrtacha ogʻirligi haqida qayergacha gapira olamiz?

Sahifa manzili: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html

Doktor, Yordamchi, meva pashshasi tadqiqotchisi va AbaBot bilan birga namuna olib, nuqtaviy baho, namuna oʻrtachasi taqsimoti va ishonch oraligʻini oʻrganadigan interaktiv tushuntirish sahifasi.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variant bilan koʻrish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili bilan kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Bu sahifada nima qilinadi

| Boʻlim | Mazmun | Oʻzingiz ishga tushiradigan tajribalar |
|---|---|---|
| ① Populyatsiya, namuna va statistika | Parametr — nomaʼlum qiymat, statistika — hisoblangan qiymat | 10 000 ta pechenye gistogrammasi ustiga namuna qoʻyish |
| ② Nuqtaviy baho | Populyatsiya oʻrtachasi ≈ namuna oʻrtachasi, dispersiyani n − 1 ga boʻlish sababi | Takroriy nuqta bahosi, dispersiyani bo'lish solishtirishi (2.000 marta) |
| ③ Namuna oʻrtachasi taqsimoti | Standart xato σ/√n | 100 ta namuna oʻrtachasini toʻplash |
| ④ Ishonch oraligʻi | x̄ ± z·σ/√n, ishonch darajasi 90, 95, 99% | 100 ta oraliq tuzish, halqa tashlash |
| Bellashuv | Ishonch darajasi qanchalik yuqori boʻlsa yaxshimi? (95% va 99%) | 200 marta takroriy hisoblash orqali gʻalaba aniqlanadi |

10 ta tekshiruv savoli, atamalar izohi, bilimlar indeksi va ontologiya/bibliografiya toʻplami (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP) mavjud.

## Fayllar

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Server, oʻrnatish yoki tashqi kutubxona kerak emas. Tashqi soʻrov faqat shrift (IBM Plex Sans KR) uchun.
- `index.html` ni yuklab olib ikki marta bosish bilan ham ochiladi.

## GitHub Pages orqali ochiq qilish

1. `statistics_note_ch04_Statistical-Estimation_01_a` omboriga bu papkaning hamma fayllarini yuklang. `.nojekyll` (yashirin fayl) ham kiradi.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. Ombor **Settings → Pages** boʻlimida Source ni **Deploy from a branch**, Branch ni **main / (root)** qilib Save bosing.
3. 1–2 daqiqadan keyin yuqoridagi sahifa manzilida ochiladi.

## Bu sahifani iqtibos keltirish

Ahn Sangsun (2026). Nuqtaviy baho va ishonch oraligʻi — laboratoriya tarozisi bilan populyatsiya oʻrtachasini topish. AI laboratoriyasi tushuntirish paneli 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html

## Manbalar va koʻrsatish

- Asosiy manba: ma'ruza konspekti «2.1.a Statistik baholash: nuqtaviy baho va ishonch oraligʻi» (Notion, mrobo2016)
- Ishonch oraligʻini talqin qilish: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Personaj rasmlari: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Sahifa ichiga joylashtirilgan, tashqaridan yuklanmaydi.
- Pechenye ogʻirligi kabi simulyatsiya maʼlumotlari tushuntirish modeli. Haqiqiy maʼlumot emas.

Muallif: Ahn Sangsun · AI yordamida tayyorlangan

Litsenziya: _tayyor boʻlganda yozing_

---

<a id="ru"></a>

# Точечная оценка и доверительный интервал — оцениваем среднее генеральной совокупности на весах лаборатории

Страница пояснений **2. Статистическое оценивание · 2.1.a**

> Если взвесить только 100 печений, что можно сказать о среднем весе 10 000 печений?

Адрес страницы: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html

Интерактивная страница-пояснение, где вместе с Доктором, ассистентом, исследователем-дрозофилой и АбаБотом вы сами берёте выборки и изучаете точечную оценку, распределение выборочного среднего и доверительный интервал.

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в меню вверху выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на этом языке. Если вы зашли по адресу перевода, он откроется сразу.
- Добавьте в конце адреса `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Что делается на этой странице

| Шаг | Содержание | Опыты, которые можно запустить самим |
|---|---|---|
| ① Генеральная совокупность, выборка, статистика | Параметр неизвестен, статистика вычислена | Наложить выборку на гистограмму 10 000 печений |
| ② Точечная оценка | Генеральное среднее ≈ выборочное среднее, почему делим на n − 1 | Повторная точечная оценка, сравнение деления на дисперсию (2 000 раз) |
| ③ Распределение выборочного среднего | Стандартная ошибка σ/√n | Накопить 100 выборочных средних |
| ④ Доверительный интервал | x̄ ± z·σ/√n, уровни доверия 90, 95 и 99% | Построить 100 интервалов, бросать кольца |
| Поединок | Чем выше уровень доверия, тем лучше? (95% против 99%) | Победитель определяется по 200 повторам вычислений |

Включены: 10 вопросов проверочного теста, всплывающие пояснения терминов, указатель знаний и пакет онтологии и библиографии (ZIP с JSON-LD, Turtle, CSV, CSL-JSON, BibTeX и RIS).

## Файлы

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Не требуется сервер, установка или внешние библиотеки. Внешний запрос только один — шрифт (IBM Plex Sans KR).
- Можно скачать `index.html` и открыть двойным щелчком.

## Публикация на GitHub Pages

1. Загрузите файлы этой папки в репозиторий `statistics_note_ch04_Statistical-Estimation_01_a`, включая `.nojekyll` (скрытый файл).
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. В репозитории откройте **Settings → Pages**, в Source выберите **Deploy from a branch**, в Branch — **main / (root)** и нажмите Save.
3. Через 1–2 минуты страница откроется по адресу выше.

## Процитировать эту страницу

Ан Сансун (2026). Точечная оценка и доверительный интервал — оценка среднего генеральной совокупности лабораторными весами. Пояснения AI-лаборатории 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html

## Источники и указания

- Основной материал: конспект лекции «2.1.a Статистическая оценка: точечная оценка и доверительные интервалы» (Notion, mrobo2016)
- Интерпретация доверительного интервала: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Изображения персонажей: adminmrobo/fruitfly-lab-expressions (коммит ea5da3f). Они встроены в страницу и не загружаются извне.
- Данные симуляции, включая вес печений, — модельные данные для объяснения, а не реальные данные.

Автор: Ан Сансун · создано с помощью ИИ

Лицензия: _указать, когда будет определена_

---

<a id="vi"></a>

# Ước lượng điểm và khoảng tin cậy — bắt trung bình tổng thể bằng cân phòng thí nghiệm

Trang giải thích **2. Ước lượng thống kê · 2.1.a**

> Chỉ cân 100 cái bánh quy, vậy có thể nói gì về khối lượng trung bình của 10.000 cái?

Địa chỉ trang: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html

Trang giải thích tương tác: cùng bốn nhân vật Tiến sĩ, Haru, Ruồi giấm và AbaBot lấy mẫu trực tiếp để học ước lượng điểm, phân phối trung bình mẫu và khoảng tin cậy.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc banner 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Mở xem |
|---|---|---|
| 한국어 | `index.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung trang này

| Ô | Nội dung | Thí nghiệm bạn tự chạy |
|---|---|---|
| ① Tổng thể · mẫu · thống kê | Tham số là giá trị chưa biết, thống kê là giá trị đã tính | Đặt mẫu lên biểu đồ 10.000 cái bánh quy |
| ② Ước lượng điểm | Trung bình tổng thể ≈ trung bình mẫu; vì sao phương sai mẫu chia cho n − 1 | So sánh ước lượng điểm lặp lại và chia phương sai (2.000 lần) |
| ③ Phân bố trung bình mẫu | Sai số chuẩn σ/√n | Gom 100 trung bình mẫu |
| ④ Khoảng tin cậy | x̄ ± z·σ/√n, mức tin cậy 90, 95, 99% | Tạo 100 khoảng tin cậy, ném vòng |
| Thử thách | Mức tin cậy càng cao càng tốt sao? (95% vs 99%) | Quyết định thắng thua bằng 200 lần tính lặp lại |

Trang có 10 câu kiểm tra, bong bóng giải thích thuật ngữ, chỉ mục tri thức và gói bản thể học · thư mục (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP).

## Tệp

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Không cần máy chủ, cài đặt hay thư viện ngoài. Chỉ có một yêu cầu bên ngoài: phông chữ (IBM Plex Sans KR).
- Tải `index.html` về và nhấp đúp là mở được ngay.

## Công bố bằng GitHub Pages

1. Tải toàn bộ tệp trong thư mục này lên kho `statistics_note_ch04_Statistical-Estimation_01_a`. Cũng tải lên `.nojekyll` (tệp ẩn).
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. Vào **Settings → Pages** của kho, chọn Source là **Deploy from a branch**, Branch là **main / (root)** rồi Save.
3. Sau 1–2 phút sẽ mở được ở địa chỉ trang trên.

## Trích dẫn trang này

Ahn Sangsun (2026). Ước lượng điểm và khoảng tin cậy — dùng cân phòng thí nghiệm để ước lượng trung bình tổng thể. Bảng giải thích Phòng thí nghiệm AI 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html

## Nguồn và ghi công

- Tài liệu chính: ghi chú bài giảng 「2.1.a Ước lượng thống kê: ước lượng điểm và khoảng tin cậy」 (Notion, mrobo2016)
- Diễn giải khoảng tin cậy: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Hình nhân vật: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Đã đưa vào trong trang nên không tải từ bên ngoài.
- Dữ liệu mô phỏng như khối lượng bánh là mô hình minh họa, không phải dữ liệu thực.

Tác giả: Ahn Sangsun · có hỗ trợ bởi AI

Giấy phép: _ghi khi đã quyết định_

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Nuqtaviy baho va ishonch oraligʻi — laboratoriya tarozisi bilan populyatsiya oʻrtachasini topish

**2. Statistik baholash · 2.1.a** tushuntirish sahifasi

> Faqat 100 ta pechenye tortib, 10 000 ta pechenyening oʻrtacha ogʻirligi haqida qayergacha gapira olamiz?

Sahifa manzili: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html

Doktor, Yordamchi, meva pashshasi tadqiqotchisi va AbaBot bilan birga namuna olib, nuqtaviy baho, namuna oʻrtachasi taqsimoti va ishonch oraligʻini oʻrganadigan interaktiv tushuntirish sahifasi.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variant bilan koʻrish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili bilan kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Bu sahifada nima qilinadi

| Boʻlim | Mazmun | Oʻzingiz ishga tushiradigan tajribalar |
|---|---|---|
| ① Populyatsiya, namuna va statistika | Parametr — nomaʼlum qiymat, statistika — hisoblangan qiymat | 10 000 ta pechenye gistogrammasi ustiga namuna qoʻyish |
| ② Nuqtaviy baho | Populyatsiya oʻrtachasi ≈ namuna oʻrtachasi, dispersiyani n − 1 ga boʻlish sababi | Takroriy nuqta bahosi, dispersiyani bo'lish solishtirishi (2.000 marta) |
| ③ Namuna oʻrtachasi taqsimoti | Standart xato σ/√n | 100 ta namuna oʻrtachasini toʻplash |
| ④ Ishonch oraligʻi | x̄ ± z·σ/√n, ishonch darajasi 90, 95, 99% | 100 ta oraliq tuzish, halqa tashlash |
| Bellashuv | Ishonch darajasi qanchalik yuqori boʻlsa yaxshimi? (95% va 99%) | 200 marta takroriy hisoblash orqali gʻalaba aniqlanadi |

10 ta tekshiruv savoli, atamalar izohi, bilimlar indeksi va ontologiya/bibliografiya toʻplami (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP) mavjud.

## Fayllar

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Server, oʻrnatish yoki tashqi kutubxona kerak emas. Tashqi soʻrov faqat shrift (IBM Plex Sans KR) uchun.
- `index.html` ni yuklab olib ikki marta bosish bilan ham ochiladi.

## GitHub Pages orqali ochiq qilish

1. `statistics_note_ch04_Statistical-Estimation_01_a` omboriga bu papkaning hamma fayllarini yuklang. `.nojekyll` (yashirin fayl) ham kiradi.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. Ombor **Settings → Pages** boʻlimida Source ni **Deploy from a branch**, Branch ni **main / (root)** qilib Save bosing.
3. 1–2 daqiqadan keyin yuqoridagi sahifa manzilida ochiladi.

## Bu sahifani iqtibos keltirish

Ahn Sangsun (2026). Nuqtaviy baho va ishonch oraligʻi — laboratoriya tarozisi bilan populyatsiya oʻrtachasini topish. AI laboratoriyasi tushuntirish paneli 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html

## Manbalar va koʻrsatish

- Asosiy manba: ma'ruza konspekti «2.1.a Statistik baholash: nuqtaviy baho va ishonch oraligʻi» (Notion, mrobo2016)
- Ishonch oraligʻini talqin qilish: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Personaj rasmlari: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Sahifa ichiga joylashtirilgan, tashqaridan yuklanmaydi.
- Pechenye ogʻirligi kabi simulyatsiya maʼlumotlari tushuntirish modeli. Haqiqiy maʼlumot emas.

Muallif: Ahn Sangsun · AI yordamida tayyorlangan

Litsenziya: _tayyor boʻlganda yozing_

---

<a id="en"></a>

# Point estimates and confidence intervals — estimating the population mean with the lab scale

**2. Statistical Estimation · 2.1.a** explainer page

> If we weigh only 100 cookies, how far can we say the average weight of 10,000 cookies is known?

Page address: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html

An interactive explainer page where you draw samples yourself, alongside four characters (the Doctor, Haru, the Fruit Fly Researcher, and AbaBot), to learn point estimation, the distribution of sample means, and confidence intervals.

## Language

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if the browser language is supported, it moves you to that language version. Opening a translated address opens it as is.
- Append something like `?lang=en` to the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## What this page does

| Section | Content | Experiments you can run |
|---|---|---|
| ① Population, sample, and statistic | A parameter is an unknown value; a statistic is a computed value | Place a sample on the 10,000-cookie histogram |
| ② Point estimation | Population mean ≈ sample mean; why the sample variance divides by n − 1 | Repeated point estimation, comparing division by n and n−1 (2,000 times) |
| ③ Distribution of sample means | Standard error σ/√n | Stack 100 sample means |
| ④ Confidence intervals | x̄ ± z·σ/√n, confidence levels 90, 95, 99% | Build 100 intervals and try ring toss |
| Showdown | Is a higher confidence level always better? (95% vs 99%) | Decided by 200 repeated calculations |

Includes a 10-question check quiz, term tooltips, a knowledge index, and an ontology & bibliography package (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, and RIS ZIP).

## Files

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- No server, installation, or external libraries are needed. The only external request is the font (IBM Plex Sans KR).
- You can download `index.html` and double-click to open it directly.

## Publishing with GitHub Pages

1. Upload all files in this folder to the repository `statistics_note_ch04_Statistical-Estimation_01_a`, including the hidden `.nojekyll` file.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. In the repository's **Settings → Pages**, set Source to **Deploy from a branch**, choose Branch **main / (root)**, and press Save.
3. After 1–2 minutes it will open at the page address above.

## Cite this page

Ahn Sangsun (2026). Point estimates and confidence intervals — estimating the population mean with the lab scale. AI Lab Explainer Dashboard 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html

## Sources and attribution

- Main source: lecture note "2.1.a Statistical Estimation: Point Estimation and Confidence Intervals" (Notion, mrobo2016)
- Confidence interval interpretation: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Character images: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Embedded in the page, so nothing is loaded from outside.
- Simulated data such as cookie weights is a teaching model, not real data.

Author: Ahn Sangsun · produced with AI assistance

License: _to be filled in once decided_

---

<a id="zh"></a>

# 点估计与置信区间 —— 用实验室的秤估计总体均值

**2. 统计推断 · 2.1.a** 解说页面

> 只称了100块饼干，能对1万块饼干的平均重量说到什么程度？

页面地址：https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html

这是一个交互式解说页面，与博士、助手、果蝇研究员、算盘宝四个角色一起亲自抽取样本，学习点估计、样本均值的分布和置信区间。

## 语言

本系列提供韩语原版及6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，会切换到该语言版本。若直接通过译文地址访问，则直接打开。
- 在网址末尾添加`?lang=en`等形式，可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## 本页可做什么

| 板块 | 内容 | 可亲自操作的实验 |
|---|---|---|
| ① 总体、样本与统计量 | 参数是未知的值，统计量是计算得到的值 | 在1万块饼干直方图上放置样本 |
| ② 点估计 | 总体均值 ≈ 样本均值，样本方差为何除以n − 1 | 重复点估计，比较方差的除法（2,000次） |
| ③ 样本均值的分布 | 标准误 σ/√n | 堆积100个样本均值 |
| ④ 置信区间 | x̄ ± z·σ/√n，置信水平90·95·99% | 构造100个区间，套圈 |
| 对决 | 置信水平是否越高越好？（95% vs 99%） | 通过200次重复计算决定胜负 |

包含确认测验10题、术语气泡、知识索引，以及本体·文献包（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP）。

## 文件

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- 无需服务器、安装或外部库。唯一的外部请求是字体（IBM Plex Sans KR）。
- 下载`index.html`后双击即可直接打开。

## 通过GitHub Pages公开

1. 将仓库`statistics_note_ch04_Statistical-Estimation_01_a`中的本文件夹所有文件上传，同时上传`.nojekyll`（隐藏文件）。
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. 在仓库 **Settings → Pages** 中，将Source设为 **Deploy from a branch**，Branch选择 **main / (root)**，然后点击Save。
3. 1~2分钟后可通过上方页面地址打开。

## 引用本页

安相善（2026）。点估计与置信区间——用实验室的秤估计总体均值。AI实验室解说仪表板 2.1.a，v1.0。https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html

## 出处与标注

- 主要资料：讲义「2.1.a 统计推断：点估计与置信区间」（Notion，mrobo2016）
- 置信区间解释：Neyman, J.（1937）。*Philosophical Transactions of the Royal Society of London. Series A*。DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- 角色插图：adminmrobo/fruitfly-lab-expressions（提交 ea5da3f）。已嵌入页面，不从外部加载。
- 饼干重量等模拟数据为说明用模型，并非真实数据。

作者：安相善 · AI辅助制作

许可：_确定后填写_

---

<a id="ja"></a>

# 点推定と信頼区間 — 研究室の秤で母平均をつかむ

**2. 統計的推定 · 2.1.a** 解説ページ

> お菓子100個だけ量って、1万個の平均重量をどこまで言えるだろう?

ページのアドレス: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html

博士・ハル・ショウジョウバエ研究員・アバボットの4人と一緒に標本を実際に抜きながら、点推定・標本平均の分布・信頼区間を学ぶインタラクティブ解説ページです。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## このページでやること

| 欄 | 内容 | 自分で動かして試す実験 |
|---|---|---|
| ① 母集団・標本・統計量 | 母数はわからない値、統計量は計算した値 | お菓子1万個のヒストグラムの上に標本をのせる |
| ② 点推定 | 母平均 ≈ 標本平均、標本分散をn − 1で割る理由 | 点推定を繰り返し、分散の割り方を比べる (2,000回) |
| ③ 標本平均の分布 | 標準誤差 σ/√n | 標本平均を100個積む |
| ④ 信頼区間 | x̄ ± z·σ/√n、信頼水準 90・95・99% | 信頼区間を100個作る、輪投げ |
| 対決 | 信頼水準は高いほどよいか? (95% vs 99%) | 200回の繰り返し計算で勝敗を決める |

確認クイズ10問、用語の吹き出し、知識索引、オントロジー・書誌パッケージ(JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS のZIP)が入っています。

## ファイル

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- サーバー、インストール、外部ライブラリは不要です。外部への通信はフォント(IBM Plex Sans KR)1つだけです。
- `index.html` をダウンロードしてダブルクリックすれば、そのまま開けます。

## GitHub Pagesで公開する

1. リポジトリ `statistics_note_ch04_Statistical-Estimation_01_a` にこのフォルダのファイルをすべてアップロードします。`.nojekyll`(隠しファイル)も一緒にアップロードします。
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. リポジトリの **Settings → Pages** で、Source を **Deploy from a branch**、Branch を **main / (root)** に選び、Save を押します。
3. 1〜2分後に上のページアドレスで開けます。

## このページを引用する

アン・サンソン(2026). 点推定と信頼区間 — 研究室の秤で母平均をつかむ. AI研究室 解説ダッシュボード 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html

## 出典と表示

- 主な資料: 講義ノート「2.1.a 統計的推定 : 点推定と信頼区間」(Notion, mrobo2016)
- 信頼区間の解釈: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- キャラクター画像: adminmrobo/fruitfly-lab-expressions (コミット ea5da3f)。ページ内に組み込んでいるため、外部から読み込みません。
- お菓子の重量などのシミュレーションデータは説明用のモデルです。実際のデータではありません。

著者: アン・サンソン · AI補助による制作

ライセンス: _決まったら記入すること_

---

<a id="uz"></a>

# Nuqtaviy baho va ishonch oraligʻi — laboratoriya tarozisi bilan populyatsiya oʻrtachasini topish

**2. Statistik baholash · 2.1.a** tushuntirish sahifasi

> Faqat 100 ta pechenye tortib, 10 000 ta pechenyening oʻrtacha ogʻirligi haqida qayergacha gapira olamiz?

Sahifa manzili: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html

Doktor, Yordamchi, meva pashshasi tadqiqotchisi va AbaBot bilan birga namuna olib, nuqtaviy baho, namuna oʻrtachasi taqsimoti va ishonch oraligʻini oʻrganadigan interaktiv tushuntirish sahifasi.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variant bilan koʻrish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili bilan kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Bu sahifada nima qilinadi

| Boʻlim | Mazmun | Oʻzingiz ishga tushiradigan tajribalar |
|---|---|---|
| ① Populyatsiya, namuna va statistika | Parametr — nomaʼlum qiymat, statistika — hisoblangan qiymat | 10 000 ta pechenye gistogrammasi ustiga namuna qoʻyish |
| ② Nuqtaviy baho | Populyatsiya oʻrtachasi ≈ namuna oʻrtachasi, dispersiyani n − 1 ga boʻlish sababi | Takroriy nuqta bahosi, dispersiyani bo'lish solishtirishi (2.000 marta) |
| ③ Namuna oʻrtachasi taqsimoti | Standart xato σ/√n | 100 ta namuna oʻrtachasini toʻplash |
| ④ Ishonch oraligʻi | x̄ ± z·σ/√n, ishonch darajasi 90, 95, 99% | 100 ta oraliq tuzish, halqa tashlash |
| Bellashuv | Ishonch darajasi qanchalik yuqori boʻlsa yaxshimi? (95% va 99%) | 200 marta takroriy hisoblash orqali gʻalaba aniqlanadi |

10 ta tekshiruv savoli, atamalar izohi, bilimlar indeksi va ontologiya/bibliografiya toʻplami (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP) mavjud.

## Fayllar

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Server, oʻrnatish yoki tashqi kutubxona kerak emas. Tashqi soʻrov faqat shrift (IBM Plex Sans KR) uchun.
- `index.html` ni yuklab olib ikki marta bosish bilan ham ochiladi.

## GitHub Pages orqali ochiq qilish

1. `statistics_note_ch04_Statistical-Estimation_01_a` omboriga bu papkaning hamma fayllarini yuklang. `.nojekyll` (yashirin fayl) ham kiradi.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. Ombor **Settings → Pages** boʻlimida Source ni **Deploy from a branch**, Branch ni **main / (root)** qilib Save bosing.
3. 1–2 daqiqadan keyin yuqoridagi sahifa manzilida ochiladi.

## Bu sahifani iqtibos keltirish

Ahn Sangsun (2026). Nuqtaviy baho va ishonch oraligʻi — laboratoriya tarozisi bilan populyatsiya oʻrtachasini topish. AI laboratoriyasi tushuntirish paneli 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html

## Manbalar va koʻrsatish

- Asosiy manba: ma'ruza konspekti «2.1.a Statistik baholash: nuqtaviy baho va ishonch oraligʻi» (Notion, mrobo2016)
- Ishonch oraligʻini talqin qilish: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Personaj rasmlari: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Sahifa ichiga joylashtirilgan, tashqaridan yuklanmaydi.
- Pechenye ogʻirligi kabi simulyatsiya maʼlumotlari tushuntirish modeli. Haqiqiy maʼlumot emas.

Muallif: Ahn Sangsun · AI yordamida tayyorlangan

Litsenziya: _tayyor boʻlganda yozing_

---

<a id="ru"></a>

# Точечная оценка и доверительный интервал — оцениваем среднее генеральной совокупности на весах лаборатории

Страница пояснений **2. Статистическое оценивание · 2.1.a**

> Если взвесить только 100 печений, что можно сказать о среднем весе 10 000 печений?

Адрес страницы: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html

Интерактивная страница-пояснение, где вместе с Доктором, ассистентом, исследователем-дрозофилой и АбаБотом вы сами берёте выборки и изучаете точечную оценку, распределение выборочного среднего и доверительный интервал.

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в меню вверху выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на этом языке. Если вы зашли по адресу перевода, он откроется сразу.
- Добавьте в конце адреса `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Что делается на этой странице

| Шаг | Содержание | Опыты, которые можно запустить самим |
|---|---|---|
| ① Генеральная совокупность, выборка, статистика | Параметр неизвестен, статистика вычислена | Наложить выборку на гистограмму 10 000 печений |
| ② Точечная оценка | Генеральное среднее ≈ выборочное среднее, почему делим на n − 1 | Повторная точечная оценка, сравнение деления на дисперсию (2 000 раз) |
| ③ Распределение выборочного среднего | Стандартная ошибка σ/√n | Накопить 100 выборочных средних |
| ④ Доверительный интервал | x̄ ± z·σ/√n, уровни доверия 90, 95 и 99% | Построить 100 интервалов, бросать кольца |
| Поединок | Чем выше уровень доверия, тем лучше? (95% против 99%) | Победитель определяется по 200 повторам вычислений |

Включены: 10 вопросов проверочного теста, всплывающие пояснения терминов, указатель знаний и пакет онтологии и библиографии (ZIP с JSON-LD, Turtle, CSV, CSL-JSON, BibTeX и RIS).

## Файлы

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Не требуется сервер, установка или внешние библиотеки. Внешний запрос только один — шрифт (IBM Plex Sans KR).
- Можно скачать `index.html` и открыть двойным щелчком.

## Публикация на GitHub Pages

1. Загрузите файлы этой папки в репозиторий `statistics_note_ch04_Statistical-Estimation_01_a`, включая `.nojekyll` (скрытый файл).
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. В репозитории откройте **Settings → Pages**, в Source выберите **Deploy from a branch**, в Branch — **main / (root)** и нажмите Save.
3. Через 1–2 минуты страница откроется по адресу выше.

## Процитировать эту страницу

Ан Сансун (2026). Точечная оценка и доверительный интервал — оценка среднего генеральной совокупности лабораторными весами. Пояснения AI-лаборатории 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html

## Источники и указания

- Основной материал: конспект лекции «2.1.a Статистическая оценка: точечная оценка и доверительные интервалы» (Notion, mrobo2016)
- Интерпретация доверительного интервала: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Изображения персонажей: adminmrobo/fruitfly-lab-expressions (коммит ea5da3f). Они встроены в страницу и не загружаются извне.
- Данные симуляции, включая вес печений, — модельные данные для объяснения, а не реальные данные.

Автор: Ан Сансун · создано с помощью ИИ

Лицензия: _указать, когда будет определена_

---

<a id="vi"></a>

# Ước lượng điểm và khoảng tin cậy — bắt trung bình tổng thể bằng cân phòng thí nghiệm

Trang giải thích **2. Ước lượng thống kê · 2.1.a**

> Chỉ cân 100 cái bánh quy, vậy có thể nói gì về khối lượng trung bình của 10.000 cái?

Địa chỉ trang: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html

Trang giải thích tương tác: cùng bốn nhân vật Tiến sĩ, Haru, Ruồi giấm và AbaBot lấy mẫu trực tiếp để học ước lượng điểm, phân phối trung bình mẫu và khoảng tin cậy.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc banner 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Mở xem |
|---|---|---|
| 한국어 | `index.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung trang này

| Ô | Nội dung | Thí nghiệm bạn tự chạy |
|---|---|---|
| ① Tổng thể · mẫu · thống kê | Tham số là giá trị chưa biết, thống kê là giá trị đã tính | Đặt mẫu lên biểu đồ 10.000 cái bánh quy |
| ② Ước lượng điểm | Trung bình tổng thể ≈ trung bình mẫu; vì sao phương sai mẫu chia cho n − 1 | So sánh ước lượng điểm lặp lại và chia phương sai (2.000 lần) |
| ③ Phân bố trung bình mẫu | Sai số chuẩn σ/√n | Gom 100 trung bình mẫu |
| ④ Khoảng tin cậy | x̄ ± z·σ/√n, mức tin cậy 90, 95, 99% | Tạo 100 khoảng tin cậy, ném vòng |
| Thử thách | Mức tin cậy càng cao càng tốt sao? (95% vs 99%) | Quyết định thắng thua bằng 200 lần tính lặp lại |

Trang có 10 câu kiểm tra, bong bóng giải thích thuật ngữ, chỉ mục tri thức và gói bản thể học · thư mục (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP).

## Tệp

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Không cần máy chủ, cài đặt hay thư viện ngoài. Chỉ có một yêu cầu bên ngoài: phông chữ (IBM Plex Sans KR).
- Tải `index.html` về và nhấp đúp là mở được ngay.

## Công bố bằng GitHub Pages

1. Tải toàn bộ tệp trong thư mục này lên kho `statistics_note_ch04_Statistical-Estimation_01_a`. Cũng tải lên `.nojekyll` (tệp ẩn).
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. Vào **Settings → Pages** của kho, chọn Source là **Deploy from a branch**, Branch là **main / (root)** rồi Save.
3. Sau 1–2 phút sẽ mở được ở địa chỉ trang trên.

## Trích dẫn trang này

Ahn Sangsun (2026). Ước lượng điểm và khoảng tin cậy — dùng cân phòng thí nghiệm để ước lượng trung bình tổng thể. Bảng giải thích Phòng thí nghiệm AI 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html

## Nguồn và ghi công

- Tài liệu chính: ghi chú bài giảng 「2.1.a Ước lượng thống kê: ước lượng điểm và khoảng tin cậy」 (Notion, mrobo2016)
- Diễn giải khoảng tin cậy: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Hình nhân vật: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Đã đưa vào trong trang nên không tải từ bên ngoài.
- Dữ liệu mô phỏng như khối lượng bánh là mô hình minh họa, không phải dữ liệu thực.

Tác giả: Ahn Sangsun · có hỗ trợ bởi AI

Giấy phép: _ghi khi đã quyết định_

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Точечная оценка и доверительный интервал — оцениваем среднее генеральной совокупности на весах лаборатории

Страница пояснений **2. Статистическое оценивание · 2.1.a**

> Если взвесить только 100 печений, что можно сказать о среднем весе 10 000 печений?

Адрес страницы: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html

Интерактивная страница-пояснение, где вместе с Доктором, ассистентом, исследователем-дрозофилой и АбаБотом вы сами берёте выборки и изучаете точечную оценку, распределение выборочного среднего и доверительный интервал.

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в меню вверху выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на этом языке. Если вы зашли по адресу перевода, он откроется сразу.
- Добавьте в конце адреса `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Что делается на этой странице

| Шаг | Содержание | Опыты, которые можно запустить самим |
|---|---|---|
| ① Генеральная совокупность, выборка, статистика | Параметр неизвестен, статистика вычислена | Наложить выборку на гистограмму 10 000 печений |
| ② Точечная оценка | Генеральное среднее ≈ выборочное среднее, почему делим на n − 1 | Повторная точечная оценка, сравнение деления на дисперсию (2 000 раз) |
| ③ Распределение выборочного среднего | Стандартная ошибка σ/√n | Накопить 100 выборочных средних |
| ④ Доверительный интервал | x̄ ± z·σ/√n, уровни доверия 90, 95 и 99% | Построить 100 интервалов, бросать кольца |
| Поединок | Чем выше уровень доверия, тем лучше? (95% против 99%) | Победитель определяется по 200 повторам вычислений |

Включены: 10 вопросов проверочного теста, всплывающие пояснения терминов, указатель знаний и пакет онтологии и библиографии (ZIP с JSON-LD, Turtle, CSV, CSL-JSON, BibTeX и RIS).

## Файлы

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Не требуется сервер, установка или внешние библиотеки. Внешний запрос только один — шрифт (IBM Plex Sans KR).
- Можно скачать `index.html` и открыть двойным щелчком.

## Публикация на GitHub Pages

1. Загрузите файлы этой папки в репозиторий `statistics_note_ch04_Statistical-Estimation_01_a`, включая `.nojekyll` (скрытый файл).
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. В репозитории откройте **Settings → Pages**, в Source выберите **Deploy from a branch**, в Branch — **main / (root)** и нажмите Save.
3. Через 1–2 минуты страница откроется по адресу выше.

## Процитировать эту страницу

Ан Сансун (2026). Точечная оценка и доверительный интервал — оценка среднего генеральной совокупности лабораторными весами. Пояснения AI-лаборатории 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html

## Источники и указания

- Основной материал: конспект лекции «2.1.a Статистическая оценка: точечная оценка и доверительные интервалы» (Notion, mrobo2016)
- Интерпретация доверительного интервала: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Изображения персонажей: adminmrobo/fruitfly-lab-expressions (коммит ea5da3f). Они встроены в страницу и не загружаются извне.
- Данные симуляции, включая вес печений, — модельные данные для объяснения, а не реальные данные.

Автор: Ан Сансун · создано с помощью ИИ

Лицензия: _указать, когда будет определена_

---

<a id="en"></a>

# Point estimates and confidence intervals — estimating the population mean with the lab scale

**2. Statistical Estimation · 2.1.a** explainer page

> If we weigh only 100 cookies, how far can we say the average weight of 10,000 cookies is known?

Page address: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html

An interactive explainer page where you draw samples yourself, alongside four characters (the Doctor, Haru, the Fruit Fly Researcher, and AbaBot), to learn point estimation, the distribution of sample means, and confidence intervals.

## Language

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if the browser language is supported, it moves you to that language version. Opening a translated address opens it as is.
- Append something like `?lang=en` to the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## What this page does

| Section | Content | Experiments you can run |
|---|---|---|
| ① Population, sample, and statistic | A parameter is an unknown value; a statistic is a computed value | Place a sample on the 10,000-cookie histogram |
| ② Point estimation | Population mean ≈ sample mean; why the sample variance divides by n − 1 | Repeated point estimation, comparing division by n and n−1 (2,000 times) |
| ③ Distribution of sample means | Standard error σ/√n | Stack 100 sample means |
| ④ Confidence intervals | x̄ ± z·σ/√n, confidence levels 90, 95, 99% | Build 100 intervals and try ring toss |
| Showdown | Is a higher confidence level always better? (95% vs 99%) | Decided by 200 repeated calculations |

Includes a 10-question check quiz, term tooltips, a knowledge index, and an ontology & bibliography package (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, and RIS ZIP).

## Files

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- No server, installation, or external libraries are needed. The only external request is the font (IBM Plex Sans KR).
- You can download `index.html` and double-click to open it directly.

## Publishing with GitHub Pages

1. Upload all files in this folder to the repository `statistics_note_ch04_Statistical-Estimation_01_a`, including the hidden `.nojekyll` file.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. In the repository's **Settings → Pages**, set Source to **Deploy from a branch**, choose Branch **main / (root)**, and press Save.
3. After 1–2 minutes it will open at the page address above.

## Cite this page

Ahn Sangsun (2026). Point estimates and confidence intervals — estimating the population mean with the lab scale. AI Lab Explainer Dashboard 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html

## Sources and attribution

- Main source: lecture note "2.1.a Statistical Estimation: Point Estimation and Confidence Intervals" (Notion, mrobo2016)
- Confidence interval interpretation: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Character images: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Embedded in the page, so nothing is loaded from outside.
- Simulated data such as cookie weights is a teaching model, not real data.

Author: Ahn Sangsun · produced with AI assistance

License: _to be filled in once decided_

---

<a id="zh"></a>

# 点估计与置信区间 —— 用实验室的秤估计总体均值

**2. 统计推断 · 2.1.a** 解说页面

> 只称了100块饼干，能对1万块饼干的平均重量说到什么程度？

页面地址：https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html

这是一个交互式解说页面，与博士、助手、果蝇研究员、算盘宝四个角色一起亲自抽取样本，学习点估计、样本均值的分布和置信区间。

## 语言

本系列提供韩语原版及6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，会切换到该语言版本。若直接通过译文地址访问，则直接打开。
- 在网址末尾添加`?lang=en`等形式，可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## 本页可做什么

| 板块 | 内容 | 可亲自操作的实验 |
|---|---|---|
| ① 总体、样本与统计量 | 参数是未知的值，统计量是计算得到的值 | 在1万块饼干直方图上放置样本 |
| ② 点估计 | 总体均值 ≈ 样本均值，样本方差为何除以n − 1 | 重复点估计，比较方差的除法（2,000次） |
| ③ 样本均值的分布 | 标准误 σ/√n | 堆积100个样本均值 |
| ④ 置信区间 | x̄ ± z·σ/√n，置信水平90·95·99% | 构造100个区间，套圈 |
| 对决 | 置信水平是否越高越好？（95% vs 99%） | 通过200次重复计算决定胜负 |

包含确认测验10题、术语气泡、知识索引，以及本体·文献包（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP）。

## 文件

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- 无需服务器、安装或外部库。唯一的外部请求是字体（IBM Plex Sans KR）。
- 下载`index.html`后双击即可直接打开。

## 通过GitHub Pages公开

1. 将仓库`statistics_note_ch04_Statistical-Estimation_01_a`中的本文件夹所有文件上传，同时上传`.nojekyll`（隐藏文件）。
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. 在仓库 **Settings → Pages** 中，将Source设为 **Deploy from a branch**，Branch选择 **main / (root)**，然后点击Save。
3. 1~2分钟后可通过上方页面地址打开。

## 引用本页

安相善（2026）。点估计与置信区间——用实验室的秤估计总体均值。AI实验室解说仪表板 2.1.a，v1.0。https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html

## 出处与标注

- 主要资料：讲义「2.1.a 统计推断：点估计与置信区间」（Notion，mrobo2016）
- 置信区间解释：Neyman, J.（1937）。*Philosophical Transactions of the Royal Society of London. Series A*。DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- 角色插图：adminmrobo/fruitfly-lab-expressions（提交 ea5da3f）。已嵌入页面，不从外部加载。
- 饼干重量等模拟数据为说明用模型，并非真实数据。

作者：安相善 · AI辅助制作

许可：_确定后填写_

---

<a id="ja"></a>

# 点推定と信頼区間 — 研究室の秤で母平均をつかむ

**2. 統計的推定 · 2.1.a** 解説ページ

> お菓子100個だけ量って、1万個の平均重量をどこまで言えるだろう?

ページのアドレス: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html

博士・ハル・ショウジョウバエ研究員・アバボットの4人と一緒に標本を実際に抜きながら、点推定・標本平均の分布・信頼区間を学ぶインタラクティブ解説ページです。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## このページでやること

| 欄 | 内容 | 自分で動かして試す実験 |
|---|---|---|
| ① 母集団・標本・統計量 | 母数はわからない値、統計量は計算した値 | お菓子1万個のヒストグラムの上に標本をのせる |
| ② 点推定 | 母平均 ≈ 標本平均、標本分散をn − 1で割る理由 | 点推定を繰り返し、分散の割り方を比べる (2,000回) |
| ③ 標本平均の分布 | 標準誤差 σ/√n | 標本平均を100個積む |
| ④ 信頼区間 | x̄ ± z·σ/√n、信頼水準 90・95・99% | 信頼区間を100個作る、輪投げ |
| 対決 | 信頼水準は高いほどよいか? (95% vs 99%) | 200回の繰り返し計算で勝敗を決める |

確認クイズ10問、用語の吹き出し、知識索引、オントロジー・書誌パッケージ(JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS のZIP)が入っています。

## ファイル

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- サーバー、インストール、外部ライブラリは不要です。外部への通信はフォント(IBM Plex Sans KR)1つだけです。
- `index.html` をダウンロードしてダブルクリックすれば、そのまま開けます。

## GitHub Pagesで公開する

1. リポジトリ `statistics_note_ch04_Statistical-Estimation_01_a` にこのフォルダのファイルをすべてアップロードします。`.nojekyll`(隠しファイル)も一緒にアップロードします。
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. リポジトリの **Settings → Pages** で、Source を **Deploy from a branch**、Branch を **main / (root)** に選び、Save を押します。
3. 1〜2分後に上のページアドレスで開けます。

## このページを引用する

アン・サンソン(2026). 点推定と信頼区間 — 研究室の秤で母平均をつかむ. AI研究室 解説ダッシュボード 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html

## 出典と表示

- 主な資料: 講義ノート「2.1.a 統計的推定 : 点推定と信頼区間」(Notion, mrobo2016)
- 信頼区間の解釈: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- キャラクター画像: adminmrobo/fruitfly-lab-expressions (コミット ea5da3f)。ページ内に組み込んでいるため、外部から読み込みません。
- お菓子の重量などのシミュレーションデータは説明用のモデルです。実際のデータではありません。

著者: アン・サンソン · AI補助による制作

ライセンス: _決まったら記入すること_

---

<a id="uz"></a>

# Nuqtaviy baho va ishonch oraligʻi — laboratoriya tarozisi bilan populyatsiya oʻrtachasini topish

**2. Statistik baholash · 2.1.a** tushuntirish sahifasi

> Faqat 100 ta pechenye tortib, 10 000 ta pechenyening oʻrtacha ogʻirligi haqida qayergacha gapira olamiz?

Sahifa manzili: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html

Doktor, Yordamchi, meva pashshasi tadqiqotchisi va AbaBot bilan birga namuna olib, nuqtaviy baho, namuna oʻrtachasi taqsimoti va ishonch oraligʻini oʻrganadigan interaktiv tushuntirish sahifasi.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variant bilan koʻrish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili bilan kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Bu sahifada nima qilinadi

| Boʻlim | Mazmun | Oʻzingiz ishga tushiradigan tajribalar |
|---|---|---|
| ① Populyatsiya, namuna va statistika | Parametr — nomaʼlum qiymat, statistika — hisoblangan qiymat | 10 000 ta pechenye gistogrammasi ustiga namuna qoʻyish |
| ② Nuqtaviy baho | Populyatsiya oʻrtachasi ≈ namuna oʻrtachasi, dispersiyani n − 1 ga boʻlish sababi | Takroriy nuqta bahosi, dispersiyani bo'lish solishtirishi (2.000 marta) |
| ③ Namuna oʻrtachasi taqsimoti | Standart xato σ/√n | 100 ta namuna oʻrtachasini toʻplash |
| ④ Ishonch oraligʻi | x̄ ± z·σ/√n, ishonch darajasi 90, 95, 99% | 100 ta oraliq tuzish, halqa tashlash |
| Bellashuv | Ishonch darajasi qanchalik yuqori boʻlsa yaxshimi? (95% va 99%) | 200 marta takroriy hisoblash orqali gʻalaba aniqlanadi |

10 ta tekshiruv savoli, atamalar izohi, bilimlar indeksi va ontologiya/bibliografiya toʻplami (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP) mavjud.

## Fayllar

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Server, oʻrnatish yoki tashqi kutubxona kerak emas. Tashqi soʻrov faqat shrift (IBM Plex Sans KR) uchun.
- `index.html` ni yuklab olib ikki marta bosish bilan ham ochiladi.

## GitHub Pages orqali ochiq qilish

1. `statistics_note_ch04_Statistical-Estimation_01_a` omboriga bu papkaning hamma fayllarini yuklang. `.nojekyll` (yashirin fayl) ham kiradi.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. Ombor **Settings → Pages** boʻlimida Source ni **Deploy from a branch**, Branch ni **main / (root)** qilib Save bosing.
3. 1–2 daqiqadan keyin yuqoridagi sahifa manzilida ochiladi.

## Bu sahifani iqtibos keltirish

Ahn Sangsun (2026). Nuqtaviy baho va ishonch oraligʻi — laboratoriya tarozisi bilan populyatsiya oʻrtachasini topish. AI laboratoriyasi tushuntirish paneli 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html

## Manbalar va koʻrsatish

- Asosiy manba: ma'ruza konspekti «2.1.a Statistik baholash: nuqtaviy baho va ishonch oraligʻi» (Notion, mrobo2016)
- Ishonch oraligʻini talqin qilish: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Personaj rasmlari: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Sahifa ichiga joylashtirilgan, tashqaridan yuklanmaydi.
- Pechenye ogʻirligi kabi simulyatsiya maʼlumotlari tushuntirish modeli. Haqiqiy maʼlumot emas.

Muallif: Ahn Sangsun · AI yordamida tayyorlangan

Litsenziya: _tayyor boʻlganda yozing_

---

<a id="ru"></a>

# Точечная оценка и доверительный интервал — оцениваем среднее генеральной совокупности на весах лаборатории

Страница пояснений **2. Статистическое оценивание · 2.1.a**

> Если взвесить только 100 печений, что можно сказать о среднем весе 10 000 печений?

Адрес страницы: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html

Интерактивная страница-пояснение, где вместе с Доктором, ассистентом, исследователем-дрозофилой и АбаБотом вы сами берёте выборки и изучаете точечную оценку, распределение выборочного среднего и доверительный интервал.

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в меню вверху выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на этом языке. Если вы зашли по адресу перевода, он откроется сразу.
- Добавьте в конце адреса `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Что делается на этой странице

| Шаг | Содержание | Опыты, которые можно запустить самим |
|---|---|---|
| ① Генеральная совокупность, выборка, статистика | Параметр неизвестен, статистика вычислена | Наложить выборку на гистограмму 10 000 печений |
| ② Точечная оценка | Генеральное среднее ≈ выборочное среднее, почему делим на n − 1 | Повторная точечная оценка, сравнение деления на дисперсию (2 000 раз) |
| ③ Распределение выборочного среднего | Стандартная ошибка σ/√n | Накопить 100 выборочных средних |
| ④ Доверительный интервал | x̄ ± z·σ/√n, уровни доверия 90, 95 и 99% | Построить 100 интервалов, бросать кольца |
| Поединок | Чем выше уровень доверия, тем лучше? (95% против 99%) | Победитель определяется по 200 повторам вычислений |

Включены: 10 вопросов проверочного теста, всплывающие пояснения терминов, указатель знаний и пакет онтологии и библиографии (ZIP с JSON-LD, Turtle, CSV, CSL-JSON, BibTeX и RIS).

## Файлы

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Не требуется сервер, установка или внешние библиотеки. Внешний запрос только один — шрифт (IBM Plex Sans KR).
- Можно скачать `index.html` и открыть двойным щелчком.

## Публикация на GitHub Pages

1. Загрузите файлы этой папки в репозиторий `statistics_note_ch04_Statistical-Estimation_01_a`, включая `.nojekyll` (скрытый файл).
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. В репозитории откройте **Settings → Pages**, в Source выберите **Deploy from a branch**, в Branch — **main / (root)** и нажмите Save.
3. Через 1–2 минуты страница откроется по адресу выше.

## Процитировать эту страницу

Ан Сансун (2026). Точечная оценка и доверительный интервал — оценка среднего генеральной совокупности лабораторными весами. Пояснения AI-лаборатории 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html

## Источники и указания

- Основной материал: конспект лекции «2.1.a Статистическая оценка: точечная оценка и доверительные интервалы» (Notion, mrobo2016)
- Интерпретация доверительного интервала: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Изображения персонажей: adminmrobo/fruitfly-lab-expressions (коммит ea5da3f). Они встроены в страницу и не загружаются извне.
- Данные симуляции, включая вес печений, — модельные данные для объяснения, а не реальные данные.

Автор: Ан Сансун · создано с помощью ИИ

Лицензия: _указать, когда будет определена_

---

<a id="vi"></a>

# Ước lượng điểm và khoảng tin cậy — bắt trung bình tổng thể bằng cân phòng thí nghiệm

Trang giải thích **2. Ước lượng thống kê · 2.1.a**

> Chỉ cân 100 cái bánh quy, vậy có thể nói gì về khối lượng trung bình của 10.000 cái?

Địa chỉ trang: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html

Trang giải thích tương tác: cùng bốn nhân vật Tiến sĩ, Haru, Ruồi giấm và AbaBot lấy mẫu trực tiếp để học ước lượng điểm, phân phối trung bình mẫu và khoảng tin cậy.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc banner 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Mở xem |
|---|---|---|
| 한국어 | `index.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung trang này

| Ô | Nội dung | Thí nghiệm bạn tự chạy |
|---|---|---|
| ① Tổng thể · mẫu · thống kê | Tham số là giá trị chưa biết, thống kê là giá trị đã tính | Đặt mẫu lên biểu đồ 10.000 cái bánh quy |
| ② Ước lượng điểm | Trung bình tổng thể ≈ trung bình mẫu; vì sao phương sai mẫu chia cho n − 1 | So sánh ước lượng điểm lặp lại và chia phương sai (2.000 lần) |
| ③ Phân bố trung bình mẫu | Sai số chuẩn σ/√n | Gom 100 trung bình mẫu |
| ④ Khoảng tin cậy | x̄ ± z·σ/√n, mức tin cậy 90, 95, 99% | Tạo 100 khoảng tin cậy, ném vòng |
| Thử thách | Mức tin cậy càng cao càng tốt sao? (95% vs 99%) | Quyết định thắng thua bằng 200 lần tính lặp lại |

Trang có 10 câu kiểm tra, bong bóng giải thích thuật ngữ, chỉ mục tri thức và gói bản thể học · thư mục (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP).

## Tệp

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Không cần máy chủ, cài đặt hay thư viện ngoài. Chỉ có một yêu cầu bên ngoài: phông chữ (IBM Plex Sans KR).
- Tải `index.html` về và nhấp đúp là mở được ngay.

## Công bố bằng GitHub Pages

1. Tải toàn bộ tệp trong thư mục này lên kho `statistics_note_ch04_Statistical-Estimation_01_a`. Cũng tải lên `.nojekyll` (tệp ẩn).
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. Vào **Settings → Pages** của kho, chọn Source là **Deploy from a branch**, Branch là **main / (root)** rồi Save.
3. Sau 1–2 phút sẽ mở được ở địa chỉ trang trên.

## Trích dẫn trang này

Ahn Sangsun (2026). Ước lượng điểm và khoảng tin cậy — dùng cân phòng thí nghiệm để ước lượng trung bình tổng thể. Bảng giải thích Phòng thí nghiệm AI 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html

## Nguồn và ghi công

- Tài liệu chính: ghi chú bài giảng 「2.1.a Ước lượng thống kê: ước lượng điểm và khoảng tin cậy」 (Notion, mrobo2016)
- Diễn giải khoảng tin cậy: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Hình nhân vật: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Đã đưa vào trong trang nên không tải từ bên ngoài.
- Dữ liệu mô phỏng như khối lượng bánh là mô hình minh họa, không phải dữ liệu thực.

Tác giả: Ahn Sangsun · có hỗ trợ bởi AI

Giấy phép: _ghi khi đã quyết định_

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ước lượng điểm và khoảng tin cậy — bắt trung bình tổng thể bằng cân phòng thí nghiệm

Trang giải thích **2. Ước lượng thống kê · 2.1.a**

> Chỉ cân 100 cái bánh quy, vậy có thể nói gì về khối lượng trung bình của 10.000 cái?

Địa chỉ trang: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html

Trang giải thích tương tác: cùng bốn nhân vật Tiến sĩ, Haru, Ruồi giấm và AbaBot lấy mẫu trực tiếp để học ước lượng điểm, phân phối trung bình mẫu và khoảng tin cậy.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc banner 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Mở xem |
|---|---|---|
| 한국어 | `index.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung trang này

| Ô | Nội dung | Thí nghiệm bạn tự chạy |
|---|---|---|
| ① Tổng thể · mẫu · thống kê | Tham số là giá trị chưa biết, thống kê là giá trị đã tính | Đặt mẫu lên biểu đồ 10.000 cái bánh quy |
| ② Ước lượng điểm | Trung bình tổng thể ≈ trung bình mẫu; vì sao phương sai mẫu chia cho n − 1 | So sánh ước lượng điểm lặp lại và chia phương sai (2.000 lần) |
| ③ Phân bố trung bình mẫu | Sai số chuẩn σ/√n | Gom 100 trung bình mẫu |
| ④ Khoảng tin cậy | x̄ ± z·σ/√n, mức tin cậy 90, 95, 99% | Tạo 100 khoảng tin cậy, ném vòng |
| Thử thách | Mức tin cậy càng cao càng tốt sao? (95% vs 99%) | Quyết định thắng thua bằng 200 lần tính lặp lại |

Trang có 10 câu kiểm tra, bong bóng giải thích thuật ngữ, chỉ mục tri thức và gói bản thể học · thư mục (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP).

## Tệp

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Không cần máy chủ, cài đặt hay thư viện ngoài. Chỉ có một yêu cầu bên ngoài: phông chữ (IBM Plex Sans KR).
- Tải `index.html` về và nhấp đúp là mở được ngay.

## Công bố bằng GitHub Pages

1. Tải toàn bộ tệp trong thư mục này lên kho `statistics_note_ch04_Statistical-Estimation_01_a`. Cũng tải lên `.nojekyll` (tệp ẩn).
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. Vào **Settings → Pages** của kho, chọn Source là **Deploy from a branch**, Branch là **main / (root)** rồi Save.
3. Sau 1–2 phút sẽ mở được ở địa chỉ trang trên.

## Trích dẫn trang này

Ahn Sangsun (2026). Ước lượng điểm và khoảng tin cậy — dùng cân phòng thí nghiệm để ước lượng trung bình tổng thể. Bảng giải thích Phòng thí nghiệm AI 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html

## Nguồn và ghi công

- Tài liệu chính: ghi chú bài giảng 「2.1.a Ước lượng thống kê: ước lượng điểm và khoảng tin cậy」 (Notion, mrobo2016)
- Diễn giải khoảng tin cậy: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Hình nhân vật: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Đã đưa vào trong trang nên không tải từ bên ngoài.
- Dữ liệu mô phỏng như khối lượng bánh là mô hình minh họa, không phải dữ liệu thực.

Tác giả: Ahn Sangsun · có hỗ trợ bởi AI

Giấy phép: _ghi khi đã quyết định_

---

<a id="en"></a>

# Point estimates and confidence intervals — estimating the population mean with the lab scale

**2. Statistical Estimation · 2.1.a** explainer page

> If we weigh only 100 cookies, how far can we say the average weight of 10,000 cookies is known?

Page address: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html

An interactive explainer page where you draw samples yourself, alongside four characters (the Doctor, Haru, the Fruit Fly Researcher, and AbaBot), to learn point estimation, the distribution of sample means, and confidence intervals.

## Language

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if the browser language is supported, it moves you to that language version. Opening a translated address opens it as is.
- Append something like `?lang=en` to the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## What this page does

| Section | Content | Experiments you can run |
|---|---|---|
| ① Population, sample, and statistic | A parameter is an unknown value; a statistic is a computed value | Place a sample on the 10,000-cookie histogram |
| ② Point estimation | Population mean ≈ sample mean; why the sample variance divides by n − 1 | Repeated point estimation, comparing division by n and n−1 (2,000 times) |
| ③ Distribution of sample means | Standard error σ/√n | Stack 100 sample means |
| ④ Confidence intervals | x̄ ± z·σ/√n, confidence levels 90, 95, 99% | Build 100 intervals and try ring toss |
| Showdown | Is a higher confidence level always better? (95% vs 99%) | Decided by 200 repeated calculations |

Includes a 10-question check quiz, term tooltips, a knowledge index, and an ontology & bibliography package (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, and RIS ZIP).

## Files

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- No server, installation, or external libraries are needed. The only external request is the font (IBM Plex Sans KR).
- You can download `index.html` and double-click to open it directly.

## Publishing with GitHub Pages

1. Upload all files in this folder to the repository `statistics_note_ch04_Statistical-Estimation_01_a`, including the hidden `.nojekyll` file.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. In the repository's **Settings → Pages**, set Source to **Deploy from a branch**, choose Branch **main / (root)**, and press Save.
3. After 1–2 minutes it will open at the page address above.

## Cite this page

Ahn Sangsun (2026). Point estimates and confidence intervals — estimating the population mean with the lab scale. AI Lab Explainer Dashboard 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html

## Sources and attribution

- Main source: lecture note "2.1.a Statistical Estimation: Point Estimation and Confidence Intervals" (Notion, mrobo2016)
- Confidence interval interpretation: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Character images: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Embedded in the page, so nothing is loaded from outside.
- Simulated data such as cookie weights is a teaching model, not real data.

Author: Ahn Sangsun · produced with AI assistance

License: _to be filled in once decided_

---

<a id="zh"></a>

# 点估计与置信区间 —— 用实验室的秤估计总体均值

**2. 统计推断 · 2.1.a** 解说页面

> 只称了100块饼干，能对1万块饼干的平均重量说到什么程度？

页面地址：https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html

这是一个交互式解说页面，与博士、助手、果蝇研究员、算盘宝四个角色一起亲自抽取样本，学习点估计、样本均值的分布和置信区间。

## 语言

本系列提供韩语原版及6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，会切换到该语言版本。若直接通过译文地址访问，则直接打开。
- 在网址末尾添加`?lang=en`等形式，可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## 本页可做什么

| 板块 | 内容 | 可亲自操作的实验 |
|---|---|---|
| ① 总体、样本与统计量 | 参数是未知的值，统计量是计算得到的值 | 在1万块饼干直方图上放置样本 |
| ② 点估计 | 总体均值 ≈ 样本均值，样本方差为何除以n − 1 | 重复点估计，比较方差的除法（2,000次） |
| ③ 样本均值的分布 | 标准误 σ/√n | 堆积100个样本均值 |
| ④ 置信区间 | x̄ ± z·σ/√n，置信水平90·95·99% | 构造100个区间，套圈 |
| 对决 | 置信水平是否越高越好？（95% vs 99%） | 通过200次重复计算决定胜负 |

包含确认测验10题、术语气泡、知识索引，以及本体·文献包（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP）。

## 文件

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- 无需服务器、安装或外部库。唯一的外部请求是字体（IBM Plex Sans KR）。
- 下载`index.html`后双击即可直接打开。

## 通过GitHub Pages公开

1. 将仓库`statistics_note_ch04_Statistical-Estimation_01_a`中的本文件夹所有文件上传，同时上传`.nojekyll`（隐藏文件）。
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. 在仓库 **Settings → Pages** 中，将Source设为 **Deploy from a branch**，Branch选择 **main / (root)**，然后点击Save。
3. 1~2分钟后可通过上方页面地址打开。

## 引用本页

安相善（2026）。点估计与置信区间——用实验室的秤估计总体均值。AI实验室解说仪表板 2.1.a，v1.0。https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html

## 出处与标注

- 主要资料：讲义「2.1.a 统计推断：点估计与置信区间」（Notion，mrobo2016）
- 置信区间解释：Neyman, J.（1937）。*Philosophical Transactions of the Royal Society of London. Series A*。DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- 角色插图：adminmrobo/fruitfly-lab-expressions（提交 ea5da3f）。已嵌入页面，不从外部加载。
- 饼干重量等模拟数据为说明用模型，并非真实数据。

作者：安相善 · AI辅助制作

许可：_确定后填写_

---

<a id="ja"></a>

# 点推定と信頼区間 — 研究室の秤で母平均をつかむ

**2. 統計的推定 · 2.1.a** 解説ページ

> お菓子100個だけ量って、1万個の平均重量をどこまで言えるだろう?

ページのアドレス: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html

博士・ハル・ショウジョウバエ研究員・アバボットの4人と一緒に標本を実際に抜きながら、点推定・標本平均の分布・信頼区間を学ぶインタラクティブ解説ページです。

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## このページでやること

| 欄 | 内容 | 自分で動かして試す実験 |
|---|---|---|
| ① 母集団・標本・統計量 | 母数はわからない値、統計量は計算した値 | お菓子1万個のヒストグラムの上に標本をのせる |
| ② 点推定 | 母平均 ≈ 標本平均、標本分散をn − 1で割る理由 | 点推定を繰り返し、分散の割り方を比べる (2,000回) |
| ③ 標本平均の分布 | 標準誤差 σ/√n | 標本平均を100個積む |
| ④ 信頼区間 | x̄ ± z·σ/√n、信頼水準 90・95・99% | 信頼区間を100個作る、輪投げ |
| 対決 | 信頼水準は高いほどよいか? (95% vs 99%) | 200回の繰り返し計算で勝敗を決める |

確認クイズ10問、用語の吹き出し、知識索引、オントロジー・書誌パッケージ(JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS のZIP)が入っています。

## ファイル

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- サーバー、インストール、外部ライブラリは不要です。外部への通信はフォント(IBM Plex Sans KR)1つだけです。
- `index.html` をダウンロードしてダブルクリックすれば、そのまま開けます。

## GitHub Pagesで公開する

1. リポジトリ `statistics_note_ch04_Statistical-Estimation_01_a` にこのフォルダのファイルをすべてアップロードします。`.nojekyll`(隠しファイル)も一緒にアップロードします。
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. リポジトリの **Settings → Pages** で、Source を **Deploy from a branch**、Branch を **main / (root)** に選び、Save を押します。
3. 1〜2分後に上のページアドレスで開けます。

## このページを引用する

アン・サンソン(2026). 点推定と信頼区間 — 研究室の秤で母平均をつかむ. AI研究室 解説ダッシュボード 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html

## 出典と表示

- 主な資料: 講義ノート「2.1.a 統計的推定 : 点推定と信頼区間」(Notion, mrobo2016)
- 信頼区間の解釈: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- キャラクター画像: adminmrobo/fruitfly-lab-expressions (コミット ea5da3f)。ページ内に組み込んでいるため、外部から読み込みません。
- お菓子の重量などのシミュレーションデータは説明用のモデルです。実際のデータではありません。

著者: アン・サンソン · AI補助による制作

ライセンス: _決まったら記入すること_

---

<a id="uz"></a>

# Nuqtaviy baho va ishonch oraligʻi — laboratoriya tarozisi bilan populyatsiya oʻrtachasini topish

**2. Statistik baholash · 2.1.a** tushuntirish sahifasi

> Faqat 100 ta pechenye tortib, 10 000 ta pechenyening oʻrtacha ogʻirligi haqida qayergacha gapira olamiz?

Sahifa manzili: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html

Doktor, Yordamchi, meva pashshasi tadqiqotchisi va AbaBot bilan birga namuna olib, nuqtaviy baho, namuna oʻrtachasi taqsimoti va ishonch oraligʻini oʻrganadigan interaktiv tushuntirish sahifasi.

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variant bilan koʻrish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili bilan kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Bu sahifada nima qilinadi

| Boʻlim | Mazmun | Oʻzingiz ishga tushiradigan tajribalar |
|---|---|---|
| ① Populyatsiya, namuna va statistika | Parametr — nomaʼlum qiymat, statistika — hisoblangan qiymat | 10 000 ta pechenye gistogrammasi ustiga namuna qoʻyish |
| ② Nuqtaviy baho | Populyatsiya oʻrtachasi ≈ namuna oʻrtachasi, dispersiyani n − 1 ga boʻlish sababi | Takroriy nuqta bahosi, dispersiyani bo'lish solishtirishi (2.000 marta) |
| ③ Namuna oʻrtachasi taqsimoti | Standart xato σ/√n | 100 ta namuna oʻrtachasini toʻplash |
| ④ Ishonch oraligʻi | x̄ ± z·σ/√n, ishonch darajasi 90, 95, 99% | 100 ta oraliq tuzish, halqa tashlash |
| Bellashuv | Ishonch darajasi qanchalik yuqori boʻlsa yaxshimi? (95% va 99%) | 200 marta takroriy hisoblash orqali gʻalaba aniqlanadi |

10 ta tekshiruv savoli, atamalar izohi, bilimlar indeksi va ontologiya/bibliografiya toʻplami (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP) mavjud.

## Fayllar

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Server, oʻrnatish yoki tashqi kutubxona kerak emas. Tashqi soʻrov faqat shrift (IBM Plex Sans KR) uchun.
- `index.html` ni yuklab olib ikki marta bosish bilan ham ochiladi.

## GitHub Pages orqali ochiq qilish

1. `statistics_note_ch04_Statistical-Estimation_01_a` omboriga bu papkaning hamma fayllarini yuklang. `.nojekyll` (yashirin fayl) ham kiradi.
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. Ombor **Settings → Pages** boʻlimida Source ni **Deploy from a branch**, Branch ni **main / (root)** qilib Save bosing.
3. 1–2 daqiqadan keyin yuqoridagi sahifa manzilida ochiladi.

## Bu sahifani iqtibos keltirish

Ahn Sangsun (2026). Nuqtaviy baho va ishonch oraligʻi — laboratoriya tarozisi bilan populyatsiya oʻrtachasini topish. AI laboratoriyasi tushuntirish paneli 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html

## Manbalar va koʻrsatish

- Asosiy manba: ma'ruza konspekti «2.1.a Statistik baholash: nuqtaviy baho va ishonch oraligʻi» (Notion, mrobo2016)
- Ishonch oraligʻini talqin qilish: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Personaj rasmlari: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Sahifa ichiga joylashtirilgan, tashqaridan yuklanmaydi.
- Pechenye ogʻirligi kabi simulyatsiya maʼlumotlari tushuntirish modeli. Haqiqiy maʼlumot emas.

Muallif: Ahn Sangsun · AI yordamida tayyorlangan

Litsenziya: _tayyor boʻlganda yozing_

---

<a id="ru"></a>

# Точечная оценка и доверительный интервал — оцениваем среднее генеральной совокупности на весах лаборатории

Страница пояснений **2. Статистическое оценивание · 2.1.a**

> Если взвесить только 100 печений, что можно сказать о среднем весе 10 000 печений?

Адрес страницы: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html

Интерактивная страница-пояснение, где вместе с Доктором, ассистентом, исследователем-дрозофилой и АбаБотом вы сами берёте выборки и изучаете точечную оценку, распределение выборочного среднего и доверительный интервал.

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в меню вверху выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на этом языке. Если вы зашли по адресу перевода, он откроется сразу.
- Добавьте в конце адреса `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Что делается на этой странице

| Шаг | Содержание | Опыты, которые можно запустить самим |
|---|---|---|
| ① Генеральная совокупность, выборка, статистика | Параметр неизвестен, статистика вычислена | Наложить выборку на гистограмму 10 000 печений |
| ② Точечная оценка | Генеральное среднее ≈ выборочное среднее, почему делим на n − 1 | Повторная точечная оценка, сравнение деления на дисперсию (2 000 раз) |
| ③ Распределение выборочного среднего | Стандартная ошибка σ/√n | Накопить 100 выборочных средних |
| ④ Доверительный интервал | x̄ ± z·σ/√n, уровни доверия 90, 95 и 99% | Построить 100 интервалов, бросать кольца |
| Поединок | Чем выше уровень доверия, тем лучше? (95% против 99%) | Победитель определяется по 200 повторам вычислений |

Включены: 10 вопросов проверочного теста, всплывающие пояснения терминов, указатель знаний и пакет онтологии и библиографии (ZIP с JSON-LD, Turtle, CSV, CSL-JSON, BibTeX и RIS).

## Файлы

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Не требуется сервер, установка или внешние библиотеки. Внешний запрос только один — шрифт (IBM Plex Sans KR).
- Можно скачать `index.html` и открыть двойным щелчком.

## Публикация на GitHub Pages

1. Загрузите файлы этой папки в репозиторий `statistics_note_ch04_Statistical-Estimation_01_a`, включая `.nojekyll` (скрытый файл).
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. В репозитории откройте **Settings → Pages**, в Source выберите **Deploy from a branch**, в Branch — **main / (root)** и нажмите Save.
3. Через 1–2 минуты страница откроется по адресу выше.

## Процитировать эту страницу

Ан Сансун (2026). Точечная оценка и доверительный интервал — оценка среднего генеральной совокупности лабораторными весами. Пояснения AI-лаборатории 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html

## Источники и указания

- Основной материал: конспект лекции «2.1.a Статистическая оценка: точечная оценка и доверительные интервалы» (Notion, mrobo2016)
- Интерпретация доверительного интервала: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Изображения персонажей: adminmrobo/fruitfly-lab-expressions (коммит ea5da3f). Они встроены в страницу и не загружаются извне.
- Данные симуляции, включая вес печений, — модельные данные для объяснения, а не реальные данные.

Автор: Ан Сансун · создано с помощью ИИ

Лицензия: _указать, когда будет определена_

---

<a id="vi"></a>

# Ước lượng điểm và khoảng tin cậy — bắt trung bình tổng thể bằng cân phòng thí nghiệm

Trang giải thích **2. Ước lượng thống kê · 2.1.a**

> Chỉ cân 100 cái bánh quy, vậy có thể nói gì về khối lượng trung bình của 10.000 cái?

Địa chỉ trang: https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html

Trang giải thích tương tác: cùng bốn nhân vật Tiến sĩ, Haru, Ruồi giấm và AbaBot lấy mẫu trực tiếp để học ước lượng điểm, phân phối trung bình mẫu và khoảng tin cậy.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc banner 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Mở xem |
|---|---|---|
| 한국어 | `index.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.html) |
| English | `index.en.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.en.html) |
| 中文 | `index.zh.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.zh.html) |
| 日本語 | `index.ja.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.uz.html) |
| Русский | `index.ru.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Mở xem](https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung trang này

| Ô | Nội dung | Thí nghiệm bạn tự chạy |
|---|---|---|
| ① Tổng thể · mẫu · thống kê | Tham số là giá trị chưa biết, thống kê là giá trị đã tính | Đặt mẫu lên biểu đồ 10.000 cái bánh quy |
| ② Ước lượng điểm | Trung bình tổng thể ≈ trung bình mẫu; vì sao phương sai mẫu chia cho n − 1 | So sánh ước lượng điểm lặp lại và chia phương sai (2.000 lần) |
| ③ Phân bố trung bình mẫu | Sai số chuẩn σ/√n | Gom 100 trung bình mẫu |
| ④ Khoảng tin cậy | x̄ ± z·σ/√n, mức tin cậy 90, 95, 99% | Tạo 100 khoảng tin cậy, ném vòng |
| Thử thách | Mức tin cậy càng cao càng tốt sao? (95% vs 99%) | Quyết định thắng thua bằng 200 lần tính lặp lại |

Trang có 10 câu kiểm tra, bong bóng giải thích thuật ngữ, chỉ mục tri thức và gói bản thể học · thư mục (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS ZIP).

## Tệp

```
.
├── index.html   # 해설 페이지 (HTML 파일 하나, 그림·데이터 모두 포함)
├── .nojekyll    # Jekyll 처리 끄기
└── README.md
```

- Không cần máy chủ, cài đặt hay thư viện ngoài. Chỉ có một yêu cầu bên ngoài: phông chữ (IBM Plex Sans KR).
- Tải `index.html` về và nhấp đúp là mở được ngay.

## Công bố bằng GitHub Pages

1. Tải toàn bộ tệp trong thư mục này lên kho `statistics_note_ch04_Statistical-Estimation_01_a`. Cũng tải lên `.nojekyll` (tệp ẩn).
   ```bash
   git init
   git add .
   git commit -m "2.1.a 점추정과 신뢰구간 공개"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/statistics_note_ch04_Statistical-Estimation_01_a.git
   git push -u origin main
   ```
2. Vào **Settings → Pages** của kho, chọn Source là **Deploy from a branch**, Branch là **main / (root)** rồi Save.
3. Sau 1–2 phút sẽ mở được ở địa chỉ trang trên.

## Trích dẫn trang này

Ahn Sangsun (2026). Ước lượng điểm và khoảng tin cậy — dùng cân phòng thí nghiệm để ước lượng trung bình tổng thể. Bảng giải thích Phòng thí nghiệm AI 2.1.a, v1.0. https://adminmrobo.github.io/statistics_note_ch04_Statistical-Estimation_01_a/index.vi.html

## Nguồn và ghi công

- Tài liệu chính: ghi chú bài giảng 「2.1.a Ước lượng thống kê: ước lượng điểm và khoảng tin cậy」 (Notion, mrobo2016)
- Diễn giải khoảng tin cậy: Neyman, J. (1937). *Philosophical Transactions of the Royal Society of London. Series A*. DOI [10.1098/rsta.1937.0005](https://doi.org/10.1098/rsta.1937.0005)
- Hình nhân vật: adminmrobo/fruitfly-lab-expressions (commit ea5da3f). Đã đưa vào trong trang nên không tải từ bên ngoài.
- Dữ liệu mô phỏng như khối lượng bánh là mô hình minh họa, không phải dữ liệu thực.

Tác giả: Ahn Sangsun · có hỗ trợ bởi AI

Giấy phép: _ghi khi đã quyết định_
