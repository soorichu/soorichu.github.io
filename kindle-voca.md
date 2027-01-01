---
layout: page
title: Kindle Vocab 추출기
---

{% raw %}
<script src="https://cdnjs.cloudflare.com/ajax/libs/sql.js/1.10.3/sql-wasm.js"></script>

<style>
  .kvoca-app {
    --kv-bg: #ffffff;
    --kv-text: #1f2937;
    --kv-muted: #64748b;
    --kv-border: #cbd5e1;
    --kv-primary: #ac4142;
    --kv-primary-hover: #8f3536;
    --kv-primary-soft: #fdf2f2;
    --kv-primary-border: #f3c6c6;
    --kv-danger: #dc2626;
    --kv-danger-soft: #fee2e2;
    --kv-success: #16a34a;

    max-width: 960px;
    margin: 1.5rem auto;
    padding: 24px;
    background-color: var(--kv-bg);
    color: var(--kv-text);
    border: 1px solid #e2e8f0;
    border-radius: 12px;
    box-shadow: 0 4px 16px rgba(15, 23, 42, 0.04);
    font-family: -apple-system, BlinkMacSystemFont, "Pretendard", "Malgun Gothic", sans-serif;
    line-height: 1.5;
    text-align: left;
  }

  .kvoca-app *,
  .kvoca-app *::before,
  .kvoca-app *::after {
    box-sizing: border-box;
  }

  /* 1단계: 기기 연결 버튼 + vocab.db 드롭존 */
  .kvoca-app .kv-top-actions {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
    margin-bottom: 12px;
  }

  .kvoca-app .kv-drop-zone {
    border: 2px dashed var(--kv-border);
    border-radius: 10px;
    padding: 28px 16px;
    text-align: center;
    cursor: pointer;
    transition: all 0.15s ease;
    background-color: #f8fafc;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    margin-bottom: 16px;
  }

  .kvoca-app .kv-drop-zone:hover,
  .kvoca-app .kv-drop-zone.dragover {
    border-color: var(--kv-primary);
    background-color: var(--kv-primary-soft);
  }

  .kvoca-app .kv-drop-zone.loaded {
    border-style: solid;
    border-color: var(--kv-success);
    background-color: #f0fdf4;
  }

  .kvoca-app .kv-drop-text {
    font-size: 0.95rem;
    font-weight: 600;
    color: var(--kv-text);
    margin: 0;
  }

  .kvoca-app .kv-drop-badge {
    display: inline-block;
    margin-top: 8px;
    font-size: 0.78rem;
    font-weight: 600;
    color: #166534;
    background-color: #dcfce7;
    padding: 2px 10px;
    border-radius: 999px;
  }

  /* 2단계: 사전 선택 영역 */
  .kvoca-app .kv-dict-step {
    border-top: 1px solid #e2e8f0;
    padding-top: 18px;
    margin-bottom: 18px;
  }

  .kvoca-app .kv-dict-grid {
    display: grid;
    grid-template-columns: 1fr 1.4fr 1fr;
    gap: 10px;
    align-items: stretch;
  }

  .kvoca-app .kv-dict-btn {
    padding: 16px 14px;
    border: 1px solid var(--kv-border);
    border-radius: 10px;
    background-color: #ffffff;
    color: var(--kv-text);
    font-size: 0.92rem;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.15s ease;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 4px;
    text-align: center;
  }

  .kvoca-app .kv-dict-btn:hover {
    border-color: var(--kv-primary);
    background-color: var(--kv-primary-soft);
    color: var(--kv-primary);
  }

  .kvoca-app .kv-dict-btn.active {
    border: 2px solid var(--kv-primary);
    background-color: var(--kv-primary-soft);
    color: var(--kv-primary);
  }

  .kvoca-app .kv-dict-drop {
    border-style: dashed;
    border-width: 2px;
    background-color: #f8fafc;
  }

  .kvoca-app .kv-dict-drop.dragover {
    border-color: var(--kv-primary);
    background-color: var(--kv-primary-soft);
  }

  .kvoca-app .kv-dict-sub {
    font-size: 0.78rem;
    font-weight: 400;
    color: var(--kv-muted);
  }

  /* 상태 메시지 & 저장 바 */
  .kvoca-app .kv-status {
    font-size: 0.85rem;
    color: var(--kv-danger);
    margin-bottom: 12px;
    min-height: 18px;
  }

  .kvoca-app .kv-status.info {
    color: #0369a1;
  }

  .kvoca-app .kv-status.success {
    color: #15803d;
  }

  .kvoca-app .kv-dirty-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 10px;
    padding: 12px 16px;
    background-color: #fffbeb;
    border: 1px solid #fcd34d;
    border-radius: 8px;
    margin-bottom: 16px;
    font-size: 0.85rem;
    color: #92400e;
  }

  /* 3단계: 책별 목록 */
  .kvoca-app .kv-book-step {
    border-top: 1px solid #e2e8f0;
    padding-top: 18px;
  }

  .kvoca-app .kv-list-toolbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 10px;
    margin-bottom: 12px;
    padding: 10px 14px;
    background-color: #f8fafc;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
  }

  .kvoca-app .kv-toolbar-left,
  .kvoca-app .kv-toolbar-right {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
  }

  .kvoca-app .kv-chk-label {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    font-size: 0.88rem;
    font-weight: 700;
    color: var(--kv-text);
    cursor: pointer;
    user-select: none;
    margin: 0;
  }

  .kvoca-app .kv-chk-label input,
  .kvoca-app .kv-book-chk {
    width: 17px;
    height: 17px;
    accent-color: var(--kv-primary);
    cursor: pointer;
    margin: 0;
    flex-shrink: 0;
  }

  .kvoca-app .kv-count-badge {
    font-size: 0.8rem;
    font-weight: 700;
    color: var(--kv-primary);
    background-color: var(--kv-primary-soft);
    border: 1px solid var(--kv-primary-border);
    padding: 3px 10px;
    border-radius: 999px;
  }

  .kvoca-app .kv-mode-badge {
    font-size: 0.78rem;
    font-weight: 600;
    color: #334155;
    background-color: #e2e8f0;
    padding: 3px 9px;
    border-radius: 999px;
  }

  .kvoca-app .kv-book-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .kvoca-app .kv-book-item {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 13px 15px;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    background-color: #ffffff;
    cursor: pointer;
    transition: border-color 0.12s ease, background-color 0.12s ease;
  }

  .kvoca-app .kv-book-item:hover {
    border-color: var(--kv-primary-border);
    background-color: #fdfcfc;
  }

  .kvoca-app .kv-book-item.selected {
    border-color: var(--kv-primary);
    background-color: var(--kv-primary-soft);
  }

  .kvoca-app .kv-book-main {
    flex: 1;
    min-width: 0;
  }

  .kvoca-app .kv-book-title {
    font-size: 0.96rem;
    font-weight: 700;
    color: var(--kv-text);
    margin: 0 0 2px 0;
    word-break: keep-all;
  }

  .kvoca-app .kv-book-meta {
    font-size: 0.8rem;
    color: var(--kv-muted);
    margin: 0;
  }

  /* 공통 버튼 */
  .kvoca-app .kv-btn {
    padding: 9px 15px;
    border: none;
    border-radius: 8px;
    font-size: 0.86rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.15s ease;
    line-height: 1.2;
    white-space: nowrap;
  }

  .kvoca-app .kv-btn:disabled {
    opacity: 0.45;
    cursor: not-allowed;
  }

  .kvoca-app .kv-btn-primary {
    background-color: var(--kv-primary);
    color: #ffffff;
  }

  .kvoca-app .kv-btn-primary:hover:not(:disabled) {
    background-color: var(--kv-primary-hover);
  }

  .kvoca-app .kv-btn-secondary {
    background-color: #e2e8f0;
    color: #334155;
  }

  .kvoca-app .kv-btn-secondary:hover:not(:disabled) {
    background-color: #cbd5e1;
  }

  .kvoca-app .kv-btn-outline {
    background-color: #ffffff;
    color: var(--kv-primary);
    border: 1px solid var(--kv-primary-border);
  }

  .kvoca-app .kv-btn-outline:hover:not(:disabled) {
    background-color: var(--kv-primary-soft);
  }

  .kvoca-app .kv-btn-danger {
    background-color: var(--kv-danger-soft);
    color: var(--kv-danger);
    border: 1px solid #fecaca;
  }

  .kvoca-app .kv-btn-danger:hover:not(:disabled) {
    background-color: #fecaca;
  }

  .kvoca-app .kv-empty {
    text-align: center;
    color: var(--kv-muted);
    padding: 28px 12px;
    border: 1px dashed var(--kv-border);
    border-radius: 10px;
    font-size: 0.9rem;
  }

  .kvoca-app .kv-hidden {
    display: none !important;
  }

  @media (max-width: 720px) {
    .kvoca-app .kv-dict-grid {
      grid-template-columns: 1fr;
    }
  }

    .kvoca-app .kv-source-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-bottom: 16px;
  }

  .kvoca-app .kv-source-card {
    border: 2px dashed var(--kv-border);
    border-radius: 10px;
    padding: 24px 16px;
    text-align: center;
    cursor: pointer;
    transition: all 0.15s ease;
    background-color: #f8fafc;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 6px;
    min-height: 128px;
  }

  .kvoca-app .kv-source-card:hover,
  .kvoca-app .kv-source-card.dragover {
    border-color: var(--kv-primary);
    background-color: var(--kv-primary-soft);
  }

  .kvoca-app .kv-source-card.loaded {
    border-style: solid;
    border-color: var(--kv-success);
    background-color: #f0fdf4;
  }

  .kvoca-app .kv-source-title {
    font-size: 0.98rem;
    font-weight: 700;
    color: var(--kv-text);
    margin: 0;
  }

  .kvoca-app .kv-source-desc {
    font-size: 0.8rem;
    color: var(--kv-muted);
    margin: 0;
  }

  @media (max-width: 720px) {
    .kvoca-app .kv-source-grid {
      grid-template-columns: 1fr;
    }
  }

