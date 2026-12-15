---
layout: page
title: Excel → EPUB
---

{% raw %}
<script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>

<style>
  .excel2epub-app {
    --e2e-bg: #ffffff;
    --e2e-text: #1f2937;
    --e2e-muted: #64748b;
    --e2e-border: #cbd5e1;
    --e2e-primary: #ac4142;
    --e2e-primary-hover: #8f3536;
    --e2e-primary-soft: #fdf2f2;
    --e2e-primary-border: #f3c6c6;
    --e2e-danger: #dc2626;

    max-width: 920px;
    margin: 1.5rem auto;
    padding: 24px;
    background-color: var(--e2e-bg);
    color: var(--e2e-text);
    border: 1px solid #e2e8f0;
    border-radius: 12px;
    box-shadow: 0 4px 16px rgba(15, 23, 42, 0.04);
    font-family: -apple-system, BlinkMacSystemFont, "Pretendard", "Malgun Gothic", sans-serif;
    line-height: 1.5;
    text-align: left;
  }

  .excel2epub-app *,
  .excel2epub-app *::before,
  .excel2epub-app *::after {
    box-sizing: border-box;
  }

  .excel2epub-app .e2e-subtitle {
    font-size: 0.92rem;
    color: var(--e2e-muted);
    margin: 0 0 20px 0;
  }

  .excel2epub-app .e2e-drop-zone {
    border: 2px dashed var(--e2e-border);
    border-radius: 10px;
    padding: 32px 20px;
    text-align: center;
    cursor: pointer;
    transition: all 0.15s ease;
    background-color: #f8fafc;
    margin-bottom: 20px;
  }

  .excel2epub-app .e2e-drop-zone:hover,
  .excel2epub-app .e2e-drop-zone.dragover {
    border-color: var(--e2e-primary);
    background-color: var(--e2e-primary-soft);
  }

  .excel2epub-app .e2e-drop-title {
    font-size: 1rem;
    font-weight: 600;
    color: var(--e2e-text);
    margin: 0 0 4px 0;
  }

  .excel2epub-app .e2e-drop-desc {
    font-size: 0.85rem;
    color: var(--e2e-muted);
    display: block;
  }

  .excel2epub-app .e2e-meta-bar {
    display: grid;
    grid-template-columns: 2fr 1.1fr 0.9fr 1fr;
    gap: 12px;
    margin-bottom: 22px;
    padding: 14px;
    background-color: #f8fafc;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
  }

  .excel2epub-app .e2e-meta-field label {
    display: block;
    font-size: 0.78rem;
    font-weight: 600;
    color: var(--e2e-muted);
    margin-bottom: 4px;
  }

  .excel2epub-app .e2e-meta-field input {
    width: 100%;
    padding: 7px 10px;
    border: 1px solid var(--e2e-border);
    border-radius: 6px;
    font-size: 0.9rem;
    color: var(--e2e-text);
    background-color: #ffffff;
    outline: none;
    margin: 0;
  }

  .excel2epub-app .e2e-meta-field input:focus {
    border-color: var(--e2e-primary);
    box-shadow: 0 0 0 3px rgba(172, 65, 66, 0.14);
  }

  .excel2epub-app .e2e-section-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 10px;
    flex-wrap: wrap;
    gap: 8px;
  }

  .excel2epub-app .e2e-section-title {
    font-size: 1.05rem;
    font-weight: 700;
    color: var(--e2e-text);
  }

  .excel2epub-app .e2e-section-hint {
    font-size: 0.8rem;
    color: var(--e2e-muted);
  }

  .excel2epub-app .e2e-btn-add-divider {
    padding: 6px 12px;
    border: 1px solid var(--e2e-primary-border);
    background-color: var(--e2e-primary-soft);
    color: var(--e2e-primary);
    border-radius: 6px;
    font-size: 0.82rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.12s ease;
    line-height: 1.2;
    text-transform: none;
    letter-spacing: normal;
  }

  .excel2epub-app .e2e-btn-add-divider:hover {
    background-color: #fae5e5;
  }

  /* 헤더 설정 리스트 */
  .excel2epub-app .e2e-header-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin-bottom: 24px;
  }

  .excel2epub-app .e2e-header-row {
    display: grid;
    grid-template-columns: 64px 1fr 90px 92px 105px 122px;
    gap: 10px;
    align-items: center;
    padding: 10px 12px;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    background-color: #ffffff;
    transition: background 0.12s ease, border-color 0.12s ease;
  }

  .excel2epub-app .e2e-header-row.is-divider {
    background-color: #f8fafc;
    border-style: dashed;
    border-color: #94a3b8;
  }

  .excel2epub-app .e2e-header-row.dragging {
    opacity: 0.55;
    border-color: var(--e2e-primary);
    background-color: var(--e2e-primary-soft);
  }

  .excel2epub-app .e2e-header-row.mode-hidden {
    background-color: #f8fafc;
    opacity: 0.72;
  }

  .excel2epub-app .e2e-order-controls {
    display: flex;
    align-items: center;
    gap: 4px;
  }

  .excel2epub-app .e2e-drag-handle {
    cursor: grab;
    color: #94a3b8;
    font-weight: bold;
    padding: 2px 4px;
    user-select: none;
  }

  .excel2epub-app .e2e-btn-order {
    width: 24px;
    height: 24px;
    padding: 0;
    border: 1px solid var(--e2e-border);
    background-color: #f8fafc;
    border-radius: 4px;
    font-size: 0.75rem;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    color: #334155;
    line-height: 1;
  }

  .excel2epub-app .e2e-btn-order:hover:not(:disabled) {
    background-color: var(--e2e-primary-soft);
    border-color: var(--e2e-primary);
    color: var(--e2e-primary);
  }

  .excel2epub-app .e2e-btn-order:disabled {
    opacity: 0.35;
    cursor: not-allowed;
  }

  .excel2epub-app .e2e-col-name-wrap {
    overflow: hidden;
  }

  .excel2epub-app .e2e-col-name {
    font-weight: 700;
    font-size: 0.92rem;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .excel2epub-app .e2e-badge-toc {
    background-color: var(--e2e-primary-soft);
    color: var(--e2e-primary);
    border: 1px solid var(--e2e-primary-border);
    font-size: 0.7rem;
    font-weight: 700;
    padding: 0 5px;
    border-radius: 4px;
    flex-shrink: 0;
  }

  .excel2epub-app .e2e-col-sample {
    font-size: 0.78rem;
    color: var(--e2e-muted);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .excel2epub-app .e2e-toc-check-label {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 5px;
    padding: 6px 8px;
    border: 1px solid var(--e2e-border);
    border-radius: 6px;
    font-size: 0.8rem;
    font-weight: 600;
    color: #334155;
    background-color: #f8fafc;
    cursor: pointer;
    user-select: none;
    white-space: nowrap;
    margin: 0;
  }

  .excel2epub-app .e2e-toc-check-label:has(input:checked) {
    background-color: var(--e2e-primary-soft);
    border-color: var(--e2e-primary);
    color: var(--e2e-primary);
  }

  .excel2epub-app .e2e-toc-check-label input {
    accent-color: var(--e2e-primary);
    cursor: pointer;
    margin: 0;
  }

  .excel2epub-app .e2e-size-input-wrap {
    display: flex;
    align-items: center;
    border: 1px solid var(--e2e-border);
    border-radius: 6px;
    background-color: #ffffff;
    overflow: hidden;
  }

  .excel2epub-app .e2e-size-input-wrap:focus-within {
    border-color: var(--e2e-primary);
  }

  .excel2epub-app .e2e-size-input-wrap input {
    width: 100%;
    border: none;
    padding: 6px 6px 6px 8px;
    font-size: 0.85rem;
    text-align: right;
    outline: none;
    min-width: 0;
    margin: 0;
    background: transparent;
  }

  .excel2epub-app .e2e-size-unit {
    padding: 0 7px 0 3px;
    font-size: 0.78rem;
    color: var(--e2e-muted);
    background-color: #f8fafc;
    border-left: 1px solid #e2e8f0;
    line-height: 28px;
    user-select: none;
  }

  .excel2epub-app select {
    width: 100%;
    padding: 7px 8px;
    border: 1px solid var(--e2e-border);
    border-radius: 6px;
    font-size: 0.85rem;
    background-color: #ffffff;
    color: var(--e2e-text);
    cursor: pointer;
    margin: 0;
  }

  .excel2epub-app select:focus {
    outline: none;
    border-color: var(--e2e-primary);
  }

  .excel2epub-app select.mode-both { border-left: 4px solid #334155; }
  .excel2epub-app select.mode-quiz { border-left: 4px solid #ac4142; }
  .excel2epub-app select.mode-answer { border-left: 4px solid #16a34a; }
  .excel2epub-app select.mode-hidden { border-left: 4px solid #94a3b8; }

  .excel2epub-app .e2e-divider-actions {
    grid-column: span 3;
    display: flex;
    justify-content: flex-end;
  }

  .excel2epub-app .e2e-btn-del-divider {
    padding: 6px 10px;
    border: none;
    background-color: #fee2e2;
    color: var(--e2e-danger);
    border-radius: 6px;
    font-size: 0.8rem;
    font-weight: 600;
    cursor: pointer;
    line-height: 1.2;
  }

  /* 실시간 미리보기 영역 */
  .excel2epub-app .e2e-preview-section {
    border-top: 1px solid #e2e8f0;
    padding-top: 22px;
    margin-bottom: 24px;
  }

  .excel2epub-app .e2e-preview-toolbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 12px;
    flex-wrap: wrap;
    gap: 8px;
  }

  .excel2epub-app .e2e-preview-chapter-tag {
    display: inline-block;
    margin-left: 8px;
    padding: 2px 9px;
    background-color: var(--e2e-primary-soft);
    color: var(--e2e-primary);
    border: 1px solid var(--e2e-primary-border);
    border-radius: 999px;
    font-size: 0.78rem;
    font-weight: 600;
  }

  .excel2epub-app .e2e-row-nav {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 0.88rem;
  }

  .excel2epub-app .e2e-btn-nav {
    padding: 5px 12px;
    border: 1px solid var(--e2e-border);
    background-color: #ffffff;
    color: var(--e2e-text);
    border-radius: 6px;
    font-size: 0.82rem;
    font-weight: 600;
    cursor: pointer;
    line-height: 1.2;
  }

  .excel2epub-app .e2e-btn-nav:hover:not(:disabled) {
    background-color: var(--e2e-primary-soft);
    border-color: var(--e2e-primary);
    color: var(--e2e-primary);
  }

  .excel2epub-app .e2e-btn-nav:disabled {
    opacity: 0.4;
    cursor: not-allowed;
  }

  .excel2epub-app .e2e-preview-spread {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
  }

  .excel2epub-app .e2e-ereader-frame {
    border: 2px solid #1e293b;
    border-radius: 10px;
    background-color: #ffffff;
    color: #000000;
    min-height: 340px;
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }

  .excel2epub-app .e2e-ereader-header {
    background-color: #f8fafc;
    border-bottom: 1px solid #cbd5e1;
    padding: 6px 12px;
    font-size: 0.78rem;
    font-weight: 700;
    color: #334155;
    display: flex;
    justify-content: space-between;
  }

  .excel2epub-app .e2e-ereader-screen {
    flex: 1;
    padding: 20px 18px;
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
    gap: 8px;
    font-family: serif;
    word-break: keep-all;
  }

  .excel2epub-app .e2e-preview-line {
    line-height: 1.45;
  }

  .excel2epub-app .e2e-preview-divider {
    border: none;
    border-top: 1px solid #334155;
    margin: 6px 0;
    width: 100%;
  }

  .excel2epub-app .e2e-empty-preview {
    text-align: center;
    color: #94a3b8;
    font-family: sans-serif;
    font-size: 0.85rem;
    margin-top: 24px;
  }

  .excel2epub-app .e2e-actions {
    display: flex;
    gap: 10px;
  }

  .excel2epub-app .e2e-btn-primary {
    flex: 1;
    padding: 13px 20px;
    border: none;
    border-radius: 8px;
    background-color: var(--e2e-primary);
    color: #ffffff;
    font-size: 1rem;
    font-weight: 700;
    cursor: pointer;
    transition: background 0.15s ease;
    line-height: 1.3;
    text-transform: none;
    letter-spacing: normal;
  }

  .excel2epub-app .e2e-btn-primary:hover:not(:disabled) {
    background-color: var(--e2e-primary-hover);
  }

  .excel2epub-app .e2e-btn-primary:disabled {
    background-color: #94a3b8;
    cursor: not-allowed;
  }

  .excel2epub-app .e2e-status-msg {
    font-size: 0.85rem;
    color: var(--e2e-danger);
    margin-bottom: 10px;
    min-height: 18px;
  }

  .excel2epub-app .e2e-hidden {
    display: none !important;
  }

  @media (max-width: 780px) {
    .excel2epub-app .e2e-meta-bar {
      grid-template-columns: 1fr 1fr;
    }
    .excel2epub-app .e2e-header-row {
      grid-template-columns: 1fr 1fr;
    }
    .excel2epub-app .e2e-order-controls,
    .excel2epub-app .e2e-col-name-wrap {
      grid-column: span 2;
    }
    .excel2epub-app .e2e-divider-actions {
      grid-column: span 1;
    }
    .excel2epub-app .e2e-preview-spread {
      grid-template-columns: 1fr;
    }
  }
</style>

<div class="excel2epub-app">
  <p class="e2e-subtitle">열 순서, 챕터(목차) 기준 열, 글자 크기(pt), 정렬, 구분선, 퀴즈/답변 면을 설정하고 실시간 미리보기 후 EPUB으로 저장합니다.</p>

  <div id="e2eDropZone" class="e2e-drop-zone">
    <p class="e2e-drop-title">여기에 .xlsx, .xls, .csv 파일을 드래그 앤 드롭하거나 클릭하세요 (1개 파일)</p>
    <span class="e2e-drop-desc">첫 번째 행(1행)을 헤더로 자동 인식합니다 · CSV 인코딩(UTF-8/EUC-KR) 자동 처리</span>
    <input type="file" id="e2eFileInput" accept=".xlsx,.xls,.csv,text/csv,application/vnd.ms-excel,application/vnd.openxmlformats-officedocument.spreadsheetml.sheet" hidden />
  </div>

  <div id="e2eStatusMsg" class="e2e-status-msg"></div>

  <div id="e2eWorkspace" class="e2e-hidden">
    <div class="e2e-meta-bar">
      <div class="e2e-meta-field">
        <label for="e2eBookTitleInput">도서 제목 (기본: 원본 파일명)</label>
        <input type="text" id="e2eBookTitleInput" />
      </div>
      <div class="e2e-meta-field">
        <label for="e2eBookAuthorInput">저자 (자동 오늘 날짜)</label>
        <input type="text" id="e2eBookAuthorInput" />
      </div>
      <div class="e2e-meta-field">
        <label>총 단어(행) 수</label>
        <input type="text" id="e2eRowCountDisplay" readonly style="background:#f1f5f9; color:#475569;" />
      </div>
      <div class="e2e-meta-field">
        <label>생성될 챕터(목차) 수</label>
        <input type="text" id="e2eTocCountDisplay" readonly style="background:#fdf2f2; color:#ac4142; font-weight:700; border-color:#f3c6c6;" />
      </div>
    </div>

    <div class="e2e-section-header">
      <div>
        <span class="e2e-section-title">헤더(열) 및 구분선 구성</span>
        <span class="e2e-section-hint"> · <strong>챕터</strong>를 체크한 열의 값이 바뀔 때만 새 목차로 묶입니다 (숨김 열도 체크 가능)</span>
      </div>
      <button type="button" id="e2eAddDividerBtn" class="e2e-btn-add-divider">+ 구분선 (----) 추가</button>
    </div>
    <div id="e2eHeaderList" class="e2e-header-list"></div>

    <div class="e2e-preview-section">
      <div class="e2e-preview-toolbar">
        <div>
          <span class="e2e-section-title">EPUB 실시간 미리보기</span>
          <span id="e2ePreviewChapterTag" class="e2e-preview-chapter-tag">목차: 전체 단어장</span>
        </div>
        <div class="e2e-row-nav">
          <button type="button" id="e2ePrevRowBtn" class="e2e-btn-nav">◀ 이전 단어</button>
          <span id="e2ePreviewRowIndicator">1 / 1</span>
          <button type="button" id="e2eNextRowBtn" class="e2e-btn-nav">다음 단어 ▶</button>
        </div>
      </div>

      <div id="e2ePreviewSpread" class="e2e-preview-spread">
        <div class="e2e-ereader-frame">
          <div class="e2e-ereader-header">
            <span>홀수면 (퀴즈 페이지)</span>
            <span>양면 + 퀴즈</span>
          </div>
          <div id="e2ePreviewQuizScreen" class="e2e-ereader-screen"></div>
        </div>

        <div id="e2ePreviewAnswerFrame" class="e2e-ereader-frame">
          <div class="e2e-ereader-header">
            <span>짝수면 (답변 페이지)</span>
            <span>양면 + 답변</span>
          </div>
          <div id="e2ePreviewAnswerScreen" class="e2e-ereader-screen"></div>
        </div>
      </div>
    </div>

    <div class="e2e-actions">
      <button type="button" id="e2eDownloadBtn" class="e2e-btn-primary">EPUB 단어장 생성 및 다운로드</button>
    </div>
  </div>
</div>

<script>
  (function () {
    function getTodayDateString() {
      const now = new Date();
      const yyyy = now.getFullYear();
      const mm = String(now.getMonth() + 1).padStart(2, "0");
      const dd = String(now.getDate()).padStart(2, "0");
      return `${yyyy}-${mm}-${dd}`;
    }

    const dropZone = document.getElementById("e2eDropZone");
    const fileInput = document.getElementById("e2eFileInput");
    const statusMsg = document.getElementById("e2eStatusMsg");
    const workspace = document.getElementById("e2eWorkspace");
    const bookTitleInput = document.getElementById("e2eBookTitleInput");
    const bookAuthorInput = document.getElementById("e2eBookAuthorInput");
    const rowCountDisplay = document.getElementById("e2eRowCountDisplay");
    const tocCountDisplay = document.getElementById("e2eTocCountDisplay");
    const addDividerBtn = document.getElementById("e2eAddDividerBtn");
    const headerListEl = document.getElementById("e2eHeaderList");
    const previewChapterTag = document.getElementById("e2ePreviewChapterTag");
    const prevRowBtn = document.getElementById("e2ePrevRowBtn");
    const nextRowBtn = document.getElementById("e2eNextRowBtn");
    const previewRowIndicator = document.getElementById("e2ePreviewRowIndicator");
    const previewQuizScreen = document.getElementById("e2ePreviewQuizScreen");
    const previewAnswerScreen = document.getElementById("e2ePreviewAnswerScreen");
    const previewAnswerFrame = document.getElementById("e2ePreviewAnswerFrame");
    const previewSpread = document.getElementById("e2ePreviewSpread");
    const downloadBtn = document.getElementById("e2eDownloadBtn");

    bookAuthorInput.value = getTodayDateString();

    let rowsData = [];
    let itemsConfig = [];
    let previewIndex = 0;
    let draggedIdx = null;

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
      if (e.dataTransfer.files.length > 0) {
        processFile(e.dataTransfer.files[0]);
      }
    });

    fileInput.addEventListener("change", (e) => {
      if (e.target.files.length > 0) {
        processFile(e.target.files[0]);
      }
      fileInput.value = "";
    });

    addDividerBtn.addEventListener("click", () => {
      itemsConfig.push({
        type: "divider",
        id: crypto.randomUUID(),
        name: "구분선 (----)",
        mode: "both",
      });
      renderHeaderList();
      renderPreview();
    });

    prevRowBtn.addEventListener("click", () => {
      if (previewIndex > 0) {
        previewIndex--;
        renderPreview();
      }
    });

    nextRowBtn.addEventListener("click", () => {
      if (previewIndex < rowsData.length - 1) {
        previewIndex++;
        renderPreview();
      }
    });

    async function decodeCsvBuffer(buffer) {
      const bytes = new Uint8Array(buffer);
      if (bytes.length >= 3 && bytes[0] === 0xef && bytes[1] === 0xbb && bytes[2] === 0xbf) {
        return new TextDecoder("utf-8").decode(bytes.subarray(3));
      }
      try {
        return new TextDecoder("utf-8", { fatal: true }).decode(bytes);
      } catch (e) {
        return new TextDecoder("euc-kr").decode(bytes);
      }
    }

    async function processFile(file) {
      statusMsg.textContent = "";
      const ext = file.name.split(".").pop().toLowerCase();

      if (!["xlsx", "xls", "csv"].includes(ext)) {
        statusMsg.textContent = ".xlsx, .xls, .csv 파일만 지원합니다.";
        return;
      }

      try {
        const buffer = await file.arrayBuffer();
        let workbook;

        if (ext === "csv") {
          const csvText = await decodeCsvBuffer(buffer);
          workbook = XLSX.read(csvText, { type: "string" });
        } else {
          workbook = XLSX.read(buffer, { type: "array" });
        }

        const firstSheetName = workbook.SheetNames[0];
        const worksheet = workbook.Sheets[firstSheetName];
        const rawMatrix = XLSX.utils.sheet_to_json(worksheet, { header: 1, defval: "" });

        const nonEmptyRows = rawMatrix.filter((row) =>
          row.some((cell) => String(cell).trim() !== "")
        );

        if (nonEmptyRows.length < 2) {
          statusMsg.textContent = "헤더 행과 최소 1개 이상의 데이터 행이 필요합니다.";
          return;
        }

        const headerRow = nonEmptyRows[0];
        const bodyRows = nonEmptyRows.slice(1);

        itemsConfig = [];
        headerRow.forEach((h, idx) => {
          const headerName = String(h).trim() || `열 ${idx + 1}`;
          const firstNonEmptyCell = bodyRows.find((r) => String(r[idx] ?? "").trim() !== "");
          const sampleVal = firstNonEmptyCell ? String(firstNonEmptyCell[idx]).trim() : "(비어 있음)";

          const isFirst = idx === 0;
          itemsConfig.push({
            type: "column",
            id: crypto.randomUUID(),
            colIndex: idx,
            name: headerName,
            sample: sampleVal,
            isChapter: false,
            fontSizePt: isFirst ? 20 : 13,
            align: "center",
            mode: isFirst ? "quiz" : "answer",
          });
        });

        rowsData = bodyRows.map((row) => {
          const obj = {};
          itemsConfig.forEach((item) => {
            if (item.type === "column") {
              obj[item.colIndex] = String(row[item.colIndex] ?? "").trim();
            }
          });
          return obj;
        });

        const baseName = file.name.replace(/\.(xlsx|xls|csv)$/i, "");
        bookTitleInput.value = baseName;
        bookAuthorInput.value = getTodayDateString();
        rowCountDisplay.value = `${rowsData.length}개`;
        previewIndex = 0;

        workspace.classList.remove("e2e-hidden");
        renderHeaderList();
        renderPreview();
      } catch (err) {
        console.error(err);
        statusMsg.textContent = "파일을 읽는 중 오류가 발생했습니다. 손상되지 않은 파일인지 확인해 주세요.";
      }
    }

    function moveItem(fromIdx, toIdx) {
      if (toIdx < 0 || toIdx >= itemsConfig.length) return;
      const [moved] = itemsConfig.splice(fromIdx, 1);
      itemsConfig.splice(toIdx, 0, moved);
      renderHeaderList();
      renderPreview();
    }

    function removeItem(idx) {
      itemsConfig.splice(idx, 1);
      renderHeaderList();
      renderPreview();
    }

    function getChapterColumns() {
      return itemsConfig.filter((item) => item.type === "column" && item.isChapter);
    }

    function getRowChapterLabel(rowObj, chapterCols) {
      if (chapterCols.length === 0) return null;
      const parts = chapterCols
        .map((c) => rowObj[c.colIndex] || "")
        .filter((val) => val !== "");
      return parts.length > 0 ? parts.join(" · ") : "(미분류)";
    }

    function computeChapterPlan() {
      const chapterCols = getChapterColumns();
      if (chapterCols.length === 0) {
        return {
          totalChapters: 1,
          rowChapterLabels: rowsData.map(() => "전체 단어장 (1개 목차)"),
          chapterStarts: new Map([[0, bookTitleInput.value.trim() || "단어장"]]),
        };
      }

      const chapterStarts = new Map();
      const rowChapterLabels = [];
      let prevKey = null;

      rowsData.forEach((rowObj, idx) => {
        const key = chapterCols.map((c) => rowObj[c.colIndex] || "").join("\u0000");
        const label = getRowChapterLabel(rowObj, chapterCols);
        rowChapterLabels.push(label);

        if (idx === 0 || key !== prevKey) {
          chapterStarts.set(idx, label);
          prevKey = key;
        }
      });

      return {
        totalChapters: chapterStarts.size,
        rowChapterLabels,
        chapterStarts,
      };
    }

    function renderHeaderList() {
      headerListEl.innerHTML = "";

      itemsConfig.forEach((item, idx) => {
        const rowEl = document.createElement("div");
        const isDiv = item.type === "divider";
        rowEl.className = `e2e-header-row ${isDiv ? "is-divider" : ""} ${item.mode === "hidden" ? "mode-hidden" : ""}`;
        rowEl.draggable = true;

        rowEl.addEventListener("dragstart", () => {
          draggedIdx = idx;
          rowEl.classList.add("dragging");
        });
        rowEl.addEventListener("dragend", () => {
          rowEl.classList.remove("dragging");
          draggedIdx = null;
        });
        rowEl.addEventListener("dragover", (e) => {
          e.preventDefault();
        });
        rowEl.addEventListener("drop", (e) => {
          e.preventDefault();
          if (draggedIdx !== null && draggedIdx !== idx) {
            moveItem(draggedIdx, idx);
          }
        });

        if (isDiv) {
          rowEl.innerHTML = `
            <div class="e2e-order-controls">
              <span class="e2e-drag-handle" title="드래그하여 순서 변경">⋮⋮</span>
              <button type="button" class="e2e-btn-order btn-up" ${idx === 0 ? "disabled" : ""} title="위로">↑</button>
              <button type="button" class="e2e-btn-order btn-down" ${idx === itemsConfig.length - 1 ? "disabled" : ""} title="아래로">↓</button>
            </div>
            <div class="e2e-col-name-wrap">
              <div class="e2e-col-name">──────────── (가로 구분선)</div>
              <div class="e2e-col-sample">위치를 이동해 항목 사이를 구분합니다</div>
            </div>
            <div class="e2e-divider-actions">
              <button type="button" class="e2e-btn-del-divider">선 삭제</button>
            </div>
            <div>
              <select class="sel-mode mode-${item.mode}" aria-label="표시 면">
                <option value="both" ${item.mode === "both" ? "selected" : ""}>양면 (모든 면)</option>
                <option value="quiz" ${item.mode === "quiz" ? "selected" : ""}>퀴즈 (홀수면)</option>
                <option value="answer" ${item.mode === "answer" ? "selected" : ""}>답변 (짝수면)</option>
                <option value="hidden" ${item.mode === "hidden" ? "selected" : ""}>숨김</option>
              </select>
            </div>
          `;

          rowEl.querySelector(".btn-up").addEventListener("click", () => moveItem(idx, idx - 1));
          rowEl.querySelector(".btn-down").addEventListener("click", () => moveItem(idx, idx + 1));
          rowEl.querySelector(".e2e-btn-del-divider").addEventListener("click", () => removeItem(idx));
          rowEl.querySelector(".sel-mode").addEventListener("change", (e) => {
            item.mode = e.target.value;
            renderHeaderList();
            renderPreview();
          });
        } else {
          rowEl.innerHTML = `
            <div class="e2e-order-controls">
              <span class="e2e-drag-handle" title="드래그하여 순서 변경">⋮⋮</span>
              <button type="button" class="e2e-btn-order btn-up" ${idx === 0 ? "disabled" : ""} title="위로">↑</button>
              <button type="button" class="e2e-btn-order btn-down" ${idx === itemsConfig.length - 1 ? "disabled" : ""} title="아래로">↓</button>
            </div>
            <div class="e2e-col-name-wrap">
              <div class="e2e-col-name">
                <span>${escapeXml(item.name)}</span>
                ${item.isChapter ? `<span class="e2e-badge-toc">챕터 기준</span>` : ""}
              </div>
              <div class="e2e-col-sample">예시: ${escapeXml(item.sample)}</div>
            </div>
            <div>
              <label class="e2e-toc-check-label" title="이 열의 값이 바뀔 때 새 목차(챕터)를 생성합니다">
                <input type="checkbox" class="chk-chapter" ${item.isChapter ? "checked" : ""} />
                <span>챕터</span>
              </label>
            </div>
            <div class="e2e-size-input-wrap">
              <input type="number" class="inp-size" min="6" max="72" step="1" value="${item.fontSizePt}" aria-label="글자 크기(pt)" />
              <span class="e2e-size-unit">pt</span>
            </div>
            <div>
              <select class="sel-align" aria-label="정렬">
                <option value="left" ${item.align === "left" ? "selected" : ""}>왼쪽 정렬</option>
                <option value="center" ${item.align === "center" ? "selected" : ""}>가운데 정렬</option>
                <option value="right" ${item.align === "right" ? "selected" : ""}>오른쪽 정렬</option>
              </select>
            </div>
            <div>
              <select class="sel-mode mode-${item.mode}" aria-label="표시 면">
                <option value="both" ${item.mode === "both" ? "selected" : ""}>양면 (모든 면)</option>
                <option value="quiz" ${item.mode === "quiz" ? "selected" : ""}>퀴즈 (홀수면)</option>
                <option value="answer" ${item.mode === "answer" ? "selected" : ""}>답변 (짝수면)</option>
                <option value="hidden" ${item.mode === "hidden" ? "selected" : ""}>숨김</option>
              </select>
            </div>
          `;

          rowEl.querySelector(".btn-up").addEventListener("click", () => moveItem(idx, idx - 1));
          rowEl.querySelector(".btn-down").addEventListener("click", () => moveItem(idx, idx + 1));

          rowEl.querySelector(".chk-chapter").addEventListener("change", (e) => {
            item.isChapter = e.target.checked;
            renderHeaderList();
            renderPreview();
          });

          rowEl.querySelector(".inp-size").addEventListener("input", (e) => {
            const val = parseFloat(e.target.value);
            if (!isNaN(val) && val > 0) {
              item.fontSizePt = val;
              renderPreview();
            }
          });

          rowEl.querySelector(".sel-align").addEventListener("change", (e) => {
            item.align = e.target.value;
            renderPreview();
          });

          rowEl.querySelector(".sel-mode").addEventListener("change", (e) => {
            item.mode = e.target.value;
            renderHeaderList();
            renderPreview();
          });
        }

        headerListEl.appendChild(rowEl);
      });
    }

    function isDualPageMode() {
      return itemsConfig.some((c) => c.mode === "quiz" || c.mode === "answer");
    }

    function getVisibleItemsForSide(rowObj, side) {
      return itemsConfig
        .filter((item) => {
          if (item.mode === "hidden") return false;
          if (item.mode === "both") return true;
          return item.mode === side;
        })
        .map((item) => {
          if (item.type === "divider") {
            return { type: "divider" };
          }
          return {
            type: "column",
            fontSizePt: item.fontSizePt,
            align: item.align,
            value: rowObj[item.colIndex] || "",
          };
        })
        .filter((item) => item.type === "divider" || item.value !== "");
    }

    function renderScreenContent(containerEl, items, emptyMessage) {
      containerEl.innerHTML = "";
      const hasContent = items.some((it) => it.type === "column");
      if (!hasContent && items.length === 0) {
        containerEl.innerHTML = `<div class="e2e-empty-preview">${emptyMessage}</div>`;
        return;
      }

      items.forEach((item) => {
        if (item.type === "divider") {
          const hr = document.createElement("hr");
          hr.className = "e2e-preview-divider";
          containerEl.appendChild(hr);
        } else {
          const div = document.createElement("div");
          div.className = "e2e-preview-line";
          div.style.fontSize = `${item.fontSizePt}pt`;
          div.style.textAlign = item.align;
          div.innerHTML = escapeXml(item.value).replace(/\r?\n/g, "<br/>");
          containerEl.appendChild(div);
        }
      });
    }

    function renderPreview() {
      if (rowsData.length === 0) return;

      const plan = computeChapterPlan();
      tocCountDisplay.value = `${plan.totalChapters}개`;

      const currentRow = rowsData[previewIndex];
      const isChapterStart = plan.chapterStarts.has(previewIndex);
      const currentChapterName = plan.rowChapterLabels[previewIndex];

      previewChapterTag.textContent = isChapterStart
        ? `★ 새 목차 시작: ${currentChapterName}`
        : `소속 목차: ${currentChapterName}`;

      previewRowIndicator.textContent = `${previewIndex + 1} / ${rowsData.length} 행`;
      prevRowBtn.disabled = previewIndex === 0;
      nextRowBtn.disabled = previewIndex >= rowsData.length - 1;

      const dual = isDualPageMode();
      const quizItems = getVisibleItemsForSide(currentRow, "quiz");
      renderScreenContent(previewQuizScreen, quizItems, "표시할 항목이 없습니다.");

      if (dual) {
        previewAnswerFrame.classList.remove("e2e-hidden");
        previewSpread.style.gridTemplateColumns = "1fr 1fr";
        const answerItems = getVisibleItemsForSide(currentRow, "answer");
        renderScreenContent(previewAnswerScreen, answerItems, "답변면에 표시할 항목이 없습니다.");
      } else {
        previewAnswerFrame.classList.add("e2e-hidden");
        previewSpread.style.gridTemplateColumns = "1fr";
      }
    }

    function escapeXml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&apos;");
    }

    function buildPageHtml(pageTitle, items) {
      const blocks = items
        .map((item) => {
          if (item.type === "divider") {
            return `    <hr class="divider"/>`;
          }
          const safeText = escapeXml(item.value).replace(/\r?\n/g, "<br/>");
          return `    <div class="field" style="font-size:${item.fontSizePt}pt; text-align:${item.align};">${safeText}</div>`;
        })
        .join("\n");

      return `<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="ko" lang="ko">
<head>
  <meta charset="UTF-8"/>
  <title>${escapeXml(pageTitle)}</title>
  <link rel="stylesheet" type="text/css" href="style.css"/>
</head>
<body>
  <div class="card">
${blocks || '    <div class="field" style="text-align:center; color:#888;">(빈 페이지)</div>'}
  </div>
</body>
</html>`;
    }

    async function generateVocabEpub() {
      const zip = new JSZip();
      const bookId = `urn:uuid:${crypto.randomUUID()}`;
      const bookTitle = bookTitleInput.value.trim() || "단어장";
      const author = bookAuthorInput.value.trim() || getTodayDateString();
      const modifiedDate = new Date().toISOString().replace(/\.\d+Z$/, "Z");
      const dual = isDualPageMode();
      const plan = computeChapterPlan();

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
html, body {
  margin: 0;
  padding: 0;
  font-family: serif;
  word-break: keep-all;
}
body {
  padding: 6% 7%;
  box-sizing: border-box;
}
.card {
  width: 100%;
  margin: 0;
}
.field {
  line-height: 1.45;
  margin-bottom: 0.55em;
}
.field:last-child {
  margin-bottom: 0;
}
hr.divider {
  border: none;
  border-top: 1px solid #333333;
  margin: 0.6em 0;
  width: 100%;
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

      let pageCounter = 0;

      function addEpubPage(pageTitle, items, tocLabel) {
        pageCounter++;
        const fileName = `page_${String(pageCounter).padStart(5, "0")}.xhtml`;
        const itemId = `p_${pageCounter}`;

        zip.file(`OEBPS/${fileName}`, buildPageHtml(pageTitle, items));
        manifestItems.push(
          `<item id="${itemId}" href="${fileName}" media-type="application/xhtml+xml"/>`
        );
        spineItems.push(`<itemref idref="${itemId}"/>`);

        if (tocLabel) {
          const safeTocLabel = escapeXml(tocLabel);
          const playOrder = ncxNavPoints.length + 1;
          navListItems.push(`      <li><a href="${fileName}">${safeTocLabel}</a></li>`);
          ncxNavPoints.push(`    <navPoint id="navPoint-${playOrder}" playOrder="${playOrder}">
      <navLabel><text>${safeTocLabel}</text></navLabel>
      <content src="${fileName}"/>
    </navPoint>`);
        }
      }

      rowsData.forEach((rowObj, idx) => {
        const wordNum = idx + 1;
        const quizItems = getVisibleItemsForSide(rowObj, "quiz");
        const chapterTitle = plan.chapterStarts.get(idx) || null;
        const baseTitle = chapterTitle || `단어 ${wordNum}`;

        if (dual) {
          addEpubPage(`${baseTitle} (퀴즈)`, quizItems, chapterTitle);
          const answerItems = getVisibleItemsForSide(rowObj, "answer");
          addEpubPage(`${baseTitle} (답변)`, answerItems, null);
        } else {
          addEpubPage(baseTitle, quizItems, chapterTitle);
        }
      });

      const safeBookTitle = escapeXml(bookTitle);
      const safeAuthor = escapeXml(author);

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

      const blob = await zip.generateAsync({
        type: "blob",
        mimeType: "application/epub+zip",
        compression: "DEFLATE",
      });

      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `${bookTitle}.epub`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      setTimeout(() => URL.revokeObjectURL(url), 1000);
    }

    downloadBtn.addEventListener("click", async () => {
      if (rowsData.length === 0) return;
      downloadBtn.disabled = true;
      downloadBtn.textContent = "EPUB 생성 중...";
      try {
        await generateVocabEpub();
      } catch (err) {
        console.error(err);
        statusMsg.textContent = "EPUB 생성 중 오류가 발생했습니다.";
      } finally {
        downloadBtn.disabled = false;
        downloadBtn.textContent = "EPUB 단어장 생성 및 다운로드";
      }
    });
  })();
</script>
{% endraw %}