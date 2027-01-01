\---

layout: page

title: Kindle Vocab 추출기

permalink: /kindle-voca/

\---



{% raw %}

<script src="https://cdnjs.cloudflare.com/ajax/libs/sql.js/1.10.3/sql-wasm.js"></script>



<style>

&#x20; .kvoca-app {

&#x20;   --kv-bg: #ffffff;

&#x20;   --kv-text: #1f2937;

&#x20;   --kv-muted: #64748b;

&#x20;   --kv-border: #cbd5e1;

&#x20;   --kv-primary: #ac4142;

&#x20;   --kv-primary-hover: #8f3536;

&#x20;   --kv-primary-soft: #fdf2f2;

&#x20;   --kv-primary-border: #f3c6c6;

&#x20;   --kv-danger: #dc2626;

&#x20;   --kv-danger-soft: #fee2e2;

&#x20;   --kv-success: #16a34a;



&#x20;   max-width: 1020px;

&#x20;   margin: 1.5rem auto;

&#x20;   padding: 24px;

&#x20;   background-color: var(--kv-bg);

&#x20;   color: var(--kv-text);

&#x20;   border: 1px solid #e2e8f0;

&#x20;   border-radius: 12px;

&#x20;   box-shadow: 0 4px 16px rgba(15, 23, 42, 0.04);

&#x20;   font-family: -apple-system, BlinkMacSystemFont, "Pretendard", "Malgun Gothic", sans-serif;

&#x20;   line-height: 1.5;

&#x20;   text-align: left;

&#x20; }



&#x20; .kvoca-app \*,

&#x20; .kvoca-app \*::before,

&#x20; .kvoca-app \*::after {

&#x20;   box-sizing: border-box;

&#x20; }



&#x20; .kvoca-app .kv-subtitle {

&#x20;   font-size: 0.92rem;

&#x20;   color: var(--kv-muted);

&#x20;   margin: 0 0 18px 0;

&#x20; }



&#x20; .kvoca-app .kv-connect-card {

&#x20;   background-color: #f8fafc;

&#x20;   border: 1px solid #e2e8f0;

&#x20;   border-left: 4px solid var(--kv-primary);

&#x20;   border-radius: 10px;

&#x20;   padding: 16px 18px;

&#x20;   margin-bottom: 16px;

&#x20;   display: flex;

&#x20;   justify-content: space-between;

&#x20;   align-items: center;

&#x20;   flex-wrap: wrap;

&#x20;   gap: 12px;

&#x20; }



&#x20; .kvoca-app .kv-connect-info {

&#x20;   flex: 1;

&#x20;   min-width: 240px;

&#x20; }



&#x20; .kvoca-app .kv-connect-title {

&#x20;   font-size: 0.98rem;

&#x20;   font-weight: 700;

&#x20;   color: var(--kv-text);

&#x20;   margin: 0 0 4px 0;

&#x20; }



&#x20; .kvoca-app .kv-connect-desc {

&#x20;   font-size: 0.82rem;

&#x20;   color: var(--kv-muted);

&#x20;   margin: 0;

&#x20; }



&#x20; .kvoca-app .kv-connect-desc code {

&#x20;   background-color: #e2e8f0;

&#x20;   padding: 1px 5px;

&#x20;   border-radius: 4px;

&#x20;   font-family: monospace;

&#x20;   color: #0f172a;

&#x20; }



&#x20; .kvoca-app .kv-connect-btns {

&#x20;   display: flex;

&#x20;   gap: 8px;

&#x20;   flex-wrap: wrap;

&#x20; }



&#x20; .kvoca-app .kv-upload-grid {

&#x20;   display: grid;

&#x20;   grid-template-columns: 1fr 1fr;

&#x20;   gap: 14px;

&#x20;   margin-bottom: 16px;

&#x20; }



&#x20; .kvoca-app .kv-drop-zone {

&#x20;   border: 2px dashed var(--kv-border);

&#x20;   border-radius: 10px;

&#x20;   padding: 20px 16px;

&#x20;   text-align: center;

&#x20;   cursor: pointer;

&#x20;   transition: all 0.15s ease;

&#x20;   background-color: #f8fafc;

&#x20;   display: flex;

&#x20;   flex-direction: column;

&#x20;   justify-content: center;

&#x20;   min-height: 112px;

&#x20; }



&#x20; .kvoca-app .kv-drop-zone:hover,

&#x20; .kvoca-app .kv-drop-zone.dragover {

&#x20;   border-color: var(--kv-primary);

&#x20;   background-color: var(--kv-primary-soft);

&#x20; }



&#x20; .kvoca-app .kv-drop-zone.loaded {

&#x20;   border-style: solid;

&#x20;   border-color: var(--kv-success);

&#x20;   background-color: #f0fdf4;

&#x20; }



&#x20; .kvoca-app .kv-drop-zone.loading {

&#x20;   border-style: solid;

&#x20;   border-color: #0284c7;

&#x20;   background-color: #f0f9ff;

&#x20; }



&#x20; .kvoca-app .kv-drop-title {

&#x20;   font-size: 0.92rem;

&#x20;   font-weight: 700;

&#x20;   color: var(--kv-text);

&#x20;   margin: 0 0 4px 0;

&#x20; }



&#x20; .kvoca-app .kv-drop-desc {

&#x20;   font-size: 0.79rem;

&#x20;   color: var(--kv-muted);

&#x20;   display: block;

&#x20; }



&#x20; .kvoca-app .kv-drop-badge {

&#x20;   display: inline-block;

&#x20;   margin-top: 8px;

&#x20;   font-size: 0.76rem;

&#x20;   font-weight: 600;

&#x20;   color: #166534;

&#x20;   background-color: #dcfce7;

&#x20;   padding: 2px 8px;

&#x20;   border-radius: 999px;

&#x20;   align-self: center;

&#x20; }



&#x20; .kvoca-app .kv-drop-badge.info {

&#x20;   color: #075985;

&#x20;   background-color: #e0f2fe;

&#x20; }



&#x20; .kvoca-app .kv-drop-badge.error {

&#x20;   color: #991b1b;

&#x20;   background-color: #fee2e2;

&#x20; }



