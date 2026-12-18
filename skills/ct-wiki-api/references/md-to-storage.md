# common Markdown → Confluence storage 대응표

[md-format.md](../../ct-docs-md-create/references/md-format.md) 포맷의 Markdown을 storage XHTML로 바꿀 때 이 표를 따른다.

## 블록 요소

| common 문법 | storage 요소 |
|---|---|
| `#` | 본문에 넣지 않는다. 새 페이지는 이 문구를 페이지 제목으로 쓰고, 기존 페이지는 제목을 유지한다 |
| `##` / `###` | `<h2>` / `<h3>` |
| 문단 | `<p>` |
| `1.` / `-` | `<ol><li>` / `<ul><li>` |
| `- **표제**: 설명` | `<li><strong>표제</strong>: 설명</li>` |
| GFM 표 | `<table><tbody><tr><th>`·`<td>` |
| `- [ ]` / `- [x]` | `<ac:task-list>` 안의 `<ac:task>` (`incomplete` / `complete`) |
| 코드 블록 | `code` 매크로 |
| ` ```mermaid ` | `<ac:image>` + `<ri:attachment>` |
| `> [!NOTE]` | `info` 매크로 |
| `> [!TIP]` | `tip` 매크로 |
| `> [!IMPORTANT]`, `> [!WARNING]` | `note` 매크로 |
| `> [!CAUTION]` | `warning` 매크로 |
| `<details><summary>` | `expand` 매크로 (`title` = summary 문구) |
| `>` 인용문 | `<blockquote>` |
| 각주 | 문서 끝 `<h2>참고</h2>`와 번호 목록 |

## 인라인 요소

| common 문법 | storage 요소 |
|---|---|
| 인라인 코드 | `<code>` |
| `**굵게**` | `<strong>` |
| `[문구](#앵커)` | `<ac:link ac:anchor="제목 문구"><ac:plain-text-link-body><![CDATA[문구]]></ac:plain-text-link-body></ac:link>` |
| 외부 URL 링크 | `<a href="URL">` |
| 다른 `.md` 링크 | `## 페이지 대응 표`로 찾은 페이지의 `<ac:link><ri:page ri:content-title="제목"/>…</ac:link>`. `#앵커`가 있으면 `ac:anchor`에 절 제목을 쓴다 |
| 로컬 이미지 | 파일을 첨부하고 `<ac:image>` + `<ri:attachment>` |
| 각주 표시 `[^1]` | `<sup>1</sup>` |

- 표 셀 안의 링크도 같은 규칙으로 바꿔라.

## 페이지 대응 표

`.md` 링크를 위키 페이지로 바꿀 때 원본 `.md`와 같은 디렉터리의 `wiki-pages.md`만 근거로 쓴다.

```markdown
| md 경로 | page id | 페이지 제목 |
| --- | --- | --- |
| pg_mall_order_payment.md | 354795839 | 01. 주문 결제 |
| ../../orderapi/.docs/pg_orderapi_order_payment.md | 354788911 | 02. 주문 결제 |
```

- `md 경로`는 `wiki-pages.md`가 있는 디렉터리 기준의 상대 경로다.
- 표에 없는 링크는 같은 상위 페이지의 제목으로 후보를 찾아라.
  후보는 dry-run 보고에 표시하고 사용자 승인을 받아라.
  승인한 행만 표에 추가하라.
- 후보가 없거나 승인받지 못한 링크는 경로를 인라인 코드로 표시하고 보고하라.
- 새 페이지를 만들면 그 `.md`의 행을 표에 추가하라.

## 링크 문구

- `.md` 링크 문구는 페이지 제목으로 바꿔라. 절 링크는 `<페이지 제목> - <절 제목>`으로 써라.
- 같은 제목이 다른 상위 페이지에 있으면 상위 구분 이름을 앞에 붙여라. 예: `mall 01. 주문 결제`
- 경로가 아닌 링크 문구(예: 절 이름)는 그대로 둬라.

## 매크로 형식

코드 블록:

```xml
<ac:structured-macro ac:name="code">
  <ac:parameter ac:name="language">java</ac:parameter>
  <ac:plain-text-body><![CDATA[원문 코드]]></ac:plain-text-body>
</ac:structured-macro>
```

- 언어가 없거나 `text`이면 `language` 파라미터를 빼라.
- 코드에 `]]>`가 있으면 `]]]]><![CDATA[>`로 나눠라.

콜아웃:

```xml
<ac:structured-macro ac:name="note">
  <ac:rich-text-body><p>본문</p></ac:rich-text-body>
</ac:structured-macro>
```

접기 영역:

```xml
<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">실행 로그</ac:parameter>
  <ac:rich-text-body><p>본문</p></ac:rich-text-body>
</ac:structured-macro>
```

이미지:

```xml
<p><ac:image ac:width="800"><ri:attachment ri:filename="order-flow-diagram-1.png"/></ac:image></p>
```

- `ac:width`는 PNG 폭을 `mmdc` 배율(`-s 2`)로 나눈 값이다. 이 값이 다이어그램의 100% 크기다.
- 나눈 값이 800보다 크면 800을 써라.

목차:

```xml
<ac:structured-macro ac:name="toc"/>
```

## 문장 줄바꿈

- 문장을 끝내는 마침표 뒤에 `<br/>`를 넣어라.
  원본에서 같은 줄에 이어진 문장도 나눠라.
- 적용 대상: 문단, 목록 항목, 표 셀, 콜아웃·접기 영역의 본문.
- 블록의 마지막 문장 뒤에는 넣지 마라.
- 다음 점은 문장 끝이 아니다: 인라인 코드와 코드 블록 안의 점, 숫자(`1.`, `2.5`), 파일명, URL.

예:

```xml
<p>mall이 사용자가 낼 금액을 계산한다.<br/>이 결과는 계산값이다.<br/>실제 결제는 4단계에서 일어난다.</p>
```

## 매크로 선택 규칙

- `##` 절이 4개 이상이면 목차를 넣어라.
  위치는 문서 정보 목록 다음이다. 문서 정보가 없으면 본문 첫머리에 둔다.

```xml
<p><strong>목차</strong></p>
<ac:structured-macro ac:name="toc"/>
```

- 대응표에 없는 문법은 `code` 매크로로 보존하라. 해당 문법을 보고하라.
- 텍스트의 `&`, `<`, `>`는 `&amp;`, `&lt;`, `&gt;`로 바꿔라.
- 이름 있는 HTML 엔티티는 `&nbsp;`, `&mdash;`처럼 `check-body`가 인식하는 것만 써라. 나머지는 문자 그대로 써라.

## Mermaid 변환

- 다이어그램마다 `.mmd` 파일을 만들고 PNG로 바꿔라.

```powershell
mmdc -i <문서명>-diagram-<순번>.mmd -o <문서명>-diagram-<순번>.png -s 2 -b white -t neutral
```

- 블록 안의 `%%{init: ...}%%` 지시문은 그대로 둬라. 지시문의 테마가 `-t neutral`보다 우선한다.

- 파일명의 `<문서명>`에는 `.md` 파일명(확장자 제외)을 쓴다. 영문·숫자·`-`만 써라.
- 같은 페이지를 다시 게시하면 같은 파일명을 써라. `upload-attachment`가 기존 첨부를 갱신한다.
- `mmdc`는 `PUPPETEER_EXECUTABLE_PATH`로 지정한 Chrome을 쓴다.
- 변수가 없거나 변환에 실패하면 그 다이어그램을 `code` 매크로(`language` 생략)로 표시하라. 실패 원인을 보고하라.
