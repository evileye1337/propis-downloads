# Propis · XGSK

[Русский](README.md) · **English**　|　[Latest release](https://github.com/evileye1337/propis-downloads/releases/latest) · [All versions](https://github.com/evileye1337/propis-downloads/releases)

Propis turns notes and drawings into pen or pencil strokes for the XGSK plotter. Prepare a notebook page, trace a diagram on A4 paper and send one page at a time. Editing and export work without a connected device. The application controls are in Russian. Their labels appear below for reference.

## Download and update

| System | Download | How to run |
| --- | --- | --- |
| Windows x64 | [Propis-x64.exe](https://github.com/evileye1337/propis-downloads/releases/latest/download/Propis-x64.exe) | Open the file with Chrome or Edge installed. |
| Linux x64 | [Compressed archive](https://github.com/evileye1337/propis-downloads/releases/latest/download/Propis-linux-x64.tar.gz) | Extract and run `./Propis-linux-x64` from the extracted directory. |
| Linux x64, standalone | [Propis-linux-x64](https://github.com/evileye1337/propis-downloads/releases/latest/download/Propis-linux-x64) | Allow execution in file properties or run `chmod +x Propis-linux-x64`. |

No GitHub account is required. Choose the file for your system under **Assets**. The **Source code** archives are repository snapshots.

1. Finish printing. Close the old browser window and console before starting the new version.
2. Download and run the new file. The executable includes the web application. You do not need Node.js or Go.
3. Keep the console open while printing. If the editor does not appear, open `http://127.0.0.1:17843` in Chrome, Chromium or Edge.
4. Use the same browser profile. Text, settings, the uploaded font and drawing strokes stay in local browser storage. Clearing site data removes them. Keep a separate copy of important text.

## In-app updates

Replace versions older than v1.0.0 manually once. Keep the executable in a writable folder. Starting with v1.0.0, Propis checks for stable releases at startup. The editor remains usable offline.

Click **Обновить** to download, verify and restart or **Позже** to defer. Click the build number in the header to check again. Finish printing and disconnect XGSK in all tabs first. Commit any strokes you need before restarting because the reference photo is temporary.

The app retrieves signed release information from GitHub. Your text, drawings and settings stay on the device. Propis verifies the Ed25519 signature and the SHA-256 checksum before launching a replacement. If the file is read-only, move it to a writable personal folder and try again.

## Write a notebook page

1. Open **Конспект** and paste your notes or open a TXT or MD file. Markdown is treated as plain text.
2. Choose A4, A5 or A6, select a ruling pattern and adjust the binding, page side or rotation for a notebook spread.
3. Select **Область печати**. Drag the corners, edges or centre and click **Готово**. The text flows onto as many pages as necessary. For precise margins use **Поля и разворот**.
4. Choose handwriting, letter height and line spacing. For 8 mm ruling, try 4 mm letters and 8 mm spacing. Check the first and last lines.
5. Check the page number above the preview. **Печать** prints the current page. **Экспорт** saves it as SVG or G-code. Change the paper and use the arrows to select the next page.

Single-line fonts describe the path of the pen tip. Fonts marked «контур» draw outlines. Import TTF, OTF, WOFF or a compatible SVG glyph sheet. If the editor reports missing characters, replace them or choose another font. The ink colour changes the preview. The pen determines the actual colour.

### Start corner and direction

| Control | Effect |
| --- | --- |
| **Начать запись** | Selects the starting side and the order of strokes while preserving the page orientation. |
| **Писать змейкой** | Alternates direction on successive lines. This can reduce pen-up travel. |
| **XGSK → Рабочий ноль на листе** | Sets the physical corner used as the coordinate origin. Position the carriage at the matching corner. |

## Queue several parts on one sheet

For a pen heading, a pencil diagram and a pen caption, add three parts.

1. Enter the first paragraph, select the paper size and click **В очередь** above the preview. The first part sets the sheet size.
2. Drag the text, click a blank point or enter the left and top offsets in millimetres. They position the upper left corner of the stroke bounds. To print just one part at a custom position, choose **Печатать очередь** now.
3. Return to the editor and prepare the diagram in **＋ Рисунок**. Commit any photo tracing with **Добавить штрихи** first. Click **В очередь** and adjust the scale on the shared sheet.
4. Return to **Конспект**, type the caption and add it the same way. Later edits do not affect snapshots already in the queue.
5. In **Очередь**, check placement, order and tools. Overlapping frames trigger a warning. Fit the first tool and select **Печатать очередь**. **Печать страницы** prints the current editor page only.
6. Before a tool change the plotter raises the holder and returns to work zero. Wait for the prompt, verify motion has stopped and fit the next tool with the same clearance. Move your hands away, confirm and click **Продолжить**. The app checks reported X, Y and Z. It cannot measure tip clearance or detect paper movement. Do not shift the carriage.

Both sample-based handwriting profiles include punctuation, quotes, arrows, subscripts and superscripts for expressions such as H₂O, 36.6 °C and ± 5%. Other fonts can use supplementary single-line glyphs for missing symbols.

## Trace a diagram

Choose portrait or landscape in **＋ Рисунок**. Drop a JPG, PNG or WebP image onto the sheet. Use **Вписать** to fit and **Переместить** to reposition it.

- Select **Линии рисунка** for line art or **Контуры на фото** for photo edges. Reduce sensitivity if paper texture and shadows show up.
- Review the preview and click **Добавить штрихи** to commit strokes. Reloading removes the reference photo and retains committed strokes.
- Add details with the pencil, line and ellipse tools. The eraser removes a whole stroke. The print frame clips the output while retaining the original drawing.
- For a bone diagram, check the outer contour first and draw fine details by hand. Compare the result with your source.

## Connect and print

The profile targets GRBL 1.3a identifying as ILoveLife 4axis dual Y. The editor uses Web Serial at 115200 baud. Look for CH340 over USB. Bluetooth XGSK must appear as a serial port.

> Limit switches and automatic homing are disabled on this setup. Check clear travel and clamp positions before moving. A selected page size does not guarantee that the mechanism can reach the entire sheet.

1. Secure the paper. Close KDraw and other programs using the port. Select **XGSK → Подключить** and choose the device.
2. Check coordinates and pen position. The KDraw profile uses Z0 for up and Z5 for down. **Подготовить перо** is for a freshly powered device with its holder lowered. Do not repeat this cycle with a raised holder.
3. Raise the pen and jog to the selected corner. Positive X points down the sheet and positive Y points right. **Задать начало листа** sets the work origin. **Вернуться к рабочему нулю XY** moves back to the existing origin.
4. Try two lines on scrap paper. Speed presets use mm/s and advanced settings use mm/min. 15 mm/s equals 900 mm/min.
5. Verify clearance, travel and origin before starting. Stay with the plotter during printing.

**Пауза** completes the stroke and lifts the pen. Wait for the stop confirmation and check that the holder is raised. Replace the lead with the same clearance without moving the paper or carriage. Move your hands away, confirm the check and click **Продолжить**.

**Остановить** cancels the job. If the controller remains in `Hold:0`, open XGSK and select **Снять Hold и отменить задание**. Check the coordinates after reset and set the origin again if requested.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Port 17843 is busy | Check for a previous instance. Let active printing finish before closing it. |
| No serial port | Check the data cable, serial permissions and CH340 detection. |
| Missing WPos, Door or Alarm status | Inspect power, the controller and mechanism. Request coordinates again after resolving the cause. |
| No ink on paper | Check the pen or pencil, then verify clearance and contact on scrap paper. |
| Missing settings | Check the browser profile and address. Other profiles and localhost have separate storage. |


### Illustrated notes

Open TXT, Markdown or DOCX to preview and insert plain text. Formatting and embedded pictures are not imported. Drop a photo or click **＋ Рисунок**. Clear any previous sketch if needed. Run **Распознать подпись** before tracing, correct the local Russian/English OCR output and choose **Под рисунок**. Check the mask, then commit the strokes with **Добавить штрихи** and click **Вставить в текст**.

Drag the figure or choose left, right or a separate block. Figures stay on their assigned page. **Сюда** moves one to the current page. **В очередь** snapshots the layout with text and captions in pen and figures in pencil. To reflow text, edit the original layout and replace the queue after confirmation.

### Editing and keypad controls

The default handwriting uses Ira’s alphabet sample. The second profile uses her anatomy notes. Use the sliders or enter precise dimensions. **Найти** opens find and replace. **Список** toggles bullets on selected lines.

Check clearance, lift the pen and select the movement step before enabling **Управлять стрелками** in the connected XGSK dialog. Tap ↑, ↓, ← or → for up, down, left or right. Wait for each move to finish. Closing the dialog, losing window focus or disconnecting disables keypad control.

For small captions, select **Выделить область**, mark a rectangle and choose the single-line mode. Removing the background keeps traced strokes. Resetting the sketch clears its caption and strokes too. Use × on a figure card to remove an inserted copy. The last deletion can be undone until reload.

### Formatting and label review

Use **Редактор текста** to style selections, headings, lists and paragraph alignment. Select **Готово** to inspect the plotted strokes. Bold adds an extra pen pass. The compact field shows plain text. Make structural changes in the large editor to preserve list formatting.

In sparse label mode, review the checkboxes before applying OCR. Short labels and uncertain fragments may be unchecked. Select the labels to include and uncheck false positives to keep their strokes. Editing the transcription alone does not change the mask.
