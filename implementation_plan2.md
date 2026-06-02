# CSV Cleaner - Batch/Multiple Files Implementation Plan

This plan details the addition of batch/multiple file support to the client-side CSV Cleaner tool. Users will be able to upload multiple files, manage settings/previews per file, copy configurations across files, and download the output as individual CSVs or a single bundled `.zip` archive.

## User Review Required

> [!IMPORTANT]
> - **State Refactoring**: The application state will be refactored from single-file tracking (`state.fileName`, `state.rawBuffer`, etc.) to a list-based state (`state.files: FileState[]`) and active index selector (`state.currentFileIndex`).
> - **Batch Download**: For multiple file downloads, we will import `JSZip` via CDN to compile all cleaned files into a single `.zip` file entirely in the browser.
> - **"Apply to All" Settings Sync**: We will provide a button to easily sync the toggles of the currently active file to all other files in the batch.

## Open Questions

None. The user has explicitly requested to proceed with implementing "Batch/Multiple Files".

---

## Proposed Changes

### Tool Component

#### [MODIFY] [ToolContainer.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/components/ToolContainer.astro)

##### 1. CDN Dependencies
* Add `JSZip` CDN script at the top:
  ```html
  <script src="https://cdn.jsdelivr.net/npm/jszip@3.10.1/dist/jszip.min.js" is:inline></script>
  ```

##### 2. HTML Layout Updates
* **Stage 1 (Upload):** Add `multiple` to the `<input type="file" id="file-input" />`. Update instructions to read "Drag & drop your files here" (plural).
* **Stage 2 (Review & Fix):** 
  * Add a scrollable **File Tab Navigation** bar at the top of the container to switch between files:
    ```html
    <div id="file-tabs-container" class="mb-6 flex flex-wrap gap-2 items-center border-b border-hairline pb-4">
      <!-- Dynamically generated file tabs/pills -->
    </div>
    ```
  * Add a **"Apply Toggles to All Files"** button in the "Detected Issues & Fixes" card so users can quickly standardize settings.
* **Stage 3 (Download):**
  * Update download success card to display a list of all cleaned files.
  * Dynamically switch the download button to:
    * **"Download ZIP Archive"** (if > 1 file is loaded).
    * **"Download Cleaned CSV"** (if 1 file is loaded).
  * Show links to download files individually in a list.

##### 3. JavaScript State Refactoring
* Define the state interface and variables:
  ```typescript
  interface FileState {
    name: string;
    size: number;
    rawBuffer: Uint8Array;
    rawText: string;
    parsedData: string[][];
    columnTypes: any[];
    detectedEncoding: string;
    detectedDelimiter: string;
    detectedDecimal: string;
    detectedThousands: string;
    detectedDateFormat: string;
    hasSpaces: boolean;
    
    // User-controlled switches
    toggles: {
      encoding: boolean;
      delimiter: boolean;
      decimals: boolean;
      dates: boolean;
      thousands: boolean;
      spaces: boolean;
    }
  }

  const state = {
    step: 1,
    files: [] as FileState[],
    currentFileIndex: 0
  };
  ```

##### 4. Event Handler Updates
* **File Input / Drag-Drop:** Loop through the list of files (`File[]`). Read each file as an `ArrayBuffer` in parallel using `Promise.all` and populate `state.files` with individual issue detections and default toggle settings.
* **Switch Actions:** When toggling issues, write state updates back to `state.files[state.currentFileIndex].toggles` and trigger re-render of preview.
* **File Navigation:** Selecting a tab sets `state.currentFileIndex`, updates the toggle switches on screen to match that file's specific settings, and renders its specific preview.
* **Settings Copy:** Implement `applyTogglesToAll()` to overwrite all files' `toggles` sub-objects with the current file's toggle state.
* **Download Trigger:**
  * Clean each file in `state.files` using its specific toggle configurations.
  * If `state.files.length === 1`, download normally as `filename_cleaned.csv`.
  * If `state.files.length > 1`, invoke `new JSZip()`, add each cleaned CSV file as a text file, generate a blob (`jszip.generateAsync({ type: 'blob' })`), and trigger the download of `fixed_csv_files.zip`.

---

## Verification Plan

### Automated/Manual Tests
- **Multiple File Upload**: Test drag-and-drop or file selection of 3 files at once (e.g. `latin1.csv` with special characters, `semicolon.csv` with semicolon separators, and `german_decimals.xlsx`).
- **File Tabs Switch**: Verify that clicking different file tabs updates the "Detected Issues" card and "Live Preview" panel with the active file's data.
- **Config Sync ("Apply to All")**: Verify that toggling off a feature for file 1, clicking "Apply to All", and navigating to file 2 shows that toggle is now off.
- **ZIP Download Verification**: Verify that downloading > 1 file generates a `.zip` archive containing the cleaned versions of all files (fully converted to UTF-8 and normalized).
- **Single File Compatibility**: Verify that single file uploads still download directly as a `.csv` without ZIP overhead.