</style>

<div class="kvoca-app">
  <!-- 1단계: 킨들 기기 연결 또는 vocab.db 직접 넣기 -->
  <div class="kv-source-grid">
    <div id="kvConnectCard" class="kv-source-card" role="button" tabindex="0">
      <p class="kv-source-title">킨들 기기 연결</p>
      <p class="kv-source-desc">드라이브(E: 등)로 잡히는 모델에서 vocab.db 자동 탐색</p>
      <button type="button" id="kvConnectKindleBtn" class="kv-btn kv-btn-primary" style="margin-top:4px;">킨들 기기 연결</button>
      <button type="button" id="kvReloadKindleBtn" class="kv-btn kv-btn-outline kv-hidden" style="margin-top:4px;">이전 킨들 다시 읽기</button>
    </div>

    <div id="kvDbDropZone" class="kv-source-card">
      <p class="kv-source-title">vocab.db 직접 넣기</p>
      <p class="kv-source-desc">MTP 연결 모델 · system/vocabulary 폴더의 vocab.db</p>
      <span id="kvDbBadge" class="kv-drop-badge kv-hidden"></span>
      <input type="file" id="kvDbInput" accept=".db,.sqlite,.sqlite3,application/octet-stream" hidden />
    </div>
  </div>

  <div id="kvStatus" class="kv-status"></div>

  <!-- 2단계: vocab.db 로드 후 나타나는 사전 선택 버튼 -->
  <div id="kvDictStep" class="kv-dict-step kv-hidden">
    <div class="kv-dict-grid">
      <button type="button" id="kvUseBuiltinDictBtn" class="kv-dict-btn">
        <span>내장 영한 사전 사용</span>
        <span class="kv-dict-sub">저장소 내장 Eng-Kor 사전</span>
      </button>

      <div id="kvCustomDictZone" class="kv-dict-btn kv-dict-drop" role="button" tabindex="0">
        <span>사용자 사전 넣기</span>
        <span id="kvCustomDictSub" class="kv-dict-sub">(.idx + .dict)를 끌어 넣어주세요.</span>
        <input type="file" id="kvDictInput" accept=".idx,.dict" multiple hidden />
      </div>

      <button type="button" id="kvNoDictBtn" class="kv-dict-btn">
        <span>사전 없이 하기</span>
        <span class="kv-dict-sub">단어 · 예문만 추출</span>
      </button>
    </div>
  </div>

  <!-- 삭제 발생 시 저장 안내 바 -->
  <div id="kvDirtyBar" class="kv-dirty-bar kv-hidden">
    <span>삭제 변경 사항이 반영되었습니다. 킨들에 적용하려면 DB를 저장하세요.</span>
    <div class="kv-toolbar-right">
      <button type="button" id="kvSaveToKindleBtn" class="kv-btn kv-btn-primary kv-hidden">킨들 vocab.db에 저장</button>
      <button type="button" id="kvDownloadDbBtn" class="kv-btn kv-btn-secondary">수정된 vocab.db 다운로드</button>
    </div>
  </div>

  <!-- 3단계: 책별 목록 -->
  <div id="kvBookStep" class="kv-book-step kv-hidden">
    <div class="kv-list-toolbar">
      <div class="kv-toolbar-left">
        <label class="kv-chk-label">
          <input type="checkbox" id="kvSelectAllChk" />
          <span>전체 선택</span>
        </label>
        <span id="kvCountBadge" class="kv-count-badge">선택 0 / 총 0권</span>
        <span id="kvModeBadge" class="kv-mode-badge"></span>
      </div>
      <div class="kv-toolbar-right">
        <button type="button" id="kvDownloadSelectedBtn" class="kv-btn kv-btn-primary" disabled>선택 다운로드</button>
        <button type="button" id="kvDeleteSelectedBtn" class="kv-btn kv-btn-danger" disabled>선택 삭제</button>
      </div>
    </div>

    <div id="kvBookList" class="kv-book-list"></div>
  </div>