&#x20; .kvoca-app .kv-status {

&#x20;   font-size: 0.85rem;

&#x20;   color: var(--kv-danger);

&#x20;   margin-bottom: 12px;

&#x20;   min-height: 18px;

&#x20; }



&#x20; .kvoca-app .kv-status.info {

&#x20;   color: #0369a1;

&#x20; }



&#x20; .kvoca-app .kv-status.success {

&#x20;   color: #15803d;

&#x20; }



&#x20; .kvoca-app .kv-section-bar {

&#x20;   display: flex;

&#x20;   justify-content: space-between;

&#x20;   align-items: center;

&#x20;   flex-wrap: wrap;

&#x20;   gap: 10px;

&#x20;   margin-bottom: 12px;

&#x20; }



&#x20; .kvoca-app .kv-section-title {

&#x20;   font-size: 1.05rem;

&#x20;   font-weight: 700;

&#x20;   color: var(--kv-text);

&#x20;   margin: 0;

&#x20; }



&#x20; .kvoca-app .kv-badges {

&#x20;   display: flex;

&#x20;   gap: 8px;

&#x20;   flex-wrap: wrap;

&#x20;   align-items: center;

&#x20; }



&#x20; .kvoca-app .kv-count-badge {

&#x20;   font-size: 0.84rem;

&#x20;   font-weight: 700;

&#x20;   color: var(--kv-primary);

&#x20;   background-color: var(--kv-primary-soft);

&#x20;   border: 1px solid var(--kv-primary-border);

&#x20;   padding: 4px 11px;

&#x20;   border-radius: 999px;

&#x20; }



&#x20; .kvoca-app .kv-match-badge {

&#x20;   font-size: 0.8rem;

&#x20;   font-weight: 600;

&#x20;   color: #334155;

&#x20;   background-color: #f1f5f9;

&#x20;   border: 1px solid #cbd5e1;

&#x20;   padding: 4px 10px;

&#x20;   border-radius: 999px;

&#x20; }



&#x20; .kvoca-app .kv-book-list {

&#x20;   display: flex;

&#x20;   flex-direction: column;

&#x20;   gap: 10px;

&#x20;   margin-bottom: 20px;

&#x20; }



&#x20; .kvoca-app .kv-book-card {

&#x20;   display: flex;

&#x20;   justify-content: space-between;

&#x20;   align-items: center;

&#x20;   flex-wrap: wrap;

&#x20;   gap: 12px;

&#x20;   padding: 14px 16px;

&#x20;   border: 1px solid #e2e8f0;

&#x20;   border-radius: 10px;

&#x20;   background-color: #ffffff;

&#x20;   transition: border-color 0.12s ease, background-color 0.12s ease;

&#x20; }



&#x20; .kvoca-app .kv-book-card:hover {

&#x20;   border-color: var(--kv-primary-border);

&#x20;   background-color: #fdfcfc;

&#x20; }



&#x20; .kvoca-app .kv-book-main {

&#x20;   flex: 1;

&#x20;   min-width: 240px;

&#x20;   overflow: hidden;

&#x20; }



&#x20; .kvoca-app .kv-book-title {

&#x20;   font-size: 0.98rem;

&#x20;   font-weight: 700;

&#x20;   color: var(--kv-text);

&#x20;   margin: 0 0 3px 0;

&#x20;   word-break: keep-all;

&#x20; }



&#x20; .kvoca-app .kv-book-meta {

&#x20;   font-size: 0.8rem;

&#x20;   color: var(--kv-muted);

&#x20;   margin: 0;

&#x20; }



&#x20; .kvoca-app .kv-book-actions {

&#x20;   display: flex;

&#x20;   align-items: center;

&#x20;   gap: 8px;

&#x20;   flex-wrap: wrap;

&#x20; }



&#x20; .kvoca-app .kv-chk-label {

&#x20;   display: inline-flex;

&#x20;   align-items: center;

&#x20;   gap: 6px;

&#x20;   padding: 7px 10px;

&#x20;   border: 1px solid var(--kv-border);

&#x20;   border-radius: 7px;

&#x20;   background-color: #f8fafc;

&#x20;   font-size: 0.82rem;

&#x20;   font-weight: 600;

&#x20;   color: #334155;

&#x20;   cursor: pointer;

&#x20;   user-select: none;

&#x20;   margin: 0;

&#x20; }



&#x20; .kvoca-app .kv-chk-label:has(input:checked) {

&#x20;   background-color: var(--kv-primary-soft);

&#x20;   border-color: var(--kv-primary);

&#x20;   color: var(--kv-primary);

&#x20; }



&#x20; .kvoca-app .kv-chk-label input {

&#x20;   accent-color: var(--kv-primary);

&#x20;   cursor: pointer;

&#x20;   margin: 0;

&#x20; }



&#x20; .kvoca-app .kv-btn {

&#x20;   padding: 8px 14px;

&#x20;   border: none;

&#x20;   border-radius: 7px;

&#x20;   font-size: 0.84rem;

&#x20;   font-weight: 600;

&#x20;   cursor: pointer;

&#x20;   transition: background 0.15s ease;

&#x20;   line-height: 1.2;

&#x20;   white-space: nowrap;

&#x20; }



&#x20; .kvoca-app .kv-btn-primary {

&#x20;   background-color: var(--kv-primary);

&#x20;   color: #ffffff;

&#x20; }



&#x20; .kvoca-app .kv-btn-primary:hover {

&#x20;   background-color: var(--kv-primary-hover);

&#x20; }



&#x20; .kvoca-app .kv-btn-secondary {

&#x20;   background-color: #e2e8f0;

&#x20;   color: #334155;

&#x20; }



&#x20; .kvoca-app .kv-btn-secondary:hover {

&#x20;   background-color: #cbd5e1;

&#x20; }



&#x20; .kvoca-app .kv-btn-outline {

&#x20;   background-color: #ffffff;

&#x20;   color: var(--kv-primary);

&#x20;   border: 1px solid var(--kv-primary-border);

&#x20; }



&#x20; .kvoca-app .kv-btn-outline:hover {

&#x20;   background-color: var(--kv-primary-soft);

&#x20; }



