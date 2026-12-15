# Grabio 0.9.0 Beta · Windows x64

[README](README.md) · [English README](README.en.md)

Совместимость проверена на Windows 11 26H2 x64. Издатель не подписал Grabio.exe цифровой подписью. При первом запуске Windows SmartScreen может показать предупреждение.

Tested on Windows 11 26H2 x64. Grabio.exe has no publisher signature. Windows SmartScreen may display a warning on first launch.

## Перед загрузкой · Before downloading

Первоначальная настройка получает PySide6 Essentials и Shiboken6 с PyPI. Условия Qt и порядок замены библиотек приведены в [LGPL.md](licenses/LGPL.md). Grabio предлагает загрузку компонентов транскрибации отдельно. Перед подтверждением ознакомьтесь с [уведомлениями PyAV и FFmpeg](THIRD_PARTY_NOTICES.md#загрузки-поставщиков--supplier-downloads) и [условиями NVIDIA](licenses/NVIDIA.md). Колесо CTranslate2 включает одну DLL cuDNN даже при выборе CPU. Если условия вам не подходят, отклоните соответствующую загрузку.

Setup obtains PySide6 Essentials and Shiboken6 from PyPI. See [LGPL.md](licenses/LGPL.md) for the Qt terms and how to replace the libraries. Grabio asks separately before downloading transcription components. Before confirming, review the [PyAV and FFmpeg notices](THIRD_PARTY_NOTICES.md#загрузки-поставщиков--supplier-downloads) and [NVIDIA terms](licenses/NVIDIA.md). The CTranslate2 wheel includes one cuDNN DLL even when you select CPU. Decline the corresponding download if you cannot accept its terms.

## Первый запуск

1. Сохраните всю папку в доступном для записи месте. Удобнее выбрать короткий путь на локальном диске. Оставьте около 1 ГБ для первого запуска и дополнительное место для результатов.
2. Откройте Grabio.exe. Прочитайте уведомление и нажмите «Загрузить», чтобы начать настройку. Понадобятся интернет и около 305,9 МБ трафика. Файлы будут загружены в папку программы. Установка от имени администратора и ввод команд не нужны.
3. Дождитесь открытия главного окна. Вставьте ссылку, нажмите Play и выберите действие. При сбое сети воспользуйтесь кнопкой «Повторить». После отмены можно снова открыть Grabio.exe.
4. Перед первой транскрибацией проверьте объём выбранных компонентов и условия в [NVIDIA.md](licenses/NVIDIA.md). Отдельно загрузится выбранная модель. По умолчанию Whisper Large V3 Turbo занимает около 1,62 ГБ. При ограниченном трафике можно выбрать Tiny и CPU. Для GPU рекомендуем драйвер NVIDIA 572.61 или новее. CUDA Toolkit не требуется. Для разделения говорящих сначала примите [условия модели](https://huggingface.co/pyannote/speaker-diarization-community-1) и введите токен чтения в «Модели и доступ». Токены действуют только в текущем сеансе.
5. Перед переносом закройте программу. Перемещайте всю папку, включая runtime, bin, data, components и models. Выбранные вручную внешние папки нужно перенести отдельно и при необходимости выбрать заново. Настройки находятся в data/settings.ini. Не передавайте другим пользователям свою рабочую папку с персональными настройками и журналами.

## First run

1. Keep this folder together in a writable location. A short path on a local drive is best. Allow around 1 GB for setup, plus space for your files.
2. Open Grabio.exe, select English and review the notice. Choose Download to start setup. Setup needs internet access and approximately 305.9 MB of data. Grabio downloads the files to its own folder. No administrator rights or command prompt are required. Choose Retry after a connection failure or reopen Grabio.exe after cancelling.
3. Paste a link, press Play and choose an action. The main interface language and theme can be changed with the gear button.
4. Before transcription, review download sizes and the [NVIDIA terms](licenses/NVIDIA.md). Model weights are downloaded separately. The default Whisper Large V3 Turbo uses about 1.62 GB. Tiny on CPU is a smaller option. For GPU use we recommend NVIDIA driver 572.61 or newer. No CUDA Toolkit is needed. For speaker identification, accept the [model terms](https://huggingface.co/pyannote/speaker-diarization-community-1) and enter a read token in Models and access. Tokens are session-only.
5. Close Grabio before moving the entire folder. External model or output paths may need to be selected again. Settings are stored in data/settings.ini. Keep your working copy private.

## Python 3.12.16

При обновлении уже настроенной копии откройте Grabio.exe и нажмите «Загрузить». Если прежняя среда работоспособна, обновление Python займёт около 22,4 МБ трафика. Grabio проверяет SHA-256 и устанавливает сборку Astral 20261211 в runtime. Модели и компоненты CUDA используются повторно.

Open Grabio.exe and choose Download to update an existing installation. Updating Python alone uses about 22.4 MB of data. Grabio checks SHA-256 and installs Astral build 20261211 in runtime. Existing models and CUDA components are reused.

## Лицензии · Licenses

[Grabio](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Тексты и реестры / Licenses and inventories](licenses/README.md) · [LGPL](licenses/LGPL.md) · [Исходники с хешами / Sources and hashes](licenses/sources.tsv)

Динамические библиотеки PySide6, shiboken6 и yandex_music находятся в runtime/packages. Для замены закройте программу и поместите туда совместимую версию для Python 3.12 Windows x64 с той же структурой каталогов. Отдельные инструменты и веса поступают напрямую от поставщиков. Условия сторонних компонентов действуют отдельно.

To replace the shared PySide6, shiboken6 or yandex_music libraries, close Grabio and place the interface-compatible Python 3.12 Windows x64 build in runtime/packages, retaining the directory layout. Tools and model weights come directly from their suppliers. Third-party terms apply separately.
