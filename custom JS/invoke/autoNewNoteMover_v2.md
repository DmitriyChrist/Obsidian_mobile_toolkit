// /lib/commands/autoNewNoteMover_v2.js
import { SuggestModal, Notice } from 'obsidian';

export async function invoke(app) {
    const vault = app.vault;

    // --- Модальное окно ---
    class FolderSuggestModal extends SuggestModal {
        constructor(app, folders, parentFolder, backlinkFile, onChoose, onCancel) {
            super(app);
            this.folders = folders;
            this.parentFolder = parentFolder;
            this.backlinkFile = backlinkFile;
            this.onChoose = onChoose;
            this.onCancel = onCancel;
            const backlinkName = backlinkFile ? backlinkFile.split('/').pop()?.replace('.md', '') || '' : '';
            this.setPlaceholder("Источник: " + backlinkName + " → " + parentFolder);
        }
        getSuggestions(query) {
            const filtered = this.folders.filter(folder => folder.toLowerCase().includes(query.toLowerCase()));
            return [...filtered, "[Оставить в текущей папке]"];
        }
        renderSuggestion(folder, el) {
            if (folder === "[Оставить в текущей папке]") {
                el.createEl("div", { text: folder });
            } else {
                el.createEl("div", { text: "📁 " + folder });
            }
        }
        onChooseSuggestion(folder, evt) {
            if (folder === "[Оставить в текущей папке]") {
                this.onCancel();
            } else {
                this.onChoose(folder);
            }
        }
    }

    // --- Вспомогательная функция для получения файла с повторными попытками ---
    async function getFileWithRetry(path, maxAttempts = 5, delay = 200) {
        for (let i = 0; i < maxAttempts; i++) {
            const file = vault.getAbstractFileByPath(path);
            if (file) return file;
            await new Promise(resolve => setTimeout(resolve, delay));
        }
        return null;
    }

    try {
        // --- 1. Источник ---
        const sourceFile = app.workspace.getActiveFile();
        if (!sourceFile) {
            new Notice('Нет активного файла для определения источника');
            return;
        }
        console.log('[CreateMove] Источник:', sourceFile.path);

        const sourcePath = sourceFile.parent?.path;
        if (!sourcePath) {
            new Notice('Не удалось определить папку источника');
            return;
        }

        // --- 2. Создаём файл с уникальным именем ---
        const now = new Date();
        const day = String(now.getDate()).padStart(2, '0');
        const month = String(now.getMonth() + 1).padStart(2, '0');
        const year = now.getFullYear();
        const hours = String(now.getHours()).padStart(2, '0');
        const minutes = String(now.getMinutes()).padStart(2, '0');
        const seconds = String(now.getSeconds()).padStart(2, '0');
        const fileName = `New_${day}_${month}_${year}_${hours}${minutes}${seconds}.md`;
        const fullPath = `${sourcePath}/${fileName}`;

        const createdFile = await vault.create(fullPath, '');
        new Notice(`Заметка создана: ${fileName}`);
        console.log('[CreateMove] Создан файл:', createdFile.path);

        // --- 3. Получаем подпапки ---
        const parentFolder = vault.getAbstractFileByPath(sourcePath);
        const subFolders = parentFolder?.children
            ?.filter(item => item?.children !== undefined)
            .map(folder => folder.name)
            .sort() || [];

        if (subFolders.length === 0) {
            const leaf = app.workspace.getLeaf(false);
            await leaf.openFile(createdFile);
            return;
        }

        // --- 4. Модалка и перемещение ---
        let fileToOpen = createdFile;
        let lastMovedPath = null;

        await new Promise((resolve) => {
            let resolved = false;

            const handleChoice = async (chosenSubfolder) => {
                if (resolved) return;
                resolved = true;
                console.log('[CreateMove] Выбрана подпапка:', chosenSubfolder);

                const newPath = `${sourcePath}/${chosenSubfolder}/${createdFile.name}`;
                try {
                    await vault.rename(createdFile, newPath);
                    lastMovedPath = newPath;
                    // Ждём 500 мс для обновления индекса
                    await new Promise(resolve => setTimeout(resolve, 500));
                    // Пытаемся найти файл, но если не найдём — не страшно, в конце попробуем lastMovedPath
                    const movedFile = await getFileWithRetry(newPath);
                    if (movedFile) {
                        fileToOpen = movedFile;
                    }
                    new Notice(`Файл перемещён в ${chosenSubfolder}`);
                } catch (e) {
                    console.error('[CreateMove] Ошибка перемещения:', e);
                    if (e.message && e.message.includes('already exists')) {
                        new Notice('Файл уже существует в этой папке. Оставляем в текущей.');
                    } else {
                        new Notice('Ошибка перемещения. Файл остался в текущей папке.');
                    }
                }
                resolve();
            };

            const handleCancel = () => {
                if (resolved) return;
                resolved = true;
                console.log('[CreateMove] Отмена перемещения');
                resolve();
            };

            try {
                const modal = new FolderSuggestModal(
                    app,
                    subFolders,
                    sourcePath,
                    sourceFile.path,
                    handleChoice,
                    handleCancel
                );
                modal.open();
            } catch (error) {
                console.error('[CreateMove] Ошибка при открытии модала:', error);
                resolve();
            }
        });

        // --- 5. Открываем файл (гарантированно) ---
        let finalFile = null;

        // Пытаемся открыть fileToOpen (если обновлён)
        if (fileToOpen) {
            let candidate = vault.getAbstractFileByPath(fileToOpen.path);
            if (!candidate) {
                candidate = await getFileWithRetry(fileToOpen.path);
            }
            if (candidate) {
                finalFile = candidate;
            }
        }

        // Если не нашли, пробуем lastMovedPath
        if (!finalFile && lastMovedPath) {
            let candidate = vault.getAbstractFileByPath(lastMovedPath);
            if (!candidate) {
                candidate = await getFileWithRetry(lastMovedPath);
            }
            if (candidate) {
                finalFile = candidate;
            }
        }

        // Если всё ещё не нашли, пробуем createdFile (может быть недействителен)
        if (!finalFile) {
            const fallback = vault.getAbstractFileByPath(createdFile.path);
            if (fallback) {
                finalFile = fallback;
            } else {
                new Notice('Не удалось найти созданный файл');
                return;
            }
        }

        // Открываем finalFile
        const leaf = app.workspace.getLeaf(false);
        await leaf.openFile(finalFile);
        console.log('[CreateMove] Файл открыт');

    } catch (error) {
        console.error('[CreateMove] Критическая ошибка:', error);
        new Notice(`Ошибка: ${error.message || error}`);
    }
}