&#x20; .kvoca-app .kv-btn-danger {

&#x20;   background-color: var(--kv-danger-soft);

&#x20;   color: var(--kv-danger);

&#x20;   border: 1px solid #fecaca;

&#x20; }



&#x20; .kvoca-app .kv-btn-danger:hover {

&#x20;   background-color: #fecaca;

&#x20; }



&#x20; .kvoca-app .kv-dirty-bar {

&#x20;   display: flex;

&#x20;   justify-content: space-between;

&#x20;   align-items: center;

&#x20;   flex-wrap: wrap;

&#x20;   gap: 10px;

&#x20;   padding: 12px 16px;

&#x20;   background-color: #fffbeb;

&#x20;   border: 1px solid #fcd34d;

&#x20;   border-radius: 8px;

&#x20;   margin-bottom: 16px;

&#x20;   font-size: 0.86rem;

&#x20;   color: #92400e;

&#x20; }



&#x20; .kvoca-app .kv-empty {

&#x20;   text-align: center;

&#x20;   color: var(--kv-muted);

&#x20;   padding: 28px 12px;

&#x20;   border: 1px dashed var(--kv-border);

&#x20;   border-radius: 10px;

&#x20;   font-size: 0.9rem;

&#x20; }



&#x20; .kvoca-app .kv-hidden {

&#x20;   display: none !important;

&#x20; }



&#x20; @media (max-width: 720px) {

&#x20;   .kvoca-app .kv-upload-grid {

&#x20;     grid-template-columns: 1fr;

&#x20;   }

&#x20;   .kvoca-app .kv-book-actions {

&#x20;     width: 100%;

&#x20;     justify-content: flex-end;

&#x20;   }

&#x20; }

</style>



<div class="kvoca-app">

&#x20; <p class="kv-subtitle">저장소에 내장된 StarDict 사전을 자동으로 불러와 <strong>책 제목(book title)</strong>별 단어장 추출(Eng-Kor 뜻 매칭)과 삭제를 관리합니다.</p>



&#x20; <div class="kv-connect-card">

&#x20;   <div class="kv-connect-info">

&#x20;     <p class="kv-connect-title">USB 연결된 킨들 기기에서 자동 추출 (Chrome · Edge)</p>

&#x20;     <p class="kv-connect-desc">

&#x20;       <strong>킨들 기기 연결</strong>을 누르고 킨들 드라이브(또는 <code>system</code> / <code>vocabulary</code> 폴더)를 선택하면 <code>vocab.db</code>를 자동으로 읽어옵니다.

&#x20;     </p>

&#x20;   </div>

&#x20;   <div class="kv-connect-btns">

&#x20;     <button type="button" id="kvConnectKindleBtn" class="kv-btn kv-btn-primary">킨들 기기 연결</button>

&#x20;     <button type="button" id="kvReloadKindleBtn" class="kv-btn kv-btn-outline kv-hidden">이전 킨들 다시 읽기</button>

&#x20;   </div>

&#x20; </div>



&#x20; <div class="kv-upload-grid">

&#x20;   <div id="kvDbDropZone" class="kv-drop-zone">

&#x20;     <p class="kv-drop-title">직접 업로드: vocab.db (대체 방법)</p>

&#x20;     <span class="kv-drop-desc">자동 인식이 안 될 경우 파일을 직접 끌어다 놓거나 클릭하세요</span>

&#x20;     <span id="kvDbBadge" class="kv-drop-badge kv-hidden"></span>

&#x20;     <input type="file" id="kvDbInput" accept=".db,.sqlite,.sqlite3,application/octet-stream" hidden />

&#x20;   </div>



&#x20;   <div id="kvDictDropZone" class="kv-drop-zone loading">

&#x20;     <p class="kv-drop-title">내장 Eng-Kor 사전 상태</p>

&#x20;     <span class="kv-drop-desc">다른 사전을 쓰고 싶다면 <code>.idx</code> + <code>.dict</code>를 끌어다 놓으세요</span>

&#x20;     <span id="kvDictBadge" class="kv-drop-badge info">내장 사전 불러오는 중...</span>

&#x20;     <input type="file" id="kvDictInput" accept=".idx,.dict" multiple hidden />

&#x20;   </div>

&#x20; </div>



&#x20; <div id="kvStatus" class="kv-status"></div>



&#x20; <div id="kvDirtyBar" class="kv-dirty-bar kv-hidden">

&#x20;   <span>삭제 변경 사항이 메모리에 반영되었습니다. 킨들에 적용하려면 DB를 저장하세요.</span>

&#x20;   <div class="kv-connect-btns">

&#x20;     <button type="button" id="kvSaveToKindleBtn" class="kv-btn kv-btn-primary kv-hidden">킨들 vocab.db에 저장</button>

&#x20;     <button type="button" id="kvDownloadDbBtn" class="kv-btn kv-btn-secondary">수정된 vocab.db 다운로드</button>

&#x20;   </div>

&#x20; </div>



&#x20; <div id="kvWorkspace" class="kv-hidden">

&#x20;   <div class="kv-section-bar">

&#x20;     <h2 class="kv-section-title">책별 단어장 목록</h2>

&#x20;     <div class="kv-badges">

&#x20;       <span id="kvCountBadge" class="kv-count-badge">총 0권 · 0단어</span>

&#x20;       <span id="kvMatchBadge" class="kv-match-badge">Eng-Kor 사전: 로딩 중</span>

&#x20;     </div>

&#x20;   </div>



&#x20;   <div id="kvBookList" class="kv-book-list"></div>

&#x20; </div>

</div>



<script>

&#x20; (function () {

&#x20;   // 깃허브 저장소에 올린 사전 파일 경로 (파일명이 다르면 여기만 수정하세요)

&#x20;   const DICT\_IDX\_URL = "/assets/dict/E-K.idx";

&#x20;   const DICT\_DATA\_URL = "/assets/dict/E-K.dict";



&#x20;   const connectBtn = document.getElementById("kvConnectKindleBtn");

&#x20;   const reloadBtn = document.getElementById("kvReloadKindleBtn");



&#x20;   const dbDropZone = document.getElementById("kvDbDropZone");

