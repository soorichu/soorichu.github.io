---
layout: page
title: TXT → EPUB
---

{% raw %}
<script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>

<style>
  .txt2epub-app {
    --t2e-bg: #ffffff;
    --t2e-text: #0f172a;
    --t2e-muted: #64748b;
    --t2e-border: #cbd5e1;
    --t2e-primary: #2563eb;
    --t2e-primary-hover: #1d4ed8;
    --t2e-success: #16a34a;
    --t2e-danger: #dc2626;

    max-width: 720px;
    margin: 1.5rem auto;
    padding: 24px;
    background-color: var(--t2e-bg);
    color: var(--t2e-text);
    border: 1px solid #e2e8f0;
    border-radius: 12px;
    box-shadow: 0 4px 16px rgba(15, 23, 42, 0.04);
    font-family: -apple-system, BlinkMacSystemFont, "Pretendard", "Malgun Gothic", sans-serif;
    line-height: 1.6;
    text-align: left;
  }

  .txt2epub-app *,
  .txt2epub-app *::before,
  .txt2epub-app *::after {
    box-sizing: border-box;
  }

  .txt2epub-app .t2e-subtitle {
    font-size: 0.92rem;
    color: var(--t2e-muted);
    margin: 0 0 20px 0;
  }

  .txt2epub-app .t2e-drop-zone {
    border: 2px dashed var(--t2e-border);
    border-radius: 10px;
    padding: 32px 20px;
    text-align: center;
    cursor: pointer;
    transition: all 0.15s ease;
    background-color: #f8fafc;
    margin-bottom: 20px;
  }

  .txt2epub-app .t2e-drop-zone:hover,
  .txt2epub-app .t2e-drop-zone.dragover {
    border-color: var(--t2e-primary);
    background-color: #eff6ff;
  }

  .txt2epub-app .t2e-drop-title {
    font-size: 1rem;
    font-weight: 600;
    color: var(--t2e-text);
    margin: 0 0 6px 0;
  }

  .txt2epub-app .t2e-drop-desc {
    font-size: 0.85rem;
    color: var(--t2e-muted);
    display: block;
  }

  .txt2epub-app .t2e-control-group {
    margin-bottom: 18px;
  }

  .txt2epub-app .t2e-label {
    display: block;
    font-size: 0.9rem;
    font-weight: 600;
    color: var(--t2e-text);
    margin-bottom: 6px;
  }

  .txt2epub-app .t2e-input {
    width: 100%;
    padding: 10px 12px;
    border: 1px solid var(--t2e-border);
    border-radius: 8px;
    font-size: 0.95rem;
    color: var(--t2e-text);
    background-color: #ffffff;
    outline: none;
    margin: 0;
  }

  .txt2epub-app .t2e-input:focus {
    border-color: var(--t2e-primary);
    box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.12);
  }

  .txt2epub-app .t2e-hint {
    font-size: 0.82rem;
    color: var(--t2e-muted);
    margin: 6px 0 0 0;
  }

  .txt2epub-app .t2e-hint code {
    background: #f1f5f9;
    padding: 2px 5px;
    border-radius: 4px;
    font-family: monospace;
    font-size: 0.85em;
    color: #334155;
  }

  .txt2epub-app .t2e-status-msg {
    font-size: 0.85rem;
    color: var(--t2e-danger);
    margin-bottom: 12px;
    min-height: 20px;
  }

  .txt2epub-app .t2e-actions {
    display: flex;
    gap: 10px;
    margin-bottom: 18px;
  }

  .txt2epub-app .t2e-btn {
    padding: 11px 18px;
    border: none;
    border-radius: 8px;
    font-size: 0.95rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.15s ease;
    line-height: 1.2;
    text-transform: none;
    letter-spacing: normal;
  }

  .txt2epub-app .t2e-btn-primary {
    background-color: var(--t2e-primary);
    color: #ffffff;
    flex: 1;
  }

  .txt2epub-app .t2e-btn-primary:hover:not(:disabled) {
    background-color: var(--t2e-primary-hover);
  }

  .txt2epub-app .t2e-btn-primary:disabled {
    background-color: #94a3b8;
    cursor: not-allowed;
  }

  .txt2epub-app .t2e-btn-secondary {
    background-color: #e2e8f0;
    color: #334155;
  }

  .txt2epub-app .t2e-btn-secondary:hover {
    background-color: #cbd5e1;
  }

  .txt2epub-app .t2e-file-list {
    list-style: none;
    padding: 0;
    margin: 0;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .txt2epub-app .t2e-file-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 14px;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    background-color: #ffffff;
    font-size: 0.9rem;
    margin: 0;
  }

  .txt2epub-app .t2e-file-info {
    display: flex;
    flex-direction: column;
    overflow: hidden;
    padding-right: 12px;
  }

  .txt2epub-app .t2e-file-name {
    font-weight: 600;
    color: var(--t2e-text);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .txt2epub-app .t2e-file-meta {
    font-size: 0.8rem;
    color: var(--t2e-muted);
    margin-top: 2px;
  }

  .txt2epub-app .t2e-badge-enc {
    display: inline-block;
    background-color: #e0f2fe;
    color: #0369a1;
    font-weight: 600;
    padding: 1px 6px;
    border-radius: 4px;
    font-size: 0.75rem;
    margin-right: 4px;
  }

  .txt2epub-app .t2e-file-actions {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-shrink: 0;
  }

  .txt2epub-app .t2e-btn-download {
    background-color: var(--t2e-success);
    color: #ffffff !important;
    text-decoration: none !important;
    padding: 6px 10px;
    font-size: 0.8rem;
    font-weight: 600;
    border-radius: 6px;
    line-height: 1.2;
  }

  .txt2epub-app .t2e-btn-remove {
    background-color: #fee2e2;
    color: var(--t2e-danger);
    padding: 6px 10px;
    font-size: 0.8rem;
    border-radius: 6px;
  }
</style>

<div class="txt2epub-app">
  <p class="t2e-subtitle">원본 인코딩(ANSI, EUC-KR, UTF-16 등)을 UTF-8로 자동 정규화한 뒤 EPUB으로 변환합니다.</p>

  <div id="t2eDropZone" class="t2e-drop-zone">
    <p class="t2e-drop-title">여기에 .txt 파일을 드래그 앤 드롭하거나 클릭해 선택하세요</p>
    <span class="t2e-drop-desc">한 번에 최대 10개까지 업로드 가능 (자동 UTF-8 변환 내장)</span>
    <input type="file" id="t2eFileInput" accept=".txt,text/plain" multiple hidden />
  </div>

  <div class="t2e-control-group">
    <label class="t2e-label" for="t2eChapterPattern">챕터 인식 패턴 (선택 사항)</label>
    <input
      type="text"
      id="t2eChapterPattern"
      class="t2e-input"
      placeholder="예: 제 {N}장, Chapter {N}, Chap {N}, 제 {N}화"
    />
    <p class="t2e-hint">
      <code>{N}</code> 자리에 숫자(1, 2, 10...)가 들어갑니다. 쉼표(<code>,</code>)로 여러 패턴을 동시에 지정할 수 있으며, 비워두거나 일치하는 챕터가 없으면 <strong>5,000자 단위</strong>로 자동 분할됩니다.
    </p>
  </div>

  <div id="t2eStatusMsg" class="t2e-status-msg"></div>

  <div class="t2e-actions">
    <button type="button" id="t2eConvertBtn" class="t2e-btn t2e-btn-primary" disabled>전체 변환 및 다운로드</button>
    <button type="button" id="t2eClearBtn" class="t2e-btn t2e-btn-secondary">목록 비우기</button>
  </div>

  <ul id="t2eFileList" class="t2e-file-list"></ul>
</div>

<script>
  (function () {
    const MAX_FILES = 10;
    const CHUNK_SIZE = 5000;
    const DEFAULT_AUTHOR = "Auther";

    const dropZone = document.getElementById("t2eDropZone");
    const fileInput = document.getElementById("t2eFileInput");
    const chapterPatternInput = document.getElementById("t2eChapterPattern");
    const convertBtn = document.getElementById("t2eConvertBtn");
    const clearBtn = document.getElementById("t2eClearBtn");
    const fileListEl = document.getElementById("t2eFileList");
    const statusMsg = document.getElementById("t2eStatusMsg");

    let fileItems = [];

    dropZone.addEventListener("click", () => fileInput.click());

    dropZone.addEventListener("dragover", (e) => {
      e.preventDefault();
      dropZone.classList.add("dragover");
    });

    dropZone.addEventListener("dragleave", () => {
      dropZone.classList.remove("dragover");
    });

    dropZone.addEventListener("drop", (e) => {
      e.preventDefault();
      dropZone.classList.remove("dragover");
      handleFiles(e.dataTransfer.files);
    });

    fileInput.addEventListener("change", (e) => {
      handleFiles(e.target.files);
      fileInput.value = "";
    });

    clearBtn.addEventListener("click", () => {
      fileItems.forEach((item) => {
        if (item.downloadUrl) URL.revokeObjectURL(item.downloadUrl);
      });
      fileItems = [];
      statusMsg.textContent = "";
      renderList();
    });

    function handleFiles(files) {
      statusMsg.textContent = "";
      const txtFiles = Array.from(files).filter((f) =>
        f.name.toLowerCase().endsWith(".txt")
      );

      if (txtFiles.length === 0) {
        statusMsg.textContent = ".txt 확장자 파일만 추가할 수 있습니다.";
        return;
      }

      const availableSlots = MAX_FILES - fileItems.length;
      if (availableSlots <= 0) {
        statusMsg.textContent = `최대 ${MAX_FILES}개까지만 등록할 수 있습니다.`;
        return;
      }

      if (txtFiles.length > availableSlots) {
        statusMsg.textContent = `최대 ${MAX_FILES}개 제한으로 인해 ${availableSlots}개 파일만 추가되었습니다.`;
      }

      const toAdd = txtFiles.slice(0, availableSlots);
      toAdd.forEach((file) => {
        const title = file.name.replace(/\.txt$/i, "");
        fileItems.push({
          id: crypto.randomUUID(),
          file,
          title,
          detectedEncoding: "",
          status: "대기 중",
          downloadUrl: null,
          chapterCount: 0,
        });
      });

      renderList();
    }

    function removeFile(id) {
      const target = fileItems.find((item) => item.id === id);
      if (target && target.downloadUrl) {
        URL.revokeObjectURL(target.downloadUrl);
      }
      fileItems = fileItems.filter((item) => item.id !== id);
      renderList();
    }

    function renderList() {
      fileListEl.innerHTML = "";
      convertBtn.disabled = fileItems.length === 0;

      fileItems.forEach((item) => {
        const li = document.createElement("li");
        li.className = "t2e-file-item";

        const sizeKB = (item.file.size / 1024).toFixed(1);
        const encBadge = item.detectedEncoding
          ? `<span class="t2e-badge-enc">${escapeXml(item.detectedEncoding)} → UTF-8</span>`
          : "";
        const chapterInfo = item.chapterCount > 0 ? ` · ${item.chapterCount}개 챕터` : "";

        li.innerHTML = `
          <div class="t2e-file-info">
            <span class="t2e-file-name">${escapeXml(item.title)}.epub</span>
            <span class="t2e-file-meta">${encBadge}${sizeKB} KB · ${item.status}${chapterInfo}</span>
          </div>
          <div class="t2e-file-actions">
            ${
              item.downloadUrl
                ? `<a class="t2e-btn-download" href="${item.downloadUrl}" download="${escapeXml(item.title)}.epub">다운로드</a>`
                : ""
            }
            <button type="button" class="t2e-btn t2e-btn-remove" data-id="${item.id}">삭제</button>
          </div>
        `;

        li.querySelector(".t2e-btn-remove").addEventListener("click", () => {
          removeFile(item.id);
        });

        fileListEl.appendChild(li);
      });
    }

    async function convertFileToUtf8(file) {
      const buffer = await file.arrayBuffer();
      const bytes = new Uint8Array(buffer);
      let decodedText = "";
      let detectedEncoding = "UTF-8";

      if (bytes.length >= 3 && bytes[0] === 0xef && bytes[1] === 0xbb && bytes[2] === 0xbf) {
        decodedText = new TextDecoder("utf-8").decode(bytes.subarray(3));
        detectedEncoding = "UTF-8 (BOM)";
      } else if (bytes.length >= 2 && bytes[0] === 0xff && bytes[1] === 0xfe) {
        decodedText = new TextDecoder("utf-16le").decode(bytes.subarray(2));
        detectedEncoding = "UTF-16 LE";
      } else if (bytes.length >= 2 && bytes[0] === 0xfe && bytes[1] === 0xff) {
        decodedText = new TextDecoder("utf-16be").decode(bytes.subarray(2));
        detectedEncoding = "UTF-16 BE";
      } else {
        try {
          decodedText = new TextDecoder("utf-8", { fatal: true }).decode(bytes);
          detectedEncoding = "UTF-8";
        } catch (e) {
          decodedText = new TextDecoder("euc-kr").decode(bytes);
          detectedEncoding = "EUC-KR/CP949";
        }
      }

      const cleaned = decodedText
        .replace(/^\uFEFF/, "")
        .replace(/\u0000/g, "")
        .normalize("NFC");

      const utf8Bytes = new TextEncoder().encode(cleaned);
      const pureUtf8Text = new TextDecoder("utf-8").decode(utf8Bytes);

      return { text: pureUtf8Text, encoding: detectedEncoding };
    }

    function buildChapterRegex(patternInput) {
      const raw = patternInput.trim();
      if (!raw) return null;

      const patterns = raw
        .split(",")
        .map((p) => p.trim())
        .filter(Boolean);

      if (patterns.length === 0) return null;

      const regexParts = patterns.map((pat) => {
        const escaped = pat.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
        return escaped.replace(/\\\{N\\\}/gi, "\\d+");
      });

      return new RegExp(`^\\s*(?:${regexParts.join("|")})(?:\\s*[:.\\-\\s].*)?$`, "i");
    }

    function splitIntoChapters(text, patternInput) {
      const normalized = text.replace(/\r\n/g, "\n").replace(/\r/g, "\n");
      const regex = buildChapterRegex(patternInput);

      if (regex) {
        const lines = normalized.split("\n");
        const chapters = [];
        let currentTitle = "프롤로그 / 시작";
        let currentLines = [];
        let matchedAny = false;

        for (const line of lines) {
          if (regex.test(line)) {
            if (matchedAny || currentLines.join("").trim().length > 0) {
              chapters.push({
                title: currentTitle,
                content: currentLines.join("\n").trim(),
              });
            }
            currentTitle = line.trim();
            currentLines = [];
            matchedAny = true;
          } else {
            currentLines.push(line);
          }
        }

        if (matchedAny) {
          if (currentLines.join("").trim().length > 0 || chapters.length === 0) {
            chapters.push({
              title: currentTitle,
              content: currentLines.join("\n").trim(),
            });
          }
          return chapters.filter((c) => c.content.length > 0 || c.title.length > 0);
        }
      }

      return splitByCharLength(normalized, CHUNK_SIZE);
    }

    function splitByCharLength(text, maxLen) {
      const chapters = [];
      let cursor = 0;
      let partIndex = 1;
      const totalLen = text.length;

      while (cursor < totalLen) {
        let end = Math.min(cursor + maxLen, totalLen);

        if (end < totalLen) {
          const nextNewline = text.indexOf("\n", end);
          const prevNewline = text.lastIndexOf("\n", end);

          if (nextNewline !== -1 && nextNewline - end < 300) {
            end = nextNewline + 1;
          } else if (prevNewline > cursor + maxLen * 0.7) {
            end = prevNewline + 1;
          }
        }

        const chunk = text.slice(cursor, end).trim();
        if (chunk.length > 0) {
          chapters.push({
            title: `제 ${partIndex}부`,
            content: chunk,
          });
          partIndex++;
        }
        cursor = end;
      }

      return chapters.length > 0 ? chapters : [{ title: "본문", content: "" }];
    }

    function escapeXml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&apos;");
    }

    function textToHtmlParagraphs(text) {
      return text
        .split("\n")
        .map((line) => line.trim())
        .filter((line) => line.length > 0)
        .map((line) => `  <p>${escapeXml(line)}</p>`)
        .join("\n");
    }

    async function generateEpubBlob(bookTitle, chapters) {
      const zip = new JSZip();
      const bookId = `urn:uuid:${crypto.randomUUID()}`;
      const modifiedDate = new Date().toISOString().replace(/\.\d+Z$/, "Z");

      zip.file("mimetype", "application/epub+zip", { compression: "STORE" });

      zip.file(
        "META-INF/container.xml",
        `<?xml version="1.0" encoding="UTF-8"?>
<container version="1.0" xmlns="urn:oasis:names:tc:opendocument:xmlns:container">
  <rootfiles>
    <rootfile full-path="OEBPS/content.opf" media-type="application/oebps-package+xml"/>
  </rootfiles>
</container>`
      );

      zip.file(
        "OEBPS/style.css",
        `@charset "UTF-8";
body {
  font-family: serif;
  line-height: 1.75;
  margin: 5% 6%;
  word-break: keep-all;
}
h1 {
  font-size: 1.35em;
  margin-bottom: 1.2em;
  padding-bottom: 0.4em;
  border-bottom: 1px solid #ccc;
}
p {
  text-indent: 1em;
  margin-top: 0;
  margin-bottom: 0.65em;
}`
      );

      const manifestItems = [
        `<item id="css" href="style.css" media-type="text/css"/>`,
        `<item id="ncx" href="toc.ncx" media-type="application/x-dtbncx+xml"/>`,
        `<item id="nav" href="nav.xhtml" media-type="application/xhtml+xml" properties="nav"/>`,
      ];
      const spineItems = [];
      const navListItems = [];
      const ncxNavPoints = [];

      chapters.forEach((chap, idx) => {
        const num = idx + 1;
        const fileName = `chapter_${String(num).padStart(4, "0")}.xhtml`;
        const itemId = `chap_${num}`;
        const safeChapTitle = escapeXml(chap.title);
        const bodyParagraphs = textToHtmlParagraphs(chap.content);

        const xhtml = `<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="ko" lang="ko">
<head>
  <meta charset="UTF-8"/>
  <title>${safeChapTitle}</title>
  <link rel="stylesheet" type="text/css" href="style.css"/>
</head>
<body>
  <h1>${safeChapTitle}</h1>
${bodyParagraphs}
</body>
</html>`;

        zip.file(`OEBPS/${fileName}`, xhtml);

        manifestItems.push(
          `<item id="${itemId}" href="${fileName}" media-type="application/xhtml+xml"/>`
        );
        spineItems.push(`<itemref idref="${itemId}"/>`);
        navListItems.push(`      <li><a href="${fileName}">${safeChapTitle}</a></li>`);
        ncxNavPoints.push(`    <navPoint id="navPoint-${num}" playOrder="${num}">
      <navLabel><text>${safeChapTitle}</text></navLabel>
      <content src="${fileName}"/>
    </navPoint>`);
      });

      const safeBookTitle = escapeXml(bookTitle);
      const safeAuthor = escapeXml(DEFAULT_AUTHOR);

      zip.file(
        "OEBPS/nav.xhtml",
        `<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:epub="http://www.idpf.org/2007/ops" xml:lang="ko" lang="ko">
<head>
  <meta charset="UTF-8"/>
  <title>목차</title>
</head>
<body>
  <nav epub:type="toc" id="toc">
    <h1>목차</h1>
    <ol>
${navListItems.join("\n")}
    </ol>
  </nav>
</body>
</html>`
      );

      zip.file(
        "OEBPS/toc.ncx",
        `<?xml version="1.0" encoding="UTF-8"?>
<ncx xmlns="http://www.daisy.org/z3986/2005/ncx/" version="2005-1">
  <head>
    <meta name="dtb:uid" content="${bookId}"/>
    <meta name="dtb:depth" content="1"/>
    <meta name="dtb:totalPageCount" content="0"/>
    <meta name="dtb:maxPageNumber" content="0"/>
  </head>
  <docTitle><text>${safeBookTitle}</text></docTitle>
  <navMap>
${ncxNavPoints.join("\n")}
  </navMap>
</ncx>`
      );

      zip.file(
        "OEBPS/content.opf",
        `<?xml version="1.0" encoding="UTF-8"?>
<package xmlns="http://www.idpf.org/2007/opf" version="3.0" unique-identifier="BookId">
  <metadata xmlns:dc="http://purl.org/dc/elements/1.1/">
    <dc:identifier id="BookId">${bookId}</dc:identifier>
    <dc:title>${safeBookTitle}</dc:title>
    <dc:creator>${safeAuthor}</dc:creator>
    <dc:language>ko</dc:language>
    <meta property="dcterms:modified">${modifiedDate}</meta>
  </metadata>
  <manifest>
    ${manifestItems.join("\n    ")}
  </manifest>
  <spine toc="ncx">
    ${spineItems.join("\n    ")}
  </spine>
</package>`
      );

      return await zip.generateAsync({
        type: "blob",
        mimeType: "application/epub+zip",
        compression: "DEFLATE",
      });
    }

    convertBtn.addEventListener("click", async () => {
      convertBtn.disabled = true;
      const pattern = chapterPatternInput.value;

      for (const item of fileItems) {
        try {
          item.status = "UTF-8 인코딩 변환 중...";
          renderList();

          const { text: utf8Text, encoding } = await convertFileToUtf8(item.file);
          item.detectedEncoding = encoding;

          item.status = "EPUB 생성 중...";
          renderList();

          const chapters = splitIntoChapters(utf8Text, pattern);
          const blob = await generateEpubBlob(item.title, chapters);

          if (item.downloadUrl) URL.revokeObjectURL(item.downloadUrl);
          item.downloadUrl = URL.createObjectURL(blob);
          item.chapterCount = chapters.length;
          item.status = "완료";
          renderList();

          const a = document.createElement("a");
          a.href = item.downloadUrl;
          a.download = `${item.title}.epub`;
          document.body.appendChild(a);
          a.click();
          document.body.removeChild(a);

          await new Promise((r) => setTimeout(r, 300));
        } catch (err) {
          console.error(err);
          item.status = "오류 발생";
          renderList();
        }
      }

      convertBtn.disabled = false;
    });
  })();
</script>
{% endraw %}