</div>

<script>
  (function () {
    // 깃허브 저장소 내장 사전 경로 (파일명이 다르면 여기만 수정)
    const DICT_IDX_URL = "/assets/dict/E-K.idx";
    const DICT_DATA_URL = "/assets/dict/E-K.dict";

    const connectBtn = document.getElementById("kvConnectKindleBtn");
    const reloadBtn = document.getElementById("kvReloadKindleBtn");
    const dbDropZone = document.getElementById("kvDbDropZone");
    const dbInput = document.getElementById("kvDbInput");
    const dbBadge = document.getElementById("kvDbBadge");
    const statusEl = document.getElementById("kvStatus");

    const dictStep = document.getElementById("kvDictStep");
    const useBuiltinDictBtn = document.getElementById("kvUseBuiltinDictBtn");
    const customDictZone = document.getElementById("kvCustomDictZone");
    const customDictSub = document.getElementById("kvCustomDictSub");
    const dictInput = document.getElementById("kvDictInput");
    const noDictBtn = document.getElementById("kvNoDictBtn");

    const dirtyBar = document.getElementById("kvDirtyBar");
    const saveToKindleBtn = document.getElementById("kvSaveToKindleBtn");
    const downloadDbBtn = document.getElementById("kvDownloadDbBtn");

    const bookStep = document.getElementById("kvBookStep");
    const selectAllChk = document.getElementById("kvSelectAllChk");
    const countBadge = document.getElementById("kvCountBadge");
    const modeBadge = document.getElementById("kvModeBadge");
    const downloadSelectedBtn = document.getElementById("kvDownloadSelectedBtn");
    const deleteSelectedBtn = document.getElementById("kvDeleteSelectedBtn");
    const bookListEl = document.getElementById("kvBookList");

    const utf8Decoder = new TextDecoder("utf-8");

    let sqlPromise = null;
    let dbInstance = null;
    let dbFileHandle = null;
    let savedDirHandle = null;
    let isDirty = false;

    let allRecords = [];
    let selectedBookKeys = new Set();

    // 사전 모드: null | 'builtin' | 'custom' | 'none'
    let currentDictMode = null;
    let builtinCache = null; // { idxMap, dictBytes }
    let customIdxFile = null;
    let customDictFile = null;
    let activeIdxMap = null;
    let activeDictBytes = null;

    const IDB_NAME = "kindle-voca-handles";
    const IDB_STORE = "handles";
    const IDB_KEY = "kindle-root";

    function setStatus(msg, type = "error") {
      statusEl.textContent = msg;
      statusEl.className = "kv-status";
      if (type === "info") statusEl.classList.add("info");
      else if (type === "success") statusEl.classList.add("success");
    }

    function openHandleDb() {
      return new Promise((resolve, reject) => {
        const req = indexedDB.open(IDB_NAME, 1);
        req.onupgradeneeded = () => req.result.createObjectStore(IDB_STORE);
        req.onsuccess = () => resolve(req.result);
        req.onerror = () => reject(req.error);
      });
    }

    async function saveKindleHandle(handle) {
      try {
        const db = await openHandleDb();
        const tx = db.transaction(IDB_STORE, "readwrite");
        tx.objectStore(IDB_STORE).put(handle, IDB_KEY);
      } catch (e) {}
    }

    async function loadKindleHandle() {
      try {
        const db = await openHandleDb();
        return new Promise((resolve) => {
          const tx = db.transaction(IDB_STORE, "readonly");
          const req = tx.objectStore(IDB_STORE).get(IDB_KEY);
          req.onsuccess = () => resolve(req.result || null);
          req.onerror = () => resolve(null);
        });
      } catch (e) {
        return null;
      }
    }

    async function findVocabDbInDirectory(dirHandle) {
      try { return await dirHandle.getFileHandle("vocab.db"); } catch (e) {}
      try {
        const vocabDir = await dirHandle.getDirectoryHandle("vocabulary");
        return await vocabDir.getFileHandle("vocab.db");
      } catch (e) {}
      try {
        const sysDir = await dirHandle.getDirectoryHandle("system");
        const vocabDir = await sysDir.getDirectoryHandle("vocabulary");
        return await vocabDir.getFileHandle("vocab.db");
      } catch (e) {}
      return null;
    }

    async function readFromDirHandle(dirHandle) {
      setStatus("킨들에서 vocab.db를 찾는 중...", "info");
      const fileHandle = await findVocabDbInDirectory(dirHandle);
      if (!fileHandle) {
        setStatus("선택한 폴더에서 vocab.db를 찾지 못했습니다. 킨들 드라이브나 system/vocabulary 폴더를 선택해 주세요.");
        return;
      }
      dbFileHandle = fileHandle;
      const file = await fileHandle.getFile();
      await loadVocabDb(file, `자동 인식: ${dirHandle.name} / vocab.db`);
    }

    if (!("showDirectoryPicker" in window)) {
      connectBtn.disabled = true;
      connectBtn.textContent = "킨들 기기 연결 (Chrome/Edge 지원)";
    } else {
      loadKindleHandle().then((handle) => {
        if (handle) {
          savedDirHandle = handle;
          reloadBtn.classList.remove("kv-hidden");
        }
      });
    }

    connectBtn.addEventListener("click", async () => {
      if (!("showDirectoryPicker" in window)) return;
      try {
        const dirHandle = await window.showDirectoryPicker({
          id: "kindle-drive-picker",
          mode: "readwrite",
        });
        savedDirHandle = dirHandle;
        await saveKindleHandle(dirHandle);
        reloadBtn.classList.remove("kv-hidden");
        await readFromDirHandle(dirHandle);
      } catch (err) {
        if (err.name === "AbortError") return;
        try {
          const dirHandle = await window.showDirectoryPicker({
            id: "kindle-drive-picker",
            mode: "read",
          });
          savedDirHandle = dirHandle;
          await saveKindleHandle(dirHandle);
          reloadBtn.classList.remove("kv-hidden");
          await readFromDirHandle(dirHandle);
        } catch (e2) {
          if (e2.name === "AbortError") return;
          console.error(e2);
          setStatus("킨들 드라이브에 접근하지 못했습니다. 아래 영역에 vocab.db를 직접 넣어 주세요.");
        }
      }
    });

    reloadBtn.addEventListener("click", async () => {
      if (!savedDirHandle) return;
      try {
        let perm = await savedDirHandle.queryPermission({ mode: "read" });
        if (perm !== "granted") {
          perm = await savedDirHandle.requestPermission({ mode: "read" });
          if (perm !== "granted") {
            setStatus("킨들 폴더 읽기 권한이 필요합니다.");
            return;
          }
        }
        await readFromDirHandle(savedDirHandle);
      } catch (err) {
        console.error(err);
        setStatus("이전 킨들 드라이브를 열 수 없습니다. '킨들 기기 연결' 버튼으로 다시 선택해 주세요.");
      }
    });

    function getSqlInstance() {
      if (!sqlPromise) {
        sqlPromise = initSqlJs({
          locateFile: (file) =>
            `https://cdnjs.cloudflare.com/ajax/libs/sql.js/1.10.3/${file}`,
        });
      }
      return sqlPromise;
    }

    function bindDropZone(zone, input, onFiles) {
      zone.addEventListener("click", () => input.click());
      zone.addEventListener("dragover", (e) => {
        e.preventDefault();
        zone.classList.add("dragover");
      });
      zone.addEventListener("dragleave", () => zone.classList.remove("dragover"));
      zone.addEventListener("drop", (e) => {
        e.preventDefault();
        zone.classList.remove("dragover");
        if (e.dataTransfer.files.length > 0) onFiles(e.dataTransfer.files);
      });
      input.addEventListener("change", (e) => {
        if (e.target.files.length > 0) onFiles(e.target.files);
        input.value = "";
      });
    }

    bindDropZone(dbDropZone, dbInput, (files) => {
      dbFileHandle = null;
      loadVocabDb(files[0]);
    });

    bindDropZone(customDictZone, dictInput, (files) => handleCustomDictFiles(files));

    function formatDate(ms) {
      if (!ms) return "";
      const d = new Date(Number(ms));
      if (isNaN(d.getTime())) return "";
      const yyyy = d.getFullYear();
      const mm = String(d.getMonth() + 1).padStart(2, "0");
      const dd = String(d.getDate()).padStart(2, "0");
      return `${yyyy}-${mm}-${dd}`;
    }

    function escapeHtml(str) {
      return String(str || "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    function cleanDictText(rawHtml) {
      return String(rawHtml || "")
        .replace(/<br\s*\/?>/gi, " ")
        .replace(/<hr\s*\/?>/gi, " / ")
        .replace(/<[^>]*>/g, "")
        .replace(/&nbsp;/gi, " ")
        .replace(/&amp;/gi, "&")
        .replace(/&lt;/gi, "<")
        .replace(/&gt;/gi, ">")
        .replace(/&quot;/gi, '"')
        .replace(/\s+/g, " ")
        .trim();
    }

    function parseStarDictIdx(buffer) {
      const bytes = new Uint8Array(buffer);
      const view = new DataView(buffer);
      const map = new Map();
      const len = bytes.length;
      let pos = 0;

      while (pos < len) {
        let nullPos = pos;
        while (nullPos < len && bytes[nullPos] !== 0) nullPos++;
        if (nullPos + 9 > len) break;

        const key = utf8Decoder.decode(bytes.subarray(pos, nullPos));
        const offset = view.getUint32(nullPos + 1, false);
        const size = view.getUint32(nullPos + 5, false);

        if (!map.has(key)) map.set(key, [offset, size]);
        const lowerKey = key.toLowerCase();
        if (!map.has(lowerKey)) map.set(lowerKey, [offset, size]);

        pos = nullPos + 9;
      }
      return map;
    }

    function lookupMeaning(word, stem) {
      if (!activeIdxMap || !activeDictBytes) return "";
      const candidates = [
        stem,
        stem ? stem.toLowerCase() : "",
        word,
        word ? word.toLowerCase() : "",
      ].filter(Boolean);

      for (const key of candidates) {
        if (activeIdxMap.has(key)) {
          const [offset, size] = activeIdxMap.get(key);
          if (offset + size <= activeDictBytes.length) {
            const raw = utf8Decoder.decode(activeDictBytes.subarray(offset, offset + size));
            return cleanDictText(raw);
          }
        }
      }
      return "";
    }

    function applyMeanings() {
      if (currentDictMode === "none" || !activeIdxMap || !activeDictBytes) {
        allRecords.forEach((r) => { r.mean = ""; });
        return;
      }
      allRecords.forEach((r) => {
        r.mean = lookupMeaning(r.word, r.stem);
      });
    }

    function setActiveDictButton(mode) {
      useBuiltinDictBtn.classList.toggle("active", mode === "builtin");
      customDictZone.classList.toggle("active", mode === "custom");
      noDictBtn.classList.toggle("active", mode === "none");
    }

    // 2단계 버튼 1: 내장 영한 사전 사용
    useBuiltinDictBtn.addEventListener("click", async () => {
      if (allRecords.length === 0) return;
      try {
        if (!builtinCache) {
          setStatus("내장 영한 사전을 불러오는 중...", "info");
          const [idxRes, dictRes] = await Promise.all([
            fetch(DICT_IDX_URL),
            fetch(DICT_DATA_URL),
          ]);
          if (!idxRes.ok || !dictRes.ok) {
            throw new Error(`HTTP ${idxRes.status} / ${dictRes.status}`);
          }
          const [idxBuf, dictBuf] = await Promise.all([
            idxRes.arrayBuffer(),
            dictRes.arrayBuffer(),
          ]);
          builtinCache = {
            idxMap: parseStarDictIdx(idxBuf),
            dictBytes: new Uint8Array(dictBuf),
          };
        }

        currentDictMode = "builtin";
        activeIdxMap = builtinCache.idxMap;
        activeDictBytes = builtinCache.dictBytes;
        setActiveDictButton("builtin");
        applyMeanings();
        setStatus("내장 영한 사전이 적용되었습니다.", "success");
        showBookStep();
      } catch (err) {
        console.error(err);
        setStatus("내장 영한 사전(/assets/dict/E-K.idx, E-K.dict)을 불러오지 못했습니다. 파일 경로를 확인하거나 사용자 사전을 넣어 주세요.");
      }
    });

    // 2단계 버튼 2: 사용자 사전 넣기 (.idx + .dict)
    async function handleCustomDictFiles(fileList) {
      if (allRecords.length === 0) return;
      setStatus("");
      Array.from(fileList).forEach((f) => {
        const lower = f.name.toLowerCase();
        if (lower.endsWith(".idx")) customIdxFile = f;
        else if (lower.endsWith(".dict")) customDictFile = f;
      });

      if (!customIdxFile || !customDictFile) {
        customDictSub.textContent = `${customIdxFile ? "idx ✓" : "idx 필요"} · ${customDictFile ? "dict ✓" : "dict 필요"}`;
        return;
      }

      try {
        setStatus("사용자 사전을 인덱싱하는 중...", "info");
        const [idxBuf, dictBuf] = await Promise.all([
          customIdxFile.arrayBuffer(),
          customDictFile.arrayBuffer(),
        ]);

        currentDictMode = "custom";
        activeIdxMap = parseStarDictIdx(idxBuf);
        activeDictBytes = new Uint8Array(dictBuf);
        customDictSub.textContent = `로드됨: ${customIdxFile.name}`;
        setActiveDictButton("custom");
        applyMeanings();
        setStatus("사용자 사전이 적용되었습니다.", "success");
        showBookStep();
      } catch (err) {
        console.error(err);
        setStatus("사용자 사전을 읽는 중 오류가 발생했습니다. .idx와 .dict 쌍인지 확인해 주세요.");
      }
    }

    // 2단계 버튼 3: 사전 없이 하기
    noDictBtn.addEventListener("click", () => {
      if (allRecords.length === 0) return;
      currentDictMode = "none";
      activeIdxMap = null;
      activeDictBytes = null;
      setActiveDictButton("none");
      applyMeanings();
      setStatus("");
      showBookStep();
    });

    function queryAllRecordsFromDb() {
      if (!dbInstance) return [];
      const query = `
        SELECT
          l.book_key AS book_key,
          w.word AS word,
          w.stem AS stem,
          w.category AS category,
          l.usage AS usage,
          l.timestamp AS timestamp,
          b.title AS book_title,
          b.authors AS authors
        FROM LOOKUPS l
        JOIN WORDS w ON l.word_key = w.id
        LEFT JOIN BOOK_INFO b ON l.book_key = b.id
        ORDER BY l.timestamp DESC;
      `;
      const result = dbInstance.exec(query);
      if (!result || result.length === 0) return [];

      const cols = result[0].columns;
      const rows = result[0].values;

      return rows.map((row) => {
        const obj = { mean: "" };
        cols.forEach((col, i) => {
          obj[col] = row[i] === null || row[i] === undefined ? "" : String(row[i]);
        });
        obj.book_title = obj.book_title || "(제목 없음)";
        obj.date = formatDate(obj.timestamp);
        return obj;
      });
    }

    async function loadVocabDb(file, labelOverride) {
      setStatus("vocab.db를 읽는 중...", "info");
      dictStep.classList.add("kv-hidden");
      bookStep.classList.add("kv-hidden");
      dirtyBar.classList.add("kv-hidden");
      isDirty = false;
      selectedBookKeys.clear();
      currentDictMode = null;
      setActiveDictButton(null);

      try {
        const SQL = await getSqlInstance();
        const buffer = await file.arrayBuffer();
        if (dbInstance) dbInstance.close();
        dbInstance = new SQL.Database(new Uint8Array(buffer));

        allRecords = queryAllRecordsFromDb();

        dbDropZone.classList.add("loaded");
        dbBadge.classList.remove("kv-hidden");
        dbBadge.textContent = `${labelOverride || file.name} (${allRecords.length}개 단어)`;

        setStatus("아래에서 사전 사용 방식을 선택해 주세요.", "info");
        dictStep.classList.remove("kv-hidden");
      } catch (err) {
        console.error(err);
        setStatus("vocab.db 파일을 읽지 못했습니다. 올바른 킨들 vocab.db 파일인지 확인해 주세요.");
      }
    }

    function showBookStep() {
      bookStep.classList.remove("kv-hidden");
      renderBookList();
    }

    function updateDirtyUi() {
      if (isDirty) {
        dirtyBar.classList.remove("kv-hidden");
        saveToKindleBtn.classList.toggle("kv-hidden", !dbFileHandle);
      } else {
        dirtyBar.classList.add("kv-hidden");
      }
    }

    function groupRecordsByBook() {
      const map = new Map();
      allRecords.forEach((r) => {
        const key = r.book_key || r.book_title;
        if (!map.has(key)) {
          map.set(key, {
            key,
            bookKey: r.book_key,
            title: r.book_title,
            authors: r.authors,
            records: [],
            latestDate: r.date,
          });
        }
        const entry = map.get(key);
        entry.records.push(r);
        if (r.date && (!entry.latestDate || r.date > entry.latestDate)) {
          entry.latestDate = r.date;
        }
      });

      return Array.from(map.values()).sort((a, b) =>
        (b.latestDate || "").localeCompare(a.latestDate || "")
      );
    }

    function updateSelectionToolbar(books) {
      const total = books.length;
      const selectedCount = books.filter((b) => selectedBookKeys.has(b.key)).length;

      countBadge.textContent = `선택 ${selectedCount} / 총 ${total}권`;
      selectAllChk.checked = total > 0 && selectedCount === total;
      selectAllChk.indeterminate = selectedCount > 0 && selectedCount < total;

      downloadSelectedBtn.disabled = selectedCount === 0;
      deleteSelectedBtn.disabled = selectedCount === 0;

      if (currentDictMode === "builtin") modeBadge.textContent = "내장 영한 사전";
      else if (currentDictMode === "custom") modeBadge.textContent = "사용자 사전";
      else modeBadge.textContent = "사전 없음";
    }

    function renderBookList() {
      const books = groupRecordsByBook();
      // 존재하지 않는 키 정리
      const validKeys = new Set(books.map((b) => b.key));
      Array.from(selectedBookKeys).forEach((k) => {
        if (!validKeys.has(k)) selectedBookKeys.delete(k);
      });

      updateSelectionToolbar(books);
      bookListEl.innerHTML = "";

      if (books.length === 0) {
        bookListEl.innerHTML = `<div class="kv-empty">추출할 책/단어 기록이 없습니다.</div>`;
        return;
      }

      const useDict = currentDictMode === "builtin" || currentDictMode === "custom";

      books.forEach((book) => {
        const isSelected = selectedBookKeys.has(book.key);
        const itemEl = document.createElement("div");
        itemEl.className = `kv-book-item ${isSelected ? "selected" : ""}`;

        const matchedCount = useDict ? book.records.filter((r) => r.mean).length : 0;
        const matchText = useDict ? ` · 뜻 매칭 ${matchedCount}/${book.records.length}` : "";
        const authorText = book.authors ? ` · ${book.authors}` : "";
        const dateText = book.latestDate ? ` · 최근 ${book.latestDate}` : "";

        itemEl.innerHTML = `
          <input type="checkbox" class="kv-book-chk" ${isSelected ? "checked" : ""} />
          <div class="kv-book-main">
            <p class="kv-book-title">${escapeHtml(book.title)}</p>
            <p class="kv-book-meta">단어 ${book.records.length}개${matchText}${escapeHtml(authorText)}${escapeHtml(dateText)}</p>
          </div>
        `;

        const chkEl = itemEl.querySelector(".kv-book-chk");
        const toggleSelect = (checked) => {
          if (checked) selectedBookKeys.add(book.key);
          else selectedBookKeys.delete(book.key);
          itemEl.classList.toggle("selected", checked);
          chkEl.checked = checked;
          updateSelectionToolbar(books);
        };

        chkEl.addEventListener("click", (e) => e.stopPropagation());
        chkEl.addEventListener("change", (e) => toggleSelect(e.target.checked));
        itemEl.addEventListener("click", () => toggleSelect(!chkEl.checked));

        bookListEl.appendChild(itemEl);
      });
    }

    // 전체 선택 체크박스
    selectAllChk.addEventListener("change", (e) => {
      const books = groupRecordsByBook();
      if (e.target.checked) {
        books.forEach((b) => selectedBookKeys.add(b.key));
      } else {
        selectedBookKeys.clear();
      }
      renderBookList();
    });

    function csvEscape(val) {
      return `"${String(val || "").replace(/"/g, '""')}"`;
    }

    function downloadSingleBookCsv(bookEntry, includeMean) {
      const header = includeMean
        ? ["단어", "원형", "뜻", "예문", "책제목", "저자", "상태", "조회일"]
        : ["단어", "원형", "예문", "책제목", "저자", "상태", "조회일"];

      const lines = [header.map(csvEscape).join(",")];

      bookEntry.records.forEach((r) => {
        const statusText = String(r.category) === "100" ? "암기 완료" : "학습 중";
        const row = includeMean
          ? [r.word, r.stem, r.mean, r.usage, r.book_title, r.authors, statusText, r.date]
          : [r.word, r.stem, r.usage, r.book_title, r.authors, statusText, r.date];
        lines.push(row.map(csvEscape).join(","));
      });

      const csvContent = "\uFEFF" + lines.join("\r\n");
      const blob = new Blob([csvContent], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      const safeName = (bookEntry.title || "kindle_voca")
        .replace(/[\\/:*?"<>|]/g, "_")
        .slice(0, 50);
      a.href = url;
      a.download = `${safeName}_voca.csv`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      setTimeout(() => URL.revokeObjectURL(url), 1000);
    }

    // 선택 다운로드
    downloadSelectedBtn.addEventListener("click", async () => {
      const books = groupRecordsByBook().filter((b) => selectedBookKeys.has(b.key));
      if (books.length === 0) return;

      const includeMean = currentDictMode === "builtin" || currentDictMode === "custom";
      downloadSelectedBtn.disabled = true;

      for (const book of books) {
        downloadSingleBookCsv(book, includeMean);
        if (books.length > 1) {
          await new Promise((r) => setTimeout(r, 280));
        }
      }

      downloadSelectedBtn.disabled = false;
      setStatus(`선택한 ${books.length}권의 단어장 CSV를 다운로드했습니다.`, "success");
    });

    // 선택 삭제
    deleteSelectedBtn.addEventListener("click", () => {
      const books = groupRecordsByBook().filter((b) => selectedBookKeys.has(b.key));
      if (books.length === 0 || !dbInstance) return;

      const totalWords = books.reduce((sum, b) => sum + b.records.length, 0);
      const ok = window.confirm(
        `선택한 ${books.length}권(총 ${totalWords}개 조회 기록)을 삭제할까요?`
      );
      if (!ok) return;

      try {
        dbInstance.run("BEGIN TRANSACTION;");
        books.forEach((book) => {
          if (book.bookKey) {
            dbInstance.run("DELETE FROM LOOKUPS WHERE book_key = ?;", [book.bookKey]);
            dbInstance.run(
              "DELETE FROM BOOK_INFO WHERE id = ? AND id NOT IN (SELECT DISTINCT book_key FROM LOOKUPS);",
              [book.bookKey]
            );
          }
        });
        dbInstance.run("DELETE FROM WORDS WHERE id NOT IN (SELECT DISTINCT word_key FROM LOOKUPS);");
        dbInstance.run("COMMIT;");

        allRecords = queryAllRecordsFromDb();
        applyMeanings();
        selectedBookKeys.clear();
        isDirty = true;
        updateDirtyUi();
        renderBookList();
        setStatus(`선택한 ${books.length}권을 삭제했습니다. 킨들에 반영하려면 상단의 저장 버튼을 누르세요.`, "success");
      } catch (err) {
        try { dbInstance.run("ROLLBACK;"); } catch (e) {}
        console.error(err);
        setStatus("삭제 처리 중 오류가 발생했습니다.");
      }
    });

    // 수정된 vocab.db를 킨들에 직접 쓰기
    saveToKindleBtn.addEventListener("click", async () => {
      if (!dbInstance || !dbFileHandle) return;
      try {
        let perm = await dbFileHandle.queryPermission({ mode: "readwrite" });
        if (perm !== "granted") {
          perm = await dbFileHandle.requestPermission({ mode: "readwrite" });
          if (perm !== "granted") {
            setStatus("킨들 vocab.db 쓰기 권한이 거부되었습니다. '수정된 vocab.db 다운로드'를 이용해 직접 덮어써 주세요.");
            return;
          }
        }
        const data = dbInstance.export();
        const writable = await dbFileHandle.createWritable();
        await writable.write(data);
        await writable.close();

        isDirty = false;
        updateDirtyUi();
        setStatus("수정된 내용을 킨들 vocab.db에 저장했습니다.", "success");
      } catch (err) {
        console.error(err);
        setStatus("킨들 파일에 직접 쓰지 못했습니다. '수정된 vocab.db 다운로드' 버튼을 이용해 주세요.");
      }
    });

    // 수정된 vocab.db 파일 다운로드
    downloadDbBtn.addEventListener("click", () => {
      if (!dbInstance) return;
      const data = dbInstance.export();
      const blob = new Blob([data], { type: "application/octet-stream" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "vocab.db";
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      setTimeout(() => URL.revokeObjectURL(url), 1000);
      setStatus("수정된 vocab.db를 다운로드했습니다. 킨들의 system/vocabulary/ 폴더에 덮어써 주세요.", "success");
    });
  })();
</script>
{% endraw %}