&#x20;   const dbInput = document.getElementById("kvDbInput");

&#x20;   const dbBadge = document.getElementById("kvDbBadge");



&#x20;   const dictDropZone = document.getElementById("kvDictDropZone");

&#x20;   const dictInput = document.getElementById("kvDictInput");

&#x20;   const dictBadge = document.getElementById("kvDictBadge");



&#x20;   const statusEl = document.getElementById("kvStatus");

&#x20;   const dirtyBar = document.getElementById("kvDirtyBar");

&#x20;   const saveToKindleBtn = document.getElementById("kvSaveToKindleBtn");

&#x20;   const downloadDbBtn = document.getElementById("kvDownloadDbBtn");



&#x20;   const workspace = document.getElementById("kvWorkspace");

&#x20;   const countBadge = document.getElementById("kvCountBadge");

&#x20;   const matchBadge = document.getElementById("kvMatchBadge");

&#x20;   const bookListEl = document.getElementById("kvBookList");



&#x20;   const utf8Decoder = new TextDecoder("utf-8");



&#x20;   let sqlPromise = null;

&#x20;   let dbInstance = null;

&#x20;   let dbFileHandle = null;

&#x20;   let savedDirHandle = null;

&#x20;   let isDirty = false;



&#x20;   let allRecords = \[];

&#x20;   let bookCheckState = new Map();



&#x20;   // StarDict 상태

&#x20;   let idxFileObj = null;

&#x20;   let dictFileObj = null;

&#x20;   let idxMap = null;

&#x20;   let dictBytes = null;



&#x20;   const IDB\_NAME = "kindle-voca-handles";

&#x20;   const IDB\_STORE = "handles";

&#x20;   const IDB\_KEY = "kindle-root";



&#x20;   function setStatus(msg, type = "error") {

&#x20;     statusEl.textContent = msg;

&#x20;     statusEl.className = "kv-status";

&#x20;     if (type === "info") statusEl.classList.add("info");

&#x20;     else if (type === "success") statusEl.classList.add("success");

&#x20;   }



&#x20;   function openHandleDb() {

&#x20;     return new Promise((resolve, reject) => {

&#x20;       const req = indexedDB.open(IDB\_NAME, 1);

&#x20;       req.onupgradeneeded = () => req.result.createObjectStore(IDB\_STORE);

&#x20;       req.onsuccess = () => resolve(req.result);

&#x20;       req.onerror = () => reject(req.error);

&#x20;     });

&#x20;   }



&#x20;   async function saveKindleHandle(handle) {

&#x20;     try {

&#x20;       const db = await openHandleDb();

&#x20;       const tx = db.transaction(IDB\_STORE, "readwrite");

&#x20;       tx.objectStore(IDB\_STORE).put(handle, IDB\_KEY);

&#x20;     } catch (e) {}

&#x20;   }



&#x20;   async function loadKindleHandle() {

&#x20;     try {

&#x20;       const db = await openHandleDb();

&#x20;       return new Promise((resolve) => {

&#x20;         const tx = db.transaction(IDB\_STORE, "readonly");

&#x20;         const req = tx.objectStore(IDB\_STORE).get(IDB\_KEY);

&#x20;         req.onsuccess = () => resolve(req.result || null);

&#x20;         req.onerror = () => resolve(null);

&#x20;       });

&#x20;     } catch (e) {

&#x20;       return null;

&#x20;     }

&#x20;   }



&#x20;   async function findVocabDbInDirectory(dirHandle) {

&#x20;     try {

&#x20;       return await dirHandle.getFileHandle("vocab.db");

&#x20;     } catch (e) {}

&#x20;     try {

&#x20;       const vocabDir = await dirHandle.getDirectoryHandle("vocabulary");

&#x20;       return await vocabDir.getFileHandle("vocab.db");

&#x20;     } catch (e) {}

&#x20;     try {

&#x20;       const sysDir = await dirHandle.getDirectoryHandle("system");

&#x20;       const vocabDir = await sysDir.getDirectoryHandle("vocabulary");

&#x20;       return await vocabDir.getFileHandle("vocab.db");

&#x20;     } catch (e) {}

&#x20;     return null;

&#x20;   }



&#x20;   async function readFromDirHandle(dirHandle) {

&#x20;     setStatus("킨들 내부에서 system/vocabulary/vocab.db를 찾는 중...", "info");

&#x20;     const fileHandle = await findVocabDbInDirectory(dirHandle);

&#x20;     if (!fileHandle) {

&#x20;       setStatus("선택한 폴더에서 vocab.db를 찾지 못했습니다. 킨들 루트 드라이브나 system/vocabulary 폴더를 선택해 주세요.");

&#x20;       return;

&#x20;     }

&#x20;     dbFileHandle = fileHandle;

&#x20;     const file = await fileHandle.getFile();

&#x20;     await loadVocabDb(file, `자동 인식: ${dirHandle.name} / vocab.db`);

&#x20;   }



&#x20;   if (!("showDirectoryPicker" in window)) {

&#x20;     connectBtn.disabled = true;

&#x20;     connectBtn.textContent = "Chrome/Edge 필요";

&#x20;     connectBtn.style.backgroundColor = "#94a3b8";

&#x20;     connectBtn.style.cursor = "not-allowed";

&#x20;   } else {

&#x20;     loadKindleHandle().then((handle) => {

&#x20;       if (handle) {

&#x20;         savedDirHandle = handle;

&#x20;         reloadBtn.classList.remove("kv-hidden");

&#x20;       }

&#x20;     });

&#x20;   }



&#x20;   connectBtn.addEventListener("click", async () => {

&#x20;     if (!("showDirectoryPicker" in window)) return;

&#x20;     try {

&#x20;       const dirHandle = await window.showDirectoryPicker({

&#x20;         id: "kindle-drive-picker",

&#x20;         mode: "readwrite",

&#x20;       });

&#x20;       savedDirHandle = dirHandle;

&#x20;       await saveKindleHandle(dirHandle);

&#x20;       reloadBtn.classList.remove("kv-hidden");

&#x20;       await readFromDirHandle(dirHandle);

&#x20;     } catch (err) {

&#x20;       if (err.name === "AbortError") return;

