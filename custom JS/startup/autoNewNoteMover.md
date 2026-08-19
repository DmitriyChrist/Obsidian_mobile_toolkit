## Description

> Depricated: Срабатывание работает на любую созданную заметку.
> Improved: [autoNewNoteMover_v2](../invoke/autoNewNoteMover_v2.md) - работает только на сочетание клавиш


This script is an automatic note relocation module for Obsidian. It tracks changes in the active note and listens for new note creation. When a new note is created, it suggests moving the note into a subfolder of the source note's parent folder using a modal suggestion interface.

This enhances workflow by streamlining note organization based on recent activity and context.

- Problem: By design, it was supposed to trigger only when creating a note from the editor. Now it triggers when creating a new file practically any way.

***
- author: DOChrist
- link: https://github.com/DmitriyChrist/Custom_Obs_journal_DOC
- type: startup
***

## Instructions


```
import { SuggestModal } from 'obsidian';

export async function invoke(app) {
  const vault = app.vault;
  
  // История активных файлов
  let currentActiveFile = null;
  let previousActiveFile = null;
  
  class FolderSuggestModal extends SuggestModal {
    constructor(app, folders, parentFolder, backlinkFile, onChoose, onCancel) {
      super(app);
      this.folders = folders;
      this.parentFolder = parentFolder;
      this.backlinkFile = backlinkFile;
      this.onChoose = onChoose;
      this.onCancel = onCancel;
      
      const backlinkName = backlinkFile 
        ? backlinkFile.split('/').pop()?.replace('.md', '') || '' 
        : '';
      this.setPlaceholder("Источник: " + backlinkName + " → " + parentFolder);
    }

    getSuggestions(query) {
      const filtered = this.folders.filter(folder => 
        folder.toLowerCase().includes(query.toLowerCase())
      );
      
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
  
  // Обработчик смены активного файла
  const activeLeafChangeHandler = () => {
    try {
      const activeFile = app.workspace.getActiveFile();
      
      if (activeFile?.path?.endsWith?.('.md')) {
        // Если файл изменился
        if (currentActiveFile !== activeFile.path) {
          previousActiveFile = currentActiveFile; // Сохраняем старый
          currentActiveFile = activeFile.path;     // Записываем новый
          
          console.log('[AutoMove] Файл изменен:', previousActiveFile, '→', currentActiveFile);
        }
      }
    } catch (error) {
      console.error('[AutoMove] Ошибка в activeLeafChangeHandler:', error);
    }
  };
  
  // Обработчик создания файла
  const handleCreate = async (file) => {
    try {
      console.log('[AutoMove] === FILE CREATED ===');
      console.log('[AutoMove] File path:', file.path);
      console.log('[AutoMove] Previous active:', previousActiveFile);
      console.log('[AutoMove] Current active:', currentActiveFile);
      
      if (!file?.path?.endsWith?.('.md')) {
        console.log('[AutoMove] Not a markdown file, skipping');
        return;
      }
      
      // Небольшая задержка для корректной инициализации
      await new Promise(resolve => setTimeout(resolve, 500));
      
      // Используем ПРЕДЫДУЩИЙ активный файл (источник ссылки)
      const sourceFile = previousActiveFile;
      
      if (!sourceFile) {
        console.log('[AutoMove] No previous active file');
        return;
      }
      
      console.log('[AutoMove] Используем как источник:', sourceFile);
      
      // Извлекаем путь к родительской папке
      const backlinkPathParts = sourceFile.split('/');
      backlinkPathParts.pop();
      const parentFolderPath = backlinkPathParts.join('/');
      console.log('[AutoMove] Parent folder path:', parentFolderPath);
      
      if (!parentFolderPath) {
        console.log('[AutoMove] Parent folder path is empty');
        return;
      }
      
      // Получаем объект папки
      const parentFolderObj = vault.getAbstractFileByPath(parentFolderPath);
      console.log('[AutoMove] Parent folder object:', !!parentFolderObj);
      
      if (!parentFolderObj?.children) {
        console.log('[AutoMove] Parent folder not found or has no children');
        return;
      }
      
      // Получаем подпапки (безопасно)
      const subFolders = parentFolderObj.children
        .filter(item => item?.children !== undefined)
        .map(folder => folder.name)
        .sort();
      
      console.log('[AutoMove] Subfolders found:', subFolders.length);
      
      if (subFolders.length === 0) {
        console.log('[AutoMove] No subfolders found');
        return;
      }
      
      console.log('[AutoMove] Opening modal...');
      
      return new Promise((resolve) => {
        let resolved = false;
        
        const handleChoice = async (chosenSubfolder) => {
          if (resolved) return;
          resolved = true;
          
          console.log('[AutoMove] Выбрана подпапка:', chosenSubfolder);
          
          try {
            const fileName = file.name;
            const newPath = parentFolderPath + "/" + chosenSubfolder + "/" + fileName;
            
            console.log('[AutoMove] Перемещаем в:', newPath);
            
            // Проверяем что файл не существует
            const existingFile = vault.getAbstractFileByPath(newPath);
            if (existingFile) {
              console.warn("[AutoMove] Файл уже существует:", newPath);
              resolve();
              return;
            }
            
            // Перемещаем файл
            await vault.rename(file, newPath);
            console.log('[AutoMove] Файл перемещен успешно');
            
            // Открываем перемещенный файл
            const newFile = vault.getAbstractFileByPath(newPath);
            if (newFile) {
              const leaf = app.workspace.getLeaf(false);
              await leaf.openFile(newFile);
              console.log('[AutoMove] Файл открыт');
            }
            
            resolve();
          } catch (error) {
            console.error("[AutoMove] Ошибка при перемещении:", error);
            resolve();
          }
        };
        
        const handleCancel = () => {
          if (resolved) return;
          resolved = true;
          console.log('[AutoMove] Отмена перемещения');
          resolve();
        };
        
        try {
          const modal = new FolderSuggestModal(
            app, 
            subFolders, 
            parentFolderPath, 
            sourceFile,
            handleChoice,
            handleCancel
          );
          
          modal.open();
        } catch (error) {
          console.error('[AutoMove] Ошибка при открытии модала:', error);
          resolve();
        }
      });
    } catch (error) {
      console.error('[AutoMove] Критическая ошибка в handleCreate:', error);
    }
  };
  
  // Подписываемся на события
  app.workspace.on('active-leaf-change', activeLeafChangeHandler);
  vault.on('create', handleCreate);
  
  console.log('✓ Модуль автоматического перемещения заметок активирован');
  console.log('  • Отслеживает создание новых заметок');
  console.log('  • Предлагает переместить в подпапку источника');
  
  // Cleanup функция
  return function() {
    console.log('[AutoMove] Остановка модуля...');
    
    try {
      app.workspace.off('active-leaf-change', activeLeafChangeHandler);
      vault.off('create', handleCreate);
      
      // Очищаем состояние
      currentActiveFile = null;
      previousActiveFile = null;
      
      console.log('✓ Модуль автоматического перемещения заметок остановлен');
    } catch (error) {
      console.error('[AutoMove] Ошибка при остановке:', error);
    }
  };
}
```