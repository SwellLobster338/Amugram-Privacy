# Amugram Privacy Policy

**Effective date: 20 December 2026**

Amugram is an independent, open-source Telegram client for Windows 10 Mobile. It is not an official Telegram application and is not endorsed by Telegram. This policy explains what the application does with information when you use it. Telegram's own [Privacy Policy](https://telegram.org/privacy) also applies to your Telegram account and activity.

## Information handled by Amugram

### Telegram account and communications

Amugram uses TDLib to connect to Telegram. When you sign in or use Telegram features, account details and the information needed for those features—such as your phone number, profile, contacts, chats, messages, files, media, and call signaling—are sent to or received from Telegram. Telegram operates the messaging service and determines its server-side storage, retention, and deletion rules. Amugram does not run a separate messaging server.

Cloud chats and Secret Chats have different security and storage behavior. Read Telegram's policy and feature descriptions before relying on a particular retention or encryption property.

### Windows contacts

If Windows grants contact access and Telegram contact synchronization is enabled, Amugram can read names and phone numbers from the Windows contact store and send contact entries to Telegram for synchronization. Amugram can also write Telegram contacts into the Windows contact store. You can manage the Windows permission and Telegram's contact-sync setting separately. Telegram describes its contact handling in its [Privacy Policy](https://telegram.org/privacy/).

### Photos, files, camera, microphone, and calls

Amugram accesses files, photos, or videos that you select to send, save, or view. Camera access is used when you choose a camera feature. Microphone and, where applicable, camera access are used for voice/video messages and calls when you start those features. Windows controls the corresponding permissions. Selected or recorded content is sent to Telegram when you send it in a chat or call.

### Location

Amugram may read a location when you request a map or choose to share a location, or when you enable location-based night-mode behavior. A location shared in a chat is sent to Telegram as part of that Telegram feature. Live Location is used only when you explicitly start Telegram's Live Location feature; Amugram does not use continuous location as a background keepalive. Map views may send map requests, including their geographic center, to Microsoft Bing Maps.

### Notifications

For push notifications, Amugram obtains a Windows Push Notification Services (WNS) channel URI and registers it with Telegram through TDLib. Telegram uses that registration to request notifications for your account, and Microsoft/Windows delivers them to the device. Notification content shown on the lock screen depends on Telegram and Windows notification settings. The WNS channel URI and registration identifier are stored in the application's private settings.

### Bots and Mini Apps

Bots and Mini Apps are operated by their respective developers. Opening a Mini App connects to its website, which can receive ordinary web connection information such as your IP address. Telegram can provide the app with launch data, including account or chat information where applicable. Some features request additional access, such as contact information or permission to send messages. Review the request and the developer's privacy policy before granting access. Information you submit to a bot or Mini App may be processed by that developer under its own policy.

### Payments

If you open a Telegram payment flow, Telegram and the payment provider shown in that flow process the payment information. Some card-tokenization flows in the application connect to Stripe. Amugram does not operate a payment-processing server; provider-specific privacy terms apply.

### Diagnostics and usage information