&#x20;       try {

&#x20;         const dirHandle = await window.showDirectoryPicker({

&#x20;           id: "kindle-drive-picker",

&#x20;           mode: "read",

&#x20;         });

&#x20;         savedDirHandle = dirHandle;

&#x20;         await saveKindleHandle(dirHandle);

&#x20;         reloadBtn.classList.remove("kv-hidden");

&#x20;         await readFromDirHandle(dirHandle);

&#x20;       } catch (e2) {

&#x20;         if (e2.name === "AbortError") return;

&#x20;         console.error(e2);

&#x20;         setStatus("킨들 드라이브 접근이 차단되었습니다. 아래 직접 업로드 칸에 vocab.db를 끌어다 놓아 주세요.");

&#x20;       }

&#x20;     }

&#x20;   });



&#x20;   reloadBtn.addEventListener("click", async () => {

&#x20;     if (!savedDirHandle) return;

&#x20;     try {

&#x20;       let perm = await savedDirHandle.queryPermission({ mode: "read" });

&#x20;       if (perm !== "granted") {

&#x20;         perm = await savedDirHandle.requestPermission({ mode: "read" });

&#x20;         if (perm !== "granted") {

&#x20;           setStatus("킨들 폴더 읽기 권한이 필요합니다.");

&#x20;           return;

&#x20;         }

&#x20;       }

&#x20;       await readFromDirHandle(savedDirHandle);

&#x20;     } catch (err) {

&#x20;       console.error(err);

&#x20;       setStatus("이전 킨들 드라이브에 다시 연결할 수 없습니다. '킨들 기기 연결' 버튼으로 다시 선택해 주세요.");

&#x20;     }

&#x20;   });



&#x20;   function getSqlInstance() {

&#x20;     if (!sqlPromise) {

&#x20;       sqlPromise = initSqlJs({

&#x20;         locateFile: (file) =>

&#x20;           `https://cdnjs.cloudflare.com/ajax/libs/sql.js/1.10.3/${file}`,

&#x20;       });

&#x20;     }

&#x20;     return sqlPromise;

&#x20;   }



&#x20;   function bindDropZone(zone, input, onFiles) {

&#x20;     zone.addEventListener("click", () => input.click());

&#x20;     zone.addEventListener("dragover", (e) => {

&#x20;       e.preventDefault();

&#x20;       zone.classList.add("dragover");

&#x20;     });

&#x20;     zone.addEventListener("dragleave", () => zone.classList.remove("dragover"));

&#x20;     zone.addEventListener("drop", (e) => {

&#x20;       e.preventDefault();

&#x20;       zone.classList.remove("dragover");

&#x20;       if (e.dataTransfer.files.length > 0) onFiles(e.dataTransfer.files);

&#x20;     });

&#x20;     input.addEventListener("change", (e) => {

&#x20;       if (e.target.files.length > 0) onFiles(e.target.files);

&#x20;       input.value = "";

&#x20;     });

&#x20;   }



&#x20;   bindDropZone(dbDropZone, dbInput, (files) => {

&#x20;     dbFileHandle = null;

&#x20;     loadVocabDb(files\[0]);

&#x20;   });

&#x20;   bindDropZone(dictDropZone, dictInput, (files) => handleManualDictFiles(files));



&#x20;   function formatDate(ms) {

&#x20;     if (!ms) return "";

&#x20;     const d = new Date(Number(ms));

&#x20;     if (isNaN(d.getTime())) return "";

&#x20;     const yyyy = d.getFullYear();

&#x20;     const mm = String(d.getMonth() + 1).padStart(2, "0");

&#x20;     const dd = String(d.getDate()).padStart(2, "0");

&#x20;     return `${yyyy}-${mm}-${dd}`;

&#x20;   }



&#x20;   function escapeHtml(str) {

&#x20;     return String(str || "")

&#x20;       .replace(/\&/g, "\&amp;")

&#x20;       .replace(/</g, "\&lt;")

&#x20;       .replace(/>/g, "\&gt;")

&#x20;       .replace(/"/g, "\&quot;");

&#x20;   }



&#x20;   function cleanDictText(rawHtml) {

&#x20;     return String(rawHtml || "")

&#x20;       .replace(/<br\\s\*\\/?>/gi, " ")

&#x20;       .replace(/<hr\\s\*\\/?>/gi, " / ")

&#x20;       .replace(/<\[^>]\*>/g, "")

&#x20;       .replace(/\&nbsp;/gi, " ")

&#x20;       .replace(/\&amp;/gi, "\&")

&#x20;       .replace(/\&lt;/gi, "<")

&#x20;       .replace(/\&gt;/gi, ">")

&#x20;       .replace(/\&quot;/gi, '"')

&#x20;       .replace(/\\s+/g, " ")

&#x20;       .trim();

&#x20;   }



&#x20;   function parseStarDictIdx(buffer) {

&#x20;     const bytes = new Uint8Array(buffer);

&#x20;     const view = new DataView(buffer);

&#x20;     const map = new Map();

&#x20;     const len = bytes.length;

&#x20;     let pos = 0;



&#x20;     while (pos < len) {

&#x20;       let nullPos = pos;

&#x20;       while (nullPos < len \&\& bytes\[nullPos] !== 0) nullPos++;

&#x20;       if (nullPos + 9 > len) break;



&#x20;       const key = utf8Decoder.decode(bytes.subarray(pos, nullPos));

&#x20;       const offset = view.getUint32(nullPos + 1, false);

&#x20;       const size = view.getUint32(nullPos + 5, false);



&#x20;       if (!map.has(key)) map.set(key, \[offset, size]);

&#x20;       const lowerKey = key.toLowerCase();

&#x20;       if (!map.has(lowerKey)) map.set(lowerKey, \[offset, size]);



&#x20;       pos = nullPos + 9;

&#x20;     }

&#x20;     return map;

&#x20;   }



&#x20;   function lookupMeaning(word, stem) {

&#x20;     if (!idxMap || !dictBytes) return "";

&#x20;     const candidates = \[

&#x20;       stem,

&#x20;       stem ? stem.toLowerCase() : "",

&#x20;       word,

&#x20;       word ? word.toLowerCase() : "",

&#x20;     ].filter(Boolean);



&#x20;     for (const key of candidates) {

&#x20;       if (idxMap.has(key)) {

&#x20;         const \[offset, size] = idxMap.get(key);

&#x20;         if (offset + size <= dictBytes.length) {

&#x20;           const raw = utf8Decoder.decode(dictBytes.subarray(offset, offset + size));

&#x20;           return cleanDictText(raw);

&#x20;         }

&#x20;       }

&#x20;     }

&#x20;     return "";

&#x20;   }



&#x20;   function enrichMeanings() {

&#x20;     if (!idxMap || !dictBytes || allRecords.length === 0) return;

&#x20;     allRecords.forEach((r) => {

&#x20;       r.mean = lookupMeaning(r.word, r.stem);

&#x20;     });

&#x20;   }



&#x20;   // 페이지 로드 시 깃허브 저장소 내장 사전 자동 불러오기

&#x20;   async function loadBuiltInDictionary() {

&#x20;     try {

&#x20;       const \[idxRes, dictRes] = await Promise.all(\[

&#x20;         fetch(DICT\_IDX\_URL),

&#x20;         fetch(DICT\_DATA\_URL),

&#x20;       ]);



&#x20;       if (!idxRes.ok || !dictRes.ok) {

&#x20;         throw new Error(`HTTP ${idxRes.status} / ${dictRes.status}`);

&#x20;       }



&#x20;       const \[idxBuf, dictBuf] = await Promise.all(\[

&#x20;         idxRes.arrayBuffer(),

&#x20;         dictRes.arrayBuffer(),

&#x20;       ]);



&#x20;       idxMap = parseStarDictIdx(idxBuf);

&#x20;       dictBytes = new Uint8Array(dictBuf);



&#x20;       dictDropZone.classList.remove("loading");

&#x20;       dictDropZone.classList.add("loaded");

&#x20;       dictBadge.className = "kv-drop-badge";

&#x20;       dictBadge.textContent = `내장 사전 로드 완료`;

&#x20;       matchBadge.textContent = "Eng-Kor 사전: 로드됨";



&#x20;       enrichMeanings();

&#x20;       if (allRecords.length > 0) renderBookList();

&#x20;     } catch (err) {

&#x20;       console.warn("내장 사전 자동 로드 실패:", err);

&#x20;       dictDropZone.classList.remove("loading");

&#x20;       dictBadge.className = "kv-drop-badge error";

&#x20;       dictBadge.textContent = "내장 사전 없음 (직접 업로드 가능)";

&#x20;       matchBadge.textContent = "Eng-Kor 사전: 미등록";

&#x20;     }

&#x20;   }



&#x20;   // 수동 사전 교체 업로드 지원

&#x20;   async function handleManualDictFiles(fileList) {

&#x20;     setStatus("");

&#x20;     Array.from(fileList).forEach((f) => {

&#x20;       const lower = f.name.toLowerCase();

&#x20;       if (lower.endsWith(".idx")) idxFileObj = f;

&#x20;       else if (lower.endsWith(".dict")) dictFileObj = f;

&#x20;     });



&#x20;     if (!idxFileObj || !dictFileObj) {

&#x20;       dictBadge.className = "kv-drop-badge info";

&#x20;       dictBadge.textContent = `${idxFileObj ? "idx ✓" : "idx 필요"} · ${dictFileObj ? "dict ✓" : "dict 필요"}`;

&#x20;       return;

&#x20;     }



&#x20;     try {

&#x20;       setStatus("업로드한 StarDict 사전을 인덱싱하는 중...", "info");

&#x20;       const \[idxBuf, dictBuf] = await Promise.all(\[

&#x20;         idxFileObj.arrayBuffer(),

&#x20;         dictFileObj.arrayBuffer(),

&#x20;       ]);



&#x20;       idxMap = parseStarDictIdx(idxBuf);

&#x20;       dictBytes = new Uint8Array(dictBuf);



&#x20;       dictDropZone.classList.remove("loading");

&#x20;       dictDropZone.classList.add("loaded");

&#x20;       dictBadge.className = "kv-drop-badge";

&#x20;       dictBadge.textContent = `사전 교체 완료 (${idxFileObj.name})`;

&#x20;       matchBadge.textContent = "Eng-Kor 사전: 로드됨";

&#x20;       setStatus("사전이 준비되었습니다.", "success");



&#x20;       enrichMeanings();

&#x20;       if (allRecords.length > 0) renderBookList();

&#x20;     } catch (err) {

&#x20;       console.error(err);

&#x20;       setStatus("사전 파일을 읽는 중 오류가 발생했습니다. .idx와 .dict 파일 쌍인지 확인해 주세요.");

&#x20;     }

&#x20;   }



&#x20;   function queryAllRecordsFromDb() {

&#x20;     if (!dbInstance) return \[];

&#x20;     const query = `

&#x20;       SELECT

&#x20;         l.book\_key AS book\_key,

&#x20;         w.word AS word,

&#x20;         w.stem AS stem,

&#x20;         w.category AS category,

&#x20;         l.usage AS usage,

&#x20;         l.timestamp AS timestamp,

&#x20;         b.title AS book\_title,

&#x20;         b.authors AS authors

&#x20;       FROM LOOKUPS l

&#x20;       JOIN WORDS w ON l.word\_key = w.id

&#x20;       LEFT JOIN BOOK\_INFO b ON l.book\_key = b.id

&#x20;       ORDER BY l.timestamp DESC;

&#x20;     `;

&#x20;     const result = dbInstance.exec(query);

&#x20;     if (!result || result.length === 0) return \[];



&#x20;     const cols = result\[0].columns;

&#x20;     const rows = result\[0].values;



&#x20;     return rows.map((row) => {

&#x20;       const obj = { mean: "" };

&#x20;       cols.forEach((col, i) => {

&#x20;         obj\[col] = row\[i] === null || row\[i] === undefined ? "" : String(row\[i]);

&#x20;       });

&#x20;       obj.book\_title = obj.book\_title || "(제목 없음)";

&#x20;       obj.date = formatDate(obj.timestamp);

&#x20;       return obj;

&#x20;     });