Release source code includes Microsoft App Center Analytics and Crashes. The application explicitly submits the device-family name and Windows version and can submit exception details, including stack traces, when the SDK is initialized. The SDK may attach app, device, and session diagnostics. Microsoft processes this information under its [Privacy Statement](https://privacy.microsoft.com/privacystatement).

The checked-in source configuration currently has an empty App Center application ID, so the source alone does not establish that telemetry uploads are enabled in a particular distributed build. There is no in-app setting that disables this SDK integration. Local startup and TDLib diagnostic logs are also written to the application's private storage and may contain exception details or identifiers.

## Local storage and retention

TDLib stores account/session databases and downloaded files in the application's private Windows storage. Amugram also stores preferences, session metadata, push-registration identifiers, caches, and local diagnostic logs there. Retention depends on your use of Telegram, app settings, and Windows. Clearing a cache, logging out, clearing Windows app data, or uninstalling the app can remove local information; these actions may also remove the local session. They do not automatically delete information already stored by Telegram or a payment provider.

Amugram does not set Telegram's server retention periods. For deletion of Telegram account data, use Telegram's controls or contact Telegram as described in its [Privacy Policy](https://telegram.org/privacy/).

## Third-party services

Depending on the feature you use, information may be processed by:

- **Telegram** — account, messaging, contact synchronization, calls, and push registration: [Telegram Privacy Policy](https://telegram.org/privacy/).
- **Microsoft / Windows** — WNS delivery, operating-system permissions, and (where enabled in a build) App Center diagnostics: [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement).
- **Microsoft Bing Maps** — map tile requests for map views: [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement).
- **Stripe** — payment tokenization in supported Telegram payment flows: [Stripe Privacy Policy](https://stripe.com/privacy).
- **GitHub** — project hosting and any issue or discussion you choose to submit: [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

Opening external links or using a proxy can also make information available to the website or proxy provider you choose. Their terms and privacy policies apply.

## Your choices

You can control Windows permissions for contacts, location, camera, and microphone; Telegram contact synchronization and notification settings; and Windows notification display. You can stop using optional features at any time. Revoking a permission does not retract information already sent to Telegram or another provider.

Do not post phone numbers, authentication codes, session files, push tokens, or private logs in public GitHub issues. Public issues and discussions are visible to others.

## Contact

For questions about this policy or Amugram's local processing, contact the project maintainer through the [Amugram GitHub repository](https://github.com/SwellLobster338/Amugram-Privacy/issues). Do not include account credentials or private message content in a public issue. Requests about Telegram account data should be directed to Telegram.

---

# Политика конфиденциальности Amugram

**Дата вступления в силу: 20 декабря 2026 года**

Amugram — независимый проект с открытым исходным кодом, клиент Telegram для Windows 10 Mobile. Это не официальное приложение Telegram; Telegram не одобрял и не поддерживает Amugram. Эта политика описывает работу приложения с данными. Для учётной записи и действий в Telegram также действует [политика Telegram](https://telegram.org/privacy/).

## Какие данные использует Amugram

### Учётная запись и переписка Telegram

Amugram подключается к Telegram через TDLib. При входе и использовании функций Telegram приложение отправляет или получает данные, необходимые для этих функций: номер телефона, сведения профиля, контакты, чаты, сообщения, файлы, медиа и данные сигнализации звонков. Сервисом сообщений управляет Telegram; сроки хранения и правила удаления данных на стороне серверов устанавливает Telegram. Amugram не обслуживает отдельный сервер переписки.

Облачные чаты и секретные чаты по-разному устроены с точки зрения защиты и хранения. Перед тем как полагаться на конкретные свойства шифрования или срок хранения, ознакомьтесь с политикой и описанием функций Telegram.

### Контакты Windows

Если Windows разрешила доступ к контактам и включена синхронизация контактов Telegram, Amugram может прочитать имена и номера телефонов из хранилища контактов Windows и передать записи контактов в Telegram для синхронизации. Приложение также может записывать контакты Telegram в хранилище контактов Windows. Разрешение Windows и настройка синхронизации Telegram управляются отдельно. Правила обработки контактов Telegram описаны в его [политике конфиденциальности](https://telegram.org/privacy/).

### Фото, файлы, камера, микрофон и звонки

Amugram обращается к файлам, фотографиям и видео, которые вы выбираете для отправки, сохранения или просмотра. Камера используется, когда вы сами открываете соответствующую функцию. Микрофон и, при необходимости, камера используются для голосовых/видеосообщений и звонков, когда вы запускаете эти функции. Разрешениями управляет Windows. Выбранные или записанные данные отправляются в Telegram, когда вы отправляете их в чате или звонке.

### Геолокация

Amugram может получить координаты, когда вы открываете карту или выбираете отправку геолокации, а также если включаете ночную тему, основанную на местоположении. Геолокация, отправленная в чате, передаётся Telegram как часть соответствующей функции Telegram. Live Location используется, только если вы явно запускаете эту функцию Telegram; Amugram не использует непрерывную геолокацию для поддержания работы в фоне. При просмотре карты запросы, включая центр карты, могут передаваться Microsoft Bing Maps.

### Уведомления

Для push-уведомлений Amugram получает URI канала Windows Push Notification Services (WNS) и регистрирует его в Telegram через TDLib. Telegram использует регистрацию для запроса уведомлений вашей учётной записи, а Microsoft/Windows доставляет их на устройство. Содержание уведомлений на экране блокировки зависит от настроек Telegram и Windows. URI канала WNS и идентификатор регистрации хранятся в закрытых настройках приложения.

### Боты и мини-приложения

Ботами и мини-приложениями управляют их разработчики. При открытии мини-приложения устанавливается соединение с его сайтом, которому могут быть доступны обычные данные веб-соединения, включая IP-адрес. Telegram может передать приложению данные запуска, в том числе сведения об учётной записи или чате, когда это применимо. Некоторые функции запрашивают дополнительный доступ, например к контактным данным или отправке сообщений. Перед предоставлением доступа ознакомьтесь с запросом и политикой разработчика. Данные, которые вы отправляете боту или мини-приложению, могут обрабатываться его разработчиком по собственным правилам.

### Платежи

Если вы открываете платёжную форму Telegram, введённые платёжные данные обрабатывают Telegram и указанный в форме платёжный провайдер. Некоторые поддерживаемые сценарии токенизации карт подключаются к Stripe. Amugram не управляет сервером обработки платежей; для провайдеров действуют их собственные политики конфиденциальности.

### Диагностика и сведения об использовании

В исходном коде Release-сборок предусмотрены Microsoft App Center Analytics и Crashes. Приложение явно отправляет название семейства устройства и версию Windows и может передавать сведения об исключениях, включая stack trace, если SDK инициализирован. SDK может добавлять диагностические сведения о приложении, устройстве и сессии. Microsoft обрабатывает их согласно своей [политике конфиденциальности](https://privacy.microsoft.com/privacystatement).

В исходной конфигурации репозитория идентификатор приложения App Center пуст, поэтому по одному исходному коду нельзя подтвердить, что конкретная опубликованная сборка загружает телеметрию. В приложении нет переключателя отключения этой интеграции. Локальные журналы запуска и TDLib также сохраняются в закрытом хранилище приложения и могут содержать сведения об исключениях или идентификаторы.

## Локальное хранение и сроки

TDLib хранит базы учётных записей и сессий, а также загруженные файлы в закрытом хранилище Windows приложения. Amugram также хранит там настройки, метаданные сессий, идентификаторы push-регистрации, кэш и локальные диагностические журналы. Срок хранения зависит от использования Telegram, настроек приложения и Windows. Очистка кэша, выход из учётной записи, очистка данных приложения Windows или удаление приложения могут удалить локальную информацию; вместе с ней может быть удалена локальная сессия. Эти действия сами по себе не удаляют данные, которые уже находятся у Telegram или платёжного провайдера.

Amugram не задаёт сроки хранения данных на серверах Telegram. Для удаления данных учётной записи Telegram используйте настройки Telegram или обратитесь в Telegram согласно его [политике конфиденциальности](https://telegram.org/privacy/).

## Сторонние сервисы

В зависимости от используемой функции данные могут обрабатываться следующими сервисами:

- **Telegram** — учётная запись, переписка, синхронизация контактов, звонки и регистрация push: [политика Telegram](https://telegram.org/privacy/).
- **Microsoft / Windows** — доставка WNS, разрешения операционной системы и (если включено в сборке) диагностика App Center: [политика Microsoft](https://privacy.microsoft.com/privacystatement).
- **Microsoft Bing Maps** — запросы карт для просмотра карты: [политика Microsoft](https://privacy.microsoft.com/privacystatement).
- **Stripe** — токенизация платежей в поддерживаемых формах оплаты Telegram: [политика Stripe](https://stripe.com/privacy).
- **GitHub** — размещение проекта и сообщения, которые вы отправляете в issues или обсуждения: [политика GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

При открытии внешних ссылок и использовании выбранного вами прокси информация также может быть доступна соответствующему сайту или оператору прокси. Применяются их правила и политики конфиденциальности.

## Ваш выбор

Вы можете управлять разрешениями Windows для контактов, геолокации, камеры и микрофона, синхронизацией контактов и уведомлениями Telegram, а также отображением уведомлений Windows. Необязательными функциями можно перестать пользоваться в любой момент. Отзыв разрешения не отменяет передачу данных, уже отправленных Telegram или другому провайдеру.

Не публикуйте номера телефонов, коды входа, файлы сессий, push-токены и личные журналы в общедоступных GitHub issues. Публичные issues и обсуждения видны другим пользователям.

## Контакты

По вопросам этой политики и локальной обработки данных Amugram свяжитесь с сопровождающим проекта через [репозиторий Amugram на GitHub](https://github.com/SwellLobster338/Amugram-Privacy/issues). Не публикуйте данные учётной записи и личную переписку в открытых issues. По вопросам данных учётной записи Telegram обращайтесь в Telegram.