&#x20;   }



&#x20;   async function loadVocabDb(file, labelOverride) {

&#x20;     setStatus("vocab.db를 분석하는 중...", "info");

&#x20;     workspace.classList.add("kv-hidden");

&#x20;     dirtyBar.classList.add("kv-hidden");

&#x20;     isDirty = false;



&#x20;     try {

&#x20;       const SQL = await getSqlInstance();

&#x20;       const buffer = await file.arrayBuffer();

&#x20;       if (dbInstance) dbInstance.close();

&#x20;       dbInstance = new SQL.Database(new Uint8Array(buffer));



&#x20;       allRecords = queryAllRecordsFromDb();

&#x20;       enrichMeanings();



&#x20;       dbDropZone.classList.add("loaded");

&#x20;       dbBadge.classList.remove("kv-hidden");

&#x20;       dbBadge.textContent = `${labelOverride || file.name} (${allRecords.length}개)`;



&#x20;       setStatus("");

&#x20;       workspace.classList.remove("kv-hidden");

&#x20;       renderBookList();

&#x20;     } catch (err) {

&#x20;       console.error(err);

&#x20;       setStatus("vocab.db 파일을 읽지 못했습니다. 킨들의 system/vocabulary/vocab.db 파일이 맞는지 확인해 주세요.");

&#x20;     }

&#x20;   }



&#x20;   function updateDirtyUi() {

&#x20;     if (isDirty) {

&#x20;       dirtyBar.classList.remove("kv-hidden");

&#x20;       saveToKindleBtn.classList.toggle("kv-hidden", !dbFileHandle);

&#x20;     } else {

&#x20;       dirtyBar.classList.add("kv-hidden");

&#x20;     }

&#x20;   }



&#x20;   function groupRecordsByBook() {

&#x20;     const map = new Map();

&#x20;     allRecords.forEach((r) => {

&#x20;       const key = r.book\_key || r.book\_title;

&#x20;       if (!map.has(key)) {

&#x20;         map.set(key, {

&#x20;           key,

&#x20;           bookKey: r.book\_key,

&#x20;           title: r.book\_title,

&#x20;           authors: r.authors,

&#x20;           records: \[],

&#x20;           latestDate: r.date,

&#x20;         });

&#x20;       }

&#x20;       const entry = map.get(key);

&#x20;       entry.records.push(r);

&#x20;       if (r.date \&\& (!entry.latestDate || r.date > entry.latestDate)) {

&#x20;         entry.latestDate = r.date;

&#x20;       }

&#x20;     });



&#x20;     return Array.from(map.values()).sort((a, b) =>

&#x20;       (b.latestDate || "").localeCompare(a.latestDate || "")

&#x20;     );

&#x20;   }



&#x20;   function csvEscape(val) {

&#x20;     return `"${String(val || "").replace(/"/g, '""')}"`;

&#x20;   }



&#x20;   function downloadBookCsv(bookEntry, fillMeaning) {

&#x20;     if (fillMeaning \&\& (!idxMap || !dictBytes)) {

&#x20;       setStatus("Eng-Kor 사전이 아직 로드되지 않았습니다. 잠시 후 다시 시도하거나 사전을 직접 업로드해 주세요.");

&#x20;       return;

&#x20;     }



&#x20;     const header = fillMeaning

&#x20;       ? \["단어", "원형", "뜻", "예문", "책제목", "저자", "상태", "조회일"]

&#x20;       : \["단어", "원형", "예문", "책제목", "저자", "상태", "조회일"];



&#x20;     const lines = \[header.map(csvEscape).join(",")];



&#x20;     bookEntry.records.forEach((r) => {

&#x20;       const statusText = String(r.category) === "100" ? "암기 완료" : "학습 중";

&#x20;       const row = fillMeaning

&#x20;         ? \[r.word, r.stem, r.mean, r.usage, r.book\_title, r.authors, statusText, r.date]

&#x20;         : \[r.word, r.stem, r.usage, r.book\_title, r.authors, statusText, r.date];

&#x20;       lines.push(row.map(csvEscape).join(","));

&#x20;     });



&#x20;     const csvContent = "\\uFEFF" + lines.join("\\r\\n");

&#x20;     const blob = new Blob(\[csvContent], { type: "text/csv;charset=utf-8;" });

&#x20;     const url = URL.createObjectURL(blob);

&#x20;     const a = document.createElement("a");

&#x20;     const safeName = (bookEntry.title || "kindle\_voca")

&#x20;       .replace(/\[\\\\/:\*?"<>|]/g, "\_")

&#x20;       .slice(0, 50);

&#x20;     a.href = url;

&#x20;     a.download = `${safeName}\_voca.csv`;

&#x20;     document.body.appendChild(a);

&#x20;     a.click();

&#x20;     document.body.removeChild(a);

&#x20;     setTimeout(() => URL.revokeObjectURL(url), 1000);



&#x20;     setStatus(

&#x20;       `'${bookEntry.title}' 단어장(${bookEntry.records.length}개${fillMeaning ? ", Eng-Kor 뜻 포함" : ""})을 다운로드했습니다.`,

&#x20;       "success"

&#x20;     );

&#x20;   }



&#x20;   function deleteBookFromDb(bookEntry) {

&#x20;     const ok = window.confirm(

&#x20;       `'${bookEntry.title}'의 단어 조회 기록 ${bookEntry.records.length}개를 삭제할까요?`

&#x20;     );

&#x20;     if (!ok || !dbInstance) return;



&#x20;     try {

&#x20;       dbInstance.run("BEGIN TRANSACTION;");

&#x20;       if (bookEntry.bookKey) {

&#x20;         dbInstance.run("DELETE FROM LOOKUPS WHERE book\_key = ?;", \[bookEntry.bookKey]);

&#x20;         dbInstance.run(

&#x20;           "DELETE FROM BOOK\_INFO WHERE id = ? AND id NOT IN (SELECT DISTINCT book\_key FROM LOOKUPS);",

&#x20;           \[bookEntry.bookKey]

&#x20;         );

&#x20;       }

&#x20;       dbInstance.run("DELETE FROM WORDS WHERE id NOT IN (SELECT DISTINCT word\_key FROM LOOKUPS);");

&#x20;       dbInstance.run("COMMIT;");



&#x20;       allRecords = queryAllRecordsFromDb();

&#x20;       enrichMeanings();

&#x20;       bookCheckState.delete(bookEntry.key);

&#x20;       isDirty = true;

&#x20;       updateDirtyUi();

&#x20;       renderBookList();

&#x20;       setStatus(`'${bookEntry.title}' 항목을 삭제했습니다. 변경 사항을 킨들에 반영하려면 상단의 저장 버튼을 누르세요.`, "success");

&#x20;     } catch (err) {

&#x20;       try { dbInstance.run("ROLLBACK;"); } catch (e) {}

&#x20;       console.error(err);

&#x20;       setStatus("삭제 처리 중 오류가 발생했습니다.");

&#x20;     }

&#x20;   }



&#x20;   function renderBookList() {

&#x20;     const books = groupRecordsByBook();

&#x20;     countBadge.textContent = `총 ${books.length}권 · ${allRecords.length}단어`;

&#x20;     matchBadge.textContent =

&#x20;       idxMap \&\& dictBytes ? "Eng-Kor 사전: 로드됨" : "Eng-Kor 사전: 미등록";



&#x20;     bookListEl.innerHTML = "";

&#x20;     if (books.length === 0) {

&#x20;       bookListEl.innerHTML = `<div class="kv-empty">추출할 책/단어 기록이 없습니다.</div>`;

&#x20;       return;

&#x20;     }



&#x20;     books.forEach((book) => {

&#x20;       const card = document.createElement("div");

&#x20;       card.className = "kv-book-card";



&#x20;       const isChecked = bookCheckState.has(book.key)

&#x20;         ? bookCheckState.get(book.key)

&#x20;         : Boolean(idxMap \&\& dictBytes);



&#x20;       const matchedCount = idxMap \&\& dictBytes

&#x20;         ? book.records.filter((r) => r.mean).length

&#x20;         : 0;

&#x20;       const matchText =

&#x20;         idxMap \&\& dictBytes ? ` · 뜻 매칭 ${matchedCount}/${book.records.length}` : "";

&#x20;       const authorText = book.authors ? ` · ${book.authors}` : "";

&#x20;       const dateText = book.latestDate ? ` · 최근 ${book.latestDate}` : "";



&#x20;       card.innerHTML = `

&#x20;         <div class="kv-book-main">

&#x20;           <p class="kv-book-title">${escapeHtml(book.title)}</p>

&#x20;           <p class="kv-book-meta">단어 ${book.records.length}개${matchText}${escapeHtml(authorText)}${escapeHtml(dateText)}</p>

&#x20;         </div>

&#x20;         <div class="kv-book-actions">

&#x20;           <label class="kv-chk-label">

&#x20;             <input type="checkbox" class="kv-fill-chk" ${isChecked ? "checked" : ""} />

&#x20;             <span>Eng-Kor 뜻 채우기</span>

&#x20;           </label>

&#x20;           <button type="button" class="kv-btn kv-btn-primary kv-btn-down">보카 다운</button>

&#x20;           <button type="button" class="kv-btn kv-btn-danger kv-btn-del">삭제</button>

&#x20;         </div>

&#x20;       `;



&#x20;       const chkEl = card.querySelector(".kv-fill-chk");

&#x20;       chkEl.addEventListener("change", (e) => {

&#x20;         bookCheckState.set(book.key, e.target.checked);

&#x20;       });



&#x20;       card.querySelector(".kv-btn-down").addEventListener("click", () => {

&#x20;         downloadBookCsv(book, chkEl.checked);

&#x20;       });



&#x20;       card.querySelector(".kv-btn-del").addEventListener("click", () => {

&#x20;         deleteBookFromDb(book);

&#x20;       });



&#x20;       bookListEl.appendChild(card);

&#x20;     });

&#x20;   }



&#x20;   saveToKindleBtn.addEventListener("click", async () => {

&#x20;     if (!dbInstance || !dbFileHandle) return;

&#x20;     try {

&#x20;       let perm = await dbFileHandle.queryPermission({ mode: "readwrite" });

&#x20;       if (perm !== "granted") {

&#x20;         perm = await dbFileHandle.requestPermission({ mode: "readwrite" });

&#x20;         if (perm !== "granted") {

&#x20;           setStatus("킨들 vocab.db 쓰기 권한이 거부되었습니다. '수정된 vocab.db 다운로드'를 이용해 직접 덮어써 주세요.");

&#x20;           return;

&#x20;         }

&#x20;       }

&#x20;       const data = dbInstance.export();

&#x20;       const writable = await dbFileHandle.createWritable();

&#x20;       await writable.write(data);

&#x20;       await writable.close();



&#x20;       isDirty = false;

&#x20;       updateDirtyUi();

&#x20;       setStatus("수정된 내용을 킨들 vocab.db에 저장했습니다.", "success");

&#x20;     } catch (err) {

&#x20;       console.error(err);

&#x20;       setStatus("킨들 파일에 직접 쓰지 못했습니다. '수정된 vocab.db 다운로드' 버튼을 이용해 주세요.");

&#x20;     }

&#x20;   });



&#x20;   downloadDbBtn.addEventListener("click", () => {

&#x20;     if (!dbInstance) return;

&#x20;     const data = dbInstance.export();

&#x20;     const blob = new Blob(\[data], { type: "application/octet-stream" });

&#x20;     const url = URL.createObjectURL(blob);

&#x20;     const a = document.createElement("a");

&#x20;     a.href = url;

&#x20;     a.download = "vocab.db";

&#x20;     document.body.appendChild(a);

&#x20;     a.click();

&#x20;     document.body.removeChild(a);

&#x20;     setTimeout(() => URL.revokeObjectURL(url), 1000);

&#x20;     setStatus("수정된 vocab.db를 다운로드했습니다. 킨들의 system/vocabulary/ 폴더에 덮어써 주세요.", "success");

&#x20;   });



&#x20;   // 페이지 진입 시 내장 사전 자동 로딩 시작

&#x20;   loadBuiltInDictionary();

&#x20; })();

</script>

{% endraw %}



