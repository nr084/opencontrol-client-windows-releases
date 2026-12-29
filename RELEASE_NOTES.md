# OpenControl Client 1.6.8

## Русский

- Если VPN до входа в Windows получает ошибку протокола, служба завершает очистку и повторяет подключение через 3, 6, 12 и 24 секунды, затем каждые 30 секунд. Успешное подключение или другая ошибка сбрасывает эту последовательность.
- В окне подключения виден обратный отсчёт. Журнал показывает этап сбоя без записи содержимого пакетов. Отключение отменяет ожидание.
- Для отказов авторизации и ошибок проверки сертификата сохранены прежние интервалы.

Проверено автоматическими тестами. Холодный запуск Windows с реальным VPN вручную не проверялся.

## English

- After a protocol error, before-sign-in VPN completes cleanup and retries after 3, 6, 12 and 24 seconds, then every 30 seconds. A successful connection or a different error resets this sequence.
- The connection window shows a countdown. The activity log records the failure stage without packet contents. Disconnect cancels the wait.
- Sign-in rejections and certificate verification failures retain their existing retry intervals.

Covered by automated tests. A Windows cold boot with a live VPN was not tested manually.

# OpenControl Client 1.6.7

## Русский

- После сна клиент повторно связывается со службой. Для VPN до входа он проверяет профиль и возвращается к наблюдению за уже работающим туннелем. Обычное подключение восстанавливается после временной потери связи со службой, если ранее оно было установлено.
- Служба пропускает накопившиеся обновления статуса. Краткая задержка при пробуждении больше не обрывает канал через две секунды.
- Если маршрут к серверу изменился, клиент завершает старую попытку и заново выбирает сетевой интерфейс. Настройка маршрутов без прогресса ограничена 15 секундами. Большие списки продолжают применяться порциями.
- VPN до входа быстрее повторяет настройку адаптера при временных ошибках Windows. В окне видна причина задержки. Обрыв сети при проверке сертификата обрабатывается отдельно от отказа в доверии.

Проверено автоматическими тестами, включая задержку чтения статуса через локальный канал Windows. Сон и холодный запуск компьютера вручную не проверялись.

## English

- After wake, the client reconnects to the service. It checks the profile before resuming observation of a before-sign-in tunnel. A previously established regular connection can recover from temporary loss of service communication.
- The service skips missed status updates and tolerates a slow reader beyond the previous two-second timeout.
- If the route to the VPN server changes, the client ends the stale attempt and selects an interface again. A stalled route setup times out after 15 seconds. Large route lists continue in batches while progressing.
- Before-sign-in VPN retries temporary adapter setup failures sooner. The window shows the cause of the delay. Network interruptions during TLS negotiation are handled separately from certificate trust failures.

Automated tests include a delayed reader on a Windows named pipe. Sleep and cold boot were not tested manually.

# OpenControl Client 1.6.6

## Русский

- Если Windows ещё запускает службу VPN, клиент повторно запрашивает её состояние в течение 30 секунд. При входе пользователя служба запускает отложенное подключение сразу, как только прочитает настройки.
- Если сервер не завершил начальную передачу маршрутов за 45 секунд или настройка сети не продвигается 60 секунд, клиент завершает попытку и очищает свои маршруты. VPN до входа повторяет подключение.
- Если после обрыва ранее работавшего туннеля сервер отклоняет вход, клиент повторяет его один раз через 15 секунд. При повторном отказе обычное подключение останавливается, а служба до входа продолжает попытки с паузой в пять минут. Сообщение об отказе больше не утверждает, что пароль неверный.

Проверено автоматическими тестами. Перезагрузка Windows и обрыв действующего VPN вручную не проверялись.

## English

- The client retries the VPN service status check for up to 30 seconds while Windows starts. At sign-in, the service starts a pending VPN connection as soon as it can read its settings.
- If the initial route list is incomplete after 45 seconds or network setup stalls for 60 seconds, the client ends the attempt and cleans up its routes. Before-sign-in VPN tries again.
- If the server rejects sign-in after an established tunnel drops, the client retries once after 15 seconds. A second rejection stops a regular connection. Before-sign-in VPN continues at five-minute intervals. The message no longer assumes the password is wrong.

Covered by automated tests. A Windows reboot and interruption of a live VPN were not tested manually.

# OpenControl Client 1.6.5

## Русский

- VPN до входа повторяет чтение сохранённой конфигурации после ошибки службы Windows. После неудачного подключения служба продолжает попытки, а для ошибок пароля, сертификата и других постоянных ошибок использует пятиминутную паузу.
- Ссылка «Домашняя страница» открывает сайт OpenControl на языке интерфейса.
- Если при входе Explorer ещё не принимает значки, клиент оставляет окно доступным и повторяет регистрацию значка в трее.

## English

- Before-sign-in VPN retries reading its saved configuration after an error. The service keeps trying after a failed connection, with a five-minute cooldown for password, certificate, and other persistent errors.
- The Home page link opens the OpenControl website in the interface language.
- If Explorer is not ready to accept tray icons at sign-in, the client keeps its window accessible and retries tray registration.

# OpenControl Client 1.6.4

## Русский

- Если Windows не может зашифровать новый пароль, клиент всё равно сохраняет остальные поля профиля и оставляет предыдущую защищённую копию, если она была.
- Ошибки чтения пароля, шифрования и записи профиля показываются отдельно. Пустое поле при включённом сохранении больше не стирает сохранённый пароль.

## English

- If Windows cannot encrypt a new password, the client still saves the other profile fields and keeps any previously protected password.
- Password reading, encryption and profile write failures show distinct messages. An empty field no longer clears the saved password while remembering is enabled.

# OpenControl Client 1.6.3

## Русский

- При полном туннеле подходящие исключения IPv4 получают точные маршруты через исходный интерфейс Windows. Это уменьшает число маршрутов при длинных списках.
- Для остальных исключений клиент сохраняет точные границы маршрутов и применяет изменения небольшими порциями, продолжая обслуживать сеанс VPN между ними.

## English

- With a full tunnel, eligible IPv4 exclusions use specific routes through the original Windows uplink. This reduces the number of routes needed for long lists.
- Other exclusions retain their exact address coverage. The client applies route changes in small batches and services the VPN session between them.

# OpenControl Client 1.6.2

## Русский

- При сохранении списка сетей клиент удаляет конечный обратный слеш и дубли, объединяет покрытые и соседние подсети, когда это сохраняет набор адресов. При ошибке показывает номер строки и сохраняет действующие настройки.
- При отключении клиент сохраняет изменения журнала сразу для группы маршрутов. Это сокращает число обращений к реестру при длинных списках исключений.

## English

- Saving a network list strips trailing backslashes, removes duplicates, and merges covered or adjacent subnets when this preserves the address set. Invalid input reports the line number and leaves the saved settings in place.
- Disconnect batches route journal updates, reducing registry writes for long exclusion lists.

# OpenControl Client 1.6.1

## Русский

- Исправлено восстановление VPN до входа в Windows после выключения и перезагрузки. Если сеть или VPN-адаптер ещё не готовы, служба повторяет попытки с увеличивающейся паузой.
- Если Windows ещё не освободила ресурсы предыдущего туннеля, служба продолжает их проверять и восстанавливать. Новое подключение начинается после подтверждённой очистки.
- Проверка на реальном компьютере после выключения или перезагрузки выполняется вручную.

## English

- Improved VPN recovery before Windows sign-in after shutdown or restart. If the network or VPN adapter is still coming up, the service retries with increasing delays.
- If Windows has yet to release resources from the previous tunnel, the service keeps reconciling them and starts a new connection once cleanup is confirmed.
- Recovery after a physical shutdown or reboot requires manual verification.

# OpenControl Client 1.6.0

## Русский

- Для соединения 1 доступен последовательный режим. Добавляйте и убирайте до 10 профилей, задайте локальный или публичный IPv4 и запустите проверку. Режим выключен по умолчанию.
- Клиент по очереди подключает профили и отправляет по три ICMP-запроса через каждый туннель. Ответившие профили сортируются по среднему времени ответа, которое показано зелёным справа. Непрошедшие проверку отмечаются красным в конце списка и исключаются из очереди.
- Кнопки справа позволяют менять порядок активной очереди и удалять строки. Сортировку по пингу можно вернуть одной кнопкой.
- Если рабочий профиль потерял связь, клиент сначала пробует восстановить его, затем переходит к следующему. После обхода очереди повторяет попытки через 15 секунд. Итог проверки и переключения видны в уведомлениях и журнале.

## English

- Connection 1 supports an optional sequential mode. Add or remove up to ten profiles, enter a private or public IPv4 address, and start the test. The mode is off by default.
- The client connects one profile at a time and sends three ICMP requests through each tunnel. Responsive profiles are ranked by average latency, shown in green on the right. Failed profiles appear in red at the bottom and stay out of the queue.
- Use the buttons on the right to reorder eligible profiles or remove entries. One button restores latency order.
- If the working profile drops, the client tries it again before moving to the next entry. After trying the queue, it waits 15 seconds before starting another round. The test summary and failover appear in notifications and the activity log.

# OpenControl Client 1.5.4

## Русский

- Слева в системном уведомлении показан крупный значок результата: зелёная галочка, белый крест на красном или синяя информационная метка. Маленький щит возле имени отправителя повторяет отметку. Ошибки ручных операций с VPN, профилями, синхронизацией Kerio и обновлениями видны в уведомлениях.
- «Подключить все» и «Отключить все» показывают один итог на команду с номерами и именами туннелей. Итог различает успех, ошибки, отмену и подключения, для которых требуется действие или ещё нет результата.
- Уведомление о найденном обновлении использует синюю «i», успешная установка — зелёную галочку, ошибка обновления — красный крест.

## English

- Windows notifications show a large green check, white cross on red, or blue information badge on the left. The small OpenControl shield by the sender name carries the same status. Notifications report errors from manual VPN operations, profile changes, Kerio sync, and updates.
- Connect all and Disconnect all show one summary per command with tunnel numbers and names. The summary separates successful, failed, cancelled, still-running, and action-required results.
- A new update shows a blue “i”, a successful installation a green check, and an update failure a red cross.

# OpenControl Client 1.5.3

## Русский

- Исправлена отправка уведомлений Windows о ручном подключении и отключении. События нескольких туннелей, полученные одновременно, объединяются в одном уведомлении. После сна уведомления не накапливаются.
- В трее красная точка означает, что активных туннелей нет. При одном и более туннелях точка зелёная. Начиная с двух слева внизу появляется янтарное число активных туннелей, до 10.

## English

- Fixed delivery of Windows notifications for manual connections and disconnections. Simultaneous tunnel events are grouped in one notification. Sleep does not create a notification backlog.
- A red tray dot means zero active tunnels. The dot stays green with one or more, and an amber count appears in the lower-left corner for two through ten active tunnels.

# OpenControl Client 1.5.2

## Русский

### Управление туннелями

- До 10 одновременных VPN-подключений. При двух и более настроенных слотах в меню трея над «Выйти» доступны «Подключить все» и «Отключить все».
- Добавляйте профили и редактируйте или удаляйте свободные, пока другие туннели работают. Профиль действующего подключения доступен для просмотра.

### Интерфейс

- Точки состояния крупнее и выровнены по центру ВКЛ/ВЫКЛ. Все десять помещаются до кнопки «Тема» при минимальной ширине окна.
- Число активных туннелей перенесено в левый нижний угол значка трея и увеличено.
- «Подключение», «Профили», «Сети» и «Настройки» разделены на блоки. В журнале меньше промежутки между событиями и убраны разделительные линии. Ссылка «Домашняя страница» находится во вкладке «О программе».

## English

### Tunnel management

- Up to 10 simultaneous VPN connections. With two or more slots configured, Connect all and Disconnect all appear directly above Exit in the tray menu.
- Add profiles or edit and delete idle profiles while other tunnels are running. Profiles used by running tunnels are read-only.

### Interface

- Larger status dots align with the center of the VPN switch. All ten fit before the Theme button at the minimum window width.
- The larger active tunnel count appears in the tray icon’s lower-left corner.
- Connection, Profiles, Networks and Settings group related controls in cards. Activity rows are closer together and have no dividers. The About tab includes a Home page link.

# OpenControl Client 1.5.1

## Русский

- До 10 профилей Kerio могут работать одновременно. Возле переключателя виден статус каждого настроенного слота. Левый щелчок открывает его подвкладку, правый — управление туннелем и выбор профиля. Точка остаётся и при одном слоте.
- Значок трея в режиме нескольких подключений показывает красную точку при нуле активных VPN, зелёную точку при одном и зелёный счётчик при двух и более. Пункты меню подписаны номером и именем профиля. Через «Сменить профиль» можно запустить отключённый слот.
- При запуске переключателем в режиме нескольких подключений окно остаётся открытым. Контекстное меню в окне следует теме клиента. Нативное меню трея использует тему клиента на поддерживаемых сборках Windows 10/11.
- Уведомление о втором туннеле заменяет предыдущее активное уведомление. Защита от накопления уведомлений во время сна сохраняется.
- Подсказки переключателя, темы и языка описывают действие. Для VPN указано имя профиля или номер слота.
- Вкладка «О программе» показывает сведения о сборке и обновления в отдельных блоках.

## English

- Up to 10 Kerio profiles can run simultaneously. The indicators beside the switch show each slot's state. Left-click to open its subtab, or right-click for tunnel actions and profile selection. Single-connection mode also shows an indicator.
- In multi-connection mode, the tray shows a red dot with zero active tunnels, a green dot with one, and a green count with two or more. Tray entries show the slot number and profile name. Switching profiles can also start an idle slot.
- Using the switch in multi-connection mode keeps the window open. The in-app context menu follows the client's theme. The native tray menu uses that preference on supported Windows 10/11 builds.
- A notification from a second tunnel replaces the preceding active notification. Notifications are still suppressed during sleep.
- Switch, theme and language tooltips describe the action. The VPN switch names the profile or slot.
- About separates build information from update controls.

# OpenControl Client 1.5.0

## Русский

- До 10 одновременных подключений Kerio. Число настраивается. Каждому подключению отведена своя подвкладка с выбором профиля и кнопкой «Сохранить». Управление отдельными туннелями доступно в окне и в меню трея.
- Можно подключить два независимых корпоративных сервера или использовать первый туннель для интернета, а остальные для корпоративных сетей. Для полного туннеля и VPN DNS используется подключение 1. Для дополнительных сетей используйте разные подсети.
- Вкладка «Сети» общая. В режиме «только выбранные» каждый туннель получает пересечение общего списка и сетей своего сервера.
- VPN до входа и автоматическое подключение при входе работают только для подключения 1. Журнал и уведомления показывают номер и профиль. Уведомления получают правильную метку подключения или отключения.
- Служба сохраняет идентификаторы созданных Wintun-адаптеров, чтобы после сбоя или перезагрузки убрать своё оставшееся устройство перед новым подключением. Настройка сети и восстановление выполняются через API Windows.
- Сокращены чтения журнала маршрутов и выделения памяти при переполнении очереди пакетов. Rust stable 1.100.0.

## English

- Up to 10 simultaneous Kerio connections. Choose the count, then assign and save a profile in each numbered subtab. Manage each tunnel from the main window or its own tray menu.
- Connect two separate corporate servers, or use the first tunnel for internet access and the others for corporate networks. Connection 1 handles the default route and VPN DNS. Use distinct subnets for the additional networks.
- The Networks tab is shared. Include mode intersects the common list with the networks advertised by each server.
- Pre-sign-in VPN and automatic connection at sign-in use connection 1 only. History and notifications identify the number and profile. Connection and disconnection notifications use their corresponding status badges.
- The service records the identifiers of Wintun devices it creates, allowing recovery after a crash or reboot before reconnecting. Windows APIs handle network setup and recovery.
- Reduced route journal reads and avoided packet allocations when its queue is full. Rust stable 1.100.0.

# OpenControl Client 1.1.12 — 2026-11-15

## Русский

- После создания Wintun служба сначала открывает сессию адаптера и ждёт готовности того же интерфейса. Это исправляет порядок настройки, при котором Windows ARM64 могла постоянно повторять попытку. Обёртка сохраняет дескриптор сразу после создания, даже если индекс ещё не готов. При постоянной ошибке клиент показывает этап и доступный код Windows.
- Сокращено число синхронных записей журнала маршрутов. Подтверждённая очистка выполняется один раз. Сеть по-прежнему настраивается через API Windows внутри EXE.
- Значок в трее получает стабильный идентификатор для пути установки. После перехода со старой версии Windows может потребовать один раз закрепить значок заново.
- Сборка Rust stable 1.100.0. Живой прогон VPN на ARM64 и сохранение значка после перезагрузки предстоит проверить вручную.

## English

- After creating Wintun, the service opens the session before configuring Windows and waits for that same interface. This fixes the setup order that could cause repeated connection attempts on Windows ARM64. The wrapper takes ownership immediately, before the interface index is available. A persistent error displays its stage and the Windows code when available.
- Reduced synchronous route journal writes and skipped redundant cleanup. Windows networking is still configured inside the executable through Windows APIs.
- The tray icon uses a stable identity for its installed path. Windows may require pinning the new icon once after upgrading.
- Built with Rust stable 1.100.0. Live ARM64 VPN and tray placement after reboot still need manual verification.

# OpenControl Client 1.1.11 — 2026-11-15

## Русский

- Настройка адреса, MTU и DNS туннеля выполняется внутри EXE через API Windows. Подключение и очистка больше не запускают PowerShell и netsh.
- Сохраняются проверки принадлежности адаптера, чтение DNS после записи и журнал восстановления.
- В разделе «О программе» видны дата компиляции в UTC и версия компилятора Rust.
- Уведомления выглядят как «Подключено: профиль» и «Отключено: профиль». Уведомление об отключении отправляется после успешного ручного отключения.
- Прямое чтение DNS заняло в среднем около 18 мс на проверенном компьютере. Это замер только чтения. Полное подключение и восстановление после перезагрузки требуют отдельной ручной проверки.

## English

- Tunnel address, MTU and DNS are configured inside the executable with Windows APIs. Connection setup and cleanup no longer launch PowerShell or netsh.
- Adapter identity checks, DNS read-back and the recovery journal remain in use.
- About shows the UTC build date and the Rust compiler version.
- Notifications read “Connected: profile” and “Disconnected: profile”. The disconnection notification follows successful manual disconnect.
- In-process DNS reads averaged about 18 ms on the tested computer. This measures only reads. Full connection timing and reboot recovery still need manual verification.

# OpenControl Client 1.1.10 — 2026-11-15

## Русский

- VPN до входа запускает служба Windows. Пока сеть поднимается, служба повторяет подключение. Ошибки сертификата, учётных данных и конфигурации отображаются в клиенте.
- После входа клиент показывает состояние уже запущенного службой туннеля. Закрытие или сбой окна не разрывает этот туннель. Явная команда отключения завершает соединение и ждёт очистки.
- Уменьшили задержку первой повторной отправки UDP с трёх секунд до одной и отключили буферизацию коротких TCP-сообщений авторизации. Время подключения на реальной сети пока не измерялось.
- Сборка Rust stable 1.100.0. Перезагрузка с установленной службой и реальным VPN-сервером требует отдельной проверки.

## English

- The Windows service starts the pre-sign-in VPN and retries while networking comes up. Certificate, credential and configuration errors are shown in the client.
- After sign-in, the client displays the service-owned tunnel. Closing or losing the window leaves the tunnel running. An explicit Disconnect waits for cleanup.
- Reduced the first UDP retry delay from three seconds to one and disabled buffering for small TCP authentication messages. Live connection times have yet to be measured.
- Built with Rust stable 1.100.0. Installed-service reboot testing against a live VPN server remains pending.

# OpenControl Client 1.1.9 — 2026-10-30

## Русский

Исправлен дополнительный случай блокировки восстановления сети: скрытый остаточный адаптер сохраняет идентификатор в Windows, но уже не имеет IP/DNS-привязок. Клиент подтверждает отсутствие привязок полным перечислением IP-интерфейсов, DNS-клиентов и адаптеров. Остаточная запись больше не блокирует новое соединение; исходные сведения DNS сохраняются в защищённом архиве восстановления. Ошибки перечисления и внешние изменения DNS по-прежнему требуют безопасного восстановления. Общий драйвер Wintun автоматически не удаляется.

## English

Fixed an additional recovery block caused by a phantom adapter that retains a Windows identifier but has no IP/DNS bindings. The client requires successful full enumeration of IP interfaces, DNS clients and adapters before retiring the stale record. Original DNS recovery data is retained in a protected archive. Enumeration failures and external DNS changes still block unsafe recovery. The shared Wintun driver is not automatically removed.

# OpenControl Client 1.1.8 — 2026-10-30

## Русский

Исправлена блокировка «Не удалось восстановить сеть» после исчезновения VPN-адаптера, в том числе после перезагрузки. Очистка подтверждает отсутствие прежнего адаптера по списку интерфейсов Windows. Сохранившийся адаптер определяется по его идентификатору, даже если номер интерфейса изменился. Ошибки чтения не считаются доказательством отсутствия; внешние изменения DNS не перезаписываются, а сведения восстановления сохраняются при ошибке записи.

После обновления повторите подключение. Удалять журнал восстановления вручную не требуется. Другие причины ошибок восстановления по-прежнему блокируют подключение, чтобы не повредить настройки сети.

## English

Fixed the “Network recovery failed” block when the previous VPN adapter disappears, including after reboot. Cleanup confirms absence using the Windows interface table. A surviving adapter is identified by its LUID even if its interface index changes. Read failures do not imply absence; external DNS changes are not overwritten, and recovery evidence is retained if saving fails.

Retry connecting after upgrading. Manual recovery-journal deletion is not required. Other recovery failures still block connection to protect network settings.

# 1.1.7 — 2026-10-29

## Русский

Переключатель режима перенесён из Настроек во вкладку «Сети», рядом с существующим списком. ВЫКЛ (по умолчанию) — сети списка исключаются из VPN. ВКЛ — только сети списка направляются через VPN. Список общий для обоих режимов; изменения применяются при следующем подключении. Поведение маршрутизации 1.1.6 сохранено. Подписи, подсказки и кнопка сохранения сразу отражают выбранный режим.

## English

Moved the routing mode switch from Settings to Networks, beside the existing shared list. OFF (default) excludes listed networks from VPN. ON routes only listed networks through VPN. Both modes use the same list; changes apply on the next connection. Routing behavior from 1.1.6 is preserved. Labels, hints and the save button immediately reflect the selected mode.

# OpenControl Client 1.1.6

## Русский

- В Настройках появился переключатель «Только выбранные сети через VPN» в стиле ВКЛ/ВЫКЛ. ВЫКЛ — исключать сети из VPN (по умолчанию); ВКЛ — направлять через VPN только сети из списка во вкладке «Сети».
- Список общий для профилей: до 128 IPv4 CIDR. Пустой список в режиме ВКЛ не добавляет маршрутов через VPN. Серверные обновления ROUTES не расширяют выбранный список; адрес сервера защищён маршрутом через исходное подключение.
- В режиме ВКЛ серверный DNS используется только если его адрес входит в список; остальной трафик и IPv6 идут напрямую. При необходимости добавьте адрес корпоративного DNS как `/32`.
- Старые настройки сохраняют режим исключений. Изменения применяются при новом соединении. Для VPN до входа сохраните конфигурацию заново — отключите и снова включите этот режим запуска.
- Три MSI: x86, x64, ARM64; RU/EN в каждом. **1.1.6 · build 13**, Protocol Library 0.9.0, Rust stable 1.99.1.
- [Проверки и ограничения](https://github.com/nr084/opencontrol-client-windows-releases/blob/main/README.md#checks-and-limitations): автоматические проверки не заменяют проверку реальных маршрутов Windows. Действующий VPN не прерывался. MSI/EXE без издательской подписи; Wintun подписан.

## English

- Settings now has an ON/OFF “Route only selected networks through VPN” switch. OFF excludes listed networks (default); ON routes only the Networks-tab list through VPN.
- The list is shared by profiles: up to 128 IPv4 CIDRs. Empty ON-mode lists add no VPN routes. Server ROUTES updates cannot expand the selection; the server endpoint retains its original-uplink bypass.
- In ON mode, server DNS is used only if its address belongs to the list; other traffic and IPv6 go directly. Add the corporate DNS address as `/32` when needed.
- Existing settings retain exclusion mode. Changes apply on a new connection. Re-save before-sign-in VPN configuration by disabling and re-enabling that startup mode.
- Three MSI packages: x86, x64, ARM64; RU/EN in each. **1.1.6 · build 13**, Protocol Library 0.9.0, Rust stable 1.99.1.
- [Validation and limitations](https://github.com/nr084/opencontrol-client-windows-releases/blob/main/README.md#checks-and-limitations): automated checks are not live Windows routing acceptance. The existing VPN was not interrupted. MSI/EXE are unsigned; Wintun is signed.

---

# OpenControl Client 1.1.5

## Русский

- Двойной щелчок по значку трея разворачивает скрытое или свёрнутое окно; повторный двойной щелчок скрывает открытое окно в трей. Он больше не запускает VPN и не разрывает текущее соединение.
- Одиночный щелчок и пункт «Открыть OpenControl Client» показывают окно. Сопутствующие события двойного щелчка подавляются, чтобы окно не открывалось повторно сразу после скрытия.
- Улучшен отклик: обработка трея выполняется раньше фоновых проверок, открываемое окно отрисовывается в том же кадре, при скрытии лишний кадр не рисуется. Ускорена CPU-отрисовка непрозрачных панелей без повышения графических требований.
- Три MSI: x86, x64, ARM64; русский и английский в каждом. Версия **1.1.5 · build 12**, Protocol Library 0.9.0, Rust stable 1.99.1.
- [Проверки и ограничения](https://github.com/nr084/opencontrol-client-windows-releases/blob/main/README.md#checks-and-limitations). Действующий VPN не прерывался. EXE/MSI без издательской подписи; официальный Wintun подписан.

## English

- Double-click the tray icon to restore a hidden or minimized window, or hide an open window to the tray. It no longer starts VPN and does not disconnect an active session.
- A single click and “Open OpenControl Client” show the window. Trailing double-click events are suppressed so the window does not immediately reopen after hiding.
- Improved responsiveness: tray events are handled before background checks, opening windows are rendered in the same frame, and unnecessary drawing is skipped when hiding. Opaque panel CPU rendering is faster without higher graphics requirements.
- Three MSI packages: x86, x64, ARM64; Russian and English in each. Version **1.1.5 · build 12**, Protocol Library 0.9.0, Rust stable 1.99.1.
- [Validation and limitations](https://github.com/nr084/opencontrol-client-windows-releases/blob/main/README.md#checks-and-limitations). The existing VPN was not interrupted. EXE/MSI are unsigned; official Wintun is signed.

---

# OpenControl Client 1.1.4

## Русский

- Переключатель ВКЛ/ВЫКЛ реагирует в том же кадре: бегунок переходит в середину, справа вращается индикатор с подписью «Подключение…» или «Отключение…».
- ВКЛ отображается только после подтверждённого подключения. ВЫКЛ — после завершения сеанса; во время отключения повторные команды не запускаются.
- Подключение можно отменить повторным нажатием. При запросе сертификата показывается «Подтвердите сертификат», без вращения. После завершения операции индикатор исчезает; ошибки остаются видны.
- Три MSI: x86, x64, ARM64; русский и английский в каждом. Версия **1.1.4 · build 11**, Protocol Library 0.9.0, Rust stable 1.99.1.
- [Проверки и ограничения](https://github.com/nr084/opencontrol-client-windows-releases/blob/main/README.md#checks-and-limitations). Действующий VPN не прерывался. EXE/MSI без издательской подписи; официальный Wintun подписан.

## English

- ON/OFF responds in the same frame: the knob moves to the center and a spinner with “Connecting…” or “Disconnecting…” appears on its right.
- ON is shown only after a confirmed connection. OFF is shown after the session ends; repeated commands cannot restart an operation while disconnection is finishing.
- Click again to cancel a connection attempt. Certificate consent displays “Review certificate” without spinning. The indicator disappears when the operation finishes; errors remain visible.
- Three MSI packages: x86, x64, ARM64; Russian and English in each. Version **1.1.4 · build 11**, Protocol Library 0.9.0, Rust stable 1.99.1.
- [Validation and limitations](https://github.com/nr084/opencontrol-client-windows-releases/blob/main/README.md#checks-and-limitations). The existing VPN was not interrupted. EXE/MSI are unsigned; official Wintun is signed.

---

# OpenControl Client 1.1.3

## Русский

- Двойной щелчок левой кнопкой по значку трея подключает выбранный профиль. Уже работающее подключение сохраняется; при необходимости клиент открывает настройки, запрос пароля или подтверждение сертификата.
- Одинарный щелчок по-прежнему открывает окно: клиент учитывает настроенную в Windows скорость двойного щелчка, чтобы два действия не мешали друг другу.
- Исправлена обработка ВКЛ/ВЫКЛ: стабильная область нажатия и одна команда после завершения отрисовки, включая повторные проходы интерфейса. Отключение отменяет также ожидающее подтверждение сертификата.
- Три MSI: x86, x64, ARM64; русский и английский в каждом. Версия клиента **1.1.3 · build 10**. Protocol Library 0.9.0 и Rust stable 1.99.1.
- [Проверки и ограничения](https://github.com/nr084/opencontrol-client-windows-releases/blob/main/README.md#checks-and-limitations). Действующий VPN не прерывался. EXE/MSI без издательской подписи; официальный Wintun имеет проверенную подпись.

## English

- Double-left-click the tray icon to connect the selected profile. An active connection is preserved; missing settings, password or certificate consent open the client when needed.
- A single click still opens the window. The Windows double-click interval separates the two gestures so they do not interfere.
- Fixed ON/OFF handling with a stable click target and one intent committed after rendering, including repeated UI layout passes. Turning OFF also cancels pending certificate consent.
- Three MSI packages: x86, x64, ARM64; Russian and English in each. Client **1.1.3 · build 10**. Protocol Library 0.9.0 and Rust stable 1.99.1.
- [Validation and limitations](https://github.com/nr084/opencontrol-client-windows-releases/blob/main/README.md#checks-and-limitations). The existing VPN was not interrupted. EXE/MSI are unsigned; official Wintun has its own verified signature.

---

# OpenControl Client 1.1.2

## Русский

- Сервер получает конкретную версию Windows, выпуск, номер сборки с обновлением и нативную архитектуру x86/x64/ARM64 вместо общей строки Windows 10/11.
- При эмуляции дополнительно указывается архитектура клиента. Например: `Windows 11 24H2 (26100.1234), ARM64 (client x64)`.
- Определение выполняется при каждом новом подключении, включая VPN до входа в Windows. Старые сохранённые конфигурации совместимы; устаревшее поле ОС игнорируется.
- Имя компьютера, имя пользователя Windows и серийные номера не передаются. При недоступных сведениях используется нейтральное обозначение без угадывания.
- Новые сведения появятся после обновления и переподключения. Версия приложения передаётся отдельно: **1.1.2 · build 9**.
- Три MSI: x86, x64, ARM64; русский и английский в каждом. Protocol Library 0.9.0; Rust stable 1.99.1.
- [Проверки и ограничения](https://github.com/nr084/opencontrol-client-windows-releases/blob/main/README.md#checks-and-limitations). EXE/MSI без издательской подписи; официальный Wintun имеет собственную проверенную подпись.

## English

- The server receives the specific Windows version, release, OS build with update revision and native x86/x64/ARM64 architecture instead of Windows 10/11.
- Emulated clients also report their process architecture. Example: `Windows 11 24H2 (26100.1234), ARM64 (client x64)`.
- Detection runs on every new connection, including before-sign-in VPN. Existing saved configurations remain compatible; obsolete OS fields are ignored.
- Computer names, Windows user names and serial numbers are not transmitted. Unavailable details use a neutral fallback rather than guessed values.
- Update and reconnect to see the new description. The application version remains separate: **1.1.2 · build 9**.
- Three MSI packages: x86, x64, ARM64; Russian and English in each. Protocol Library 0.9.0; Rust stable 1.99.1.
- [Validation and limitations](https://github.com/nr084/opencontrol-client-windows-releases/blob/main/README.md#checks-and-limitations). EXE/MSI have no publisher signature; official Wintun has its own verified signature.

---

# OpenControl Client 1.1.1

## Русский

- Настройки разбиты на отдельные блоки: клиент, автоподключение, перенос соединений и синхронизация.
- VPN до входа в Windows и подключение после запуска клиента теперь взаимоисключающие. Автозапуск самого приложения настраивается отдельно.
- Одна кнопка «Включить VPN до входа» открывает выбор профиля. После подтверждения и успешного сохранения она становится «Отключить VPN до входа». Отмена или ошибка не меняет прежний режим.
- Последний выбранный профиль запоминается как профиль по умолчанию. Отдельный чекбокс убран; сортировка не сбрасывает выбор.
- Убран неподдерживаемый символ рядом с состоянием синхронизации.
- Windows 10/11: x86, x64, ARM64; русский и английский в каждом MSI. Версия 1.1.1, build 8; Protocol Library 0.9.0.
- [Результаты и ограничения проверок](https://github.com/nr084/opencontrol-client-windows-releases/blob/main/README.md#checks-and-limitations). EXE/MSI не подписаны издательским сертификатом; официальный драйвер Wintun подписан отдельно.

## English

- Settings are grouped into client startup, automatic connection, connection transfer and file synchronization.
- VPN before Windows sign-in and VPN on client startup are now mutually exclusive. Starting the application itself remains independent.
- One “Enable VPN before sign-in” button opens profile selection. After approval and a successful save it becomes “Disable VPN before sign-in”. Cancellation or failure preserves the previous mode.
- The last selected profile is remembered as the default. Removed the separate checkbox; sorting preserves the selection.
- Removed the unsupported synchronization status glyph.
- Windows 10/11: x86, x64, ARM64; Russian and English in every MSI. Version 1.1.1, build 8; Protocol Library 0.9.0.
- [Validation results and limitations](https://github.com/nr084/opencontrol-client-windows-releases/blob/main/README.md#checks-and-limitations). EXE/MSI have no publisher signature; official Wintun has its own verified signature.

---

# OpenControl Client 1.1.0

## Русский

- Обновлена OpenControl Protocol Library до 0.9.0; Rust stable 1.99.1.
- Один координатор ведёт весь сеанс: повторные списки сетей не пересоздают туннель, ключи и защиту от повторных пакетов. Незавершённый список START без END не применяется.
- Применение маршрутов подтверждается по операциям. Ошибки повторяются, частично созданные ресурсы учитываются; маршрут к VPN-серверу защищается через исходный интерфейс до полного туннеля.
- Журнал восстановления хранит сведения о маршрутах и DNS. Чужие изменения не затираются; при неудачной очистке повторное подключение блокируется до восстановления.
- В профиле появился выключенный по умолчанию совместимый режим Legacy. Он обеспечивает более слабую защиту без GCM-аутентификации, требует явного выбора и нового соединения. AES-GCM остаётся штатным режимом; автоматического понижения защиты нет.
- Проверяются оба слота ключей, поколения, подтверждения rekey и отмена старых сеансов. Активность управляющего канала и UDP учитывается отдельно. Бесшовная смена UDP endpoint не заявляется.
- Windows 10/11: три MSI — x86, x64, ARM64, русский и английский в каждом. Версия 1.1.0, build 7.
- Фактические результаты и ограничения проверок: [VALIDATION.md](https://github.com/nr084/opencontrol-client-windows-releases/blob/main/README.md#checks-and-limitations). EXE/MSI не подписаны издательским сертификатом; официальный Wintun 0.14.1 имеет отдельную действительную подпись.

## English

- Updated OpenControl Protocol Library to 0.9.0; Rust stable 1.99.1.
- One coordinator owns the entire session. Repeated route advertisements preserve the tunnel, keys and replay state. START without END is staged, never applied prematurely.
- Route operations are acknowledged individually. Failures are retried and partial resources remain tracked. The VPN endpoint is protected through the original uplink before full-tunnel routes.
- A recovery journal retains route/DNS state. External edits are not overwritten; failed cleanup blocks reconnect until restoration succeeds.
- Optional per-profile Legacy mode defaults to off. It has weaker protection without GCM authentication, requires explicit opt-in and a new connection. AES-GCM remains the default; errors never cause automatic downgrade.
- Both key slots, generations, rekey acknowledgments and stale-session cancellation are checked. Control and UDP liveness are separate. Seamless UDP endpoint migration is not claimed.
- Three Windows 10/11 MSI packages: x86, x64, ARM64, each with Russian and English. Version 1.1.0, build 7.
- Actual checks and limitations: [VALIDATION.md](https://github.com/nr084/opencontrol-client-windows-releases/blob/main/README.md#checks-and-limitations). EXE/MSI have no publisher signature; the official Wintun 0.14.1 driver has its own valid signature.

---

# OpenControl Client 1.0.5

## Русский

- Подсказка трея показывает название активного туннеля, состояние и трафик за сессию. Длинные имена и эмодзи не вытесняют счётчики.
- В Настройках отдельно управляются запуск клиента при входе в Windows и подключение к выбранному туннелю после запуска приложения.
- Автоподключение по умолчанию выключено, использует сохранённый пароль и подтверждённый сертификат. Если данных не хватает, открывается окно клиента. Работающее соединение службы сохраняется.
- Выбор туннеля сохраняется при переименовании и сортировке. Удаление выбранного профиля отключает автоподключение; ручное отключение не запускает его повторно.
- Версия 1.0.5 · build 6. MSI x86, x64 и ARM64, RU/EN в каждом. 95 автоматических тестов. Проверка входа в Windows и VPN на целевых устройствах остаётся отдельной приёмкой.

## English

- The tray tooltip includes the active tunnel name, state and session traffic. Long Unicode names do not displace traffic counters.
- Settings separates client startup at Windows sign-in from connecting a selected tunnel when the application starts.
- Automatic connection is off by default and uses a saved password and trusted certificate. Missing data opens the client window. An existing service connection is preserved.
- Tunnel selection survives renaming and sorting. Deleting the selected profile disables automatic connection; manual disconnection does not trigger it again.
- Version 1.0.5 · build 6. Bilingual x86, x64 and ARM64 MSI packages. 95 automated tests. Actual Windows sign-in and VPN acceptance on target devices remain separate checks.

---

# OpenControl Client 1.0.4

## Русский

- Убраны повторные уведомления при автоматическом восстановлении VPN после сна и сетевых обрывов. История подключений и восстановление работают как прежде.
- Одно уведомление об успехе относится к ручному подключению, переподключению или смене профиля.
- Сон, выключение/затемнение экрана, блокировка и отключение пользовательского сеанса отменяют ожидающее уведомление. Режим тишины Windows также учитывается. Пропущенные уведомления не воспроизводятся после возвращения.
- Подхват соединения, созданного службой до входа, не создаёт лишнее уведомление. Устаревший текущий баллон этого значка убирается при смене состояния; чужие уведомления не затрагиваются.
- Версия 1.0.4 · build 5; MSI для x86, x64 и ARM64, RU/EN в каждом.
- 89 автоматических тестов и нативная проверка на собственном скрытом окне. Физические циклы Modern Standby на ноутбуке ещё требуют проверки.

## English

- Automatic VPN recovery after sleep or network loss no longer repeats success notifications. Recovery and activity logging are preserved.
- One success notification belongs to a manual connect, reconnect or profile switch.
- Sleep, display off/dim, session lock and session disconnection cancel a pending notification. Windows notification suppression is respected. Missed notifications are not replayed on return.
- Attaching to a pre-sign-in service tunnel is silent. The icon's stale current balloon is cleared on state changes; other applications' notifications are untouched.
- Version 1.0.4 · build 5; bilingual x86, x64 and ARM64 MSI packages.
- 89 automated tests plus native checks on an owned hidden window. Physical Modern Standby cycles on a laptop remain untested.

---

# OpenControl Client 1.0.3

## Русский

- Синхронизация сохраняет изменения профиля и пароля перед выгрузкой. Добавлены время последней попытки, число изменений в обе стороны и причина ошибки; временные ошибки повторяются через час, конфликты решаются вручную.
- Экспорт CFG оформлен в формате Kerio: UTF-8 без BOM, LF, отступы по два пробела, секция application. Синхронизация сохраняет существующие параметры приложения.
- В настройках можно включать и выключать запуск клиента при входе в Windows.
- Добавлено подключение профиля по умолчанию до входа пользователя через службу. Включение требует сохранённого пароля, подтверждённого сертификата и UAC. Защищённая копия хранится для SYSTEM/администраторов; после изменения профиля настройку нужно применить повторно.
- После входа клиент управляет уже работающим туннелем. При смене профиля старое соединение завершается перед новым.
- Обновлены RU/EN-инструкции и скриншоты. MSI x86/x64/ARM64, оба языка в каждом пакете. Версия сервера: 1.0.3 · build 4.
- 85 автоматических тестов. Проверка фактической перезагрузки, UAC и подключения до входа на целевом компьютере остаётся необходимой; реальный корпоративный VPN и ARM VM здесь не проверялись.

## English

- Synchronization saves profile and password edits before upload. Settings shows the last attempt time, bidirectional change counts and errors. Temporary failures retry hourly; conflicts require a choice.
- CFG export follows Kerio formatting: UTF-8 without BOM, LF, two-space indentation, application section. Sync preserves existing application options.
- Settings can enable or disable client startup at Windows sign-in.
- The default VPN profile can connect through the service before sign-in. Enabling requires a saved password, trusted certificate and UAC. The protected copy is restricted to SYSTEM/Administrators; apply again after profile changes.
- After sign-in, the client controls the running tunnel. Profile switching finishes the old connection first.
- Updated RU/EN guides and screenshots. Bilingual x86/x64/ARM64 MSI packages. Server-reported version: 1.0.3 · build 4.
- 85 automated tests. Actual reboot/UAC/pre-sign-in VPN acceptance remains necessary on the target machine; real corporate VPN and ARM VM operation were not tested here.

---

# OpenControl Client 1.0.2

## Русский

- После успешного обновления открывается главное окно. Учтён переход с предыдущего обновлятора, который передавал `--autostart`; обычный запуск с Windows остаётся в трее.
- Импорт Kerio предлагает найденный `%APPDATA%\Kerio\VpnClient\user.cfg` только из Roaming. Можно использовать его, выбрать свой CFG или отменить импорт. При отсутствии файла сразу открывается выбор.
- Сохранены предварительный просмотр и запрос при дублях. До подтверждения профили не изменяются, исходный CFG не перезаписывается.
- Обновлены RU/EN-инструкции и скриншоты. Версия, передаваемая серверу: **1.0.2 · build 3**.
- Три MSI: x86, x64 и ARM64, в каждом русский и английский. 79 автоматических тестов и проверки содержимого MSI пройдены. Полный цикл автообновления с UAC на чистой VM и работа на целевой ARM VM не проверены.

## English

- Successful updates open the main window, including upgrades from the previous updater passing `--autostart`. Normal Windows sign-in startup remains in the tray.
- Kerio import offers the detected `%APPDATA%\Kerio\VpnClient\user.cfg` from Roaming only. Use it, choose your own CFG, or cancel. If missing, the file picker opens directly.
- Import preview and duplicate decisions remain required. Profiles stay unchanged before confirmation; the source CFG is not overwritten.
- Updated RU/EN guides and screenshots. Server-reported version: **1.0.2 · build 3**.
- Three bilingual MSI packages: x86, x64 and ARM64. 79 automated tests and MSI payload checks passed. Full automatic upgrade/UAC on a clean VM and the target ARM VM remain untested.

---

# OpenControl Client 1.0.1

## Русский

- Сервер получает актуальную версию Windows-клиента: 1.0.1 · build 2 вместо постоянного 0.1.0 · build 1. Версия берётся из сборки и обновляется при следующем подключении.
- При нескольких профилях в трее есть «Сменить профиль». Одно нажатие на другой профиль отключает текущий туннель и автоматически подключает выбранный после очистки сети. Повторные действия не запускают параллельные сеансы. При необходимости открывается запрос пароля или сертификата.
- Журнал показывает дату, время Windows, название туннеля, подключения, отключения и ошибки. Последние 500 событий сохраняются в памяти между переключениями профилей до выхода из клиента.
- «© 2026 nr084» в разделе «О программе» и свойствах EXE.
- MSI для x86, x64 и ARM64; RU/EN. Обновлены документация и скриншоты.

## English

- The server receives the actual Windows client version: 1.0.1 · build 2 instead of the hard-coded 0.1.0 · build 1. Version metadata comes from the build and updates on the next connection.
- Multiple profiles enable the tray’s Switch profile menu. Selecting another profile disconnects the current tunnel, completes network cleanup and connects the chosen profile automatically. Duplicate actions cannot start overlapping sessions; credentials or certificate consent are requested only when needed.
- Activity shows Windows local date/time, tunnel name, connections, disconnections and errors. Up to 500 events remain in memory across profile switches until application exit.
- © 2026 nr084 in About and EXE properties.
- x86, x64 and ARM64 MSI, RU/EN; refreshed documentation and screenshots.

---

# OpenControl Client 1.0.0

## Русский

- О программе: кликабельная домашняя страница, ручная и ежедневная проверка обновлений GitHub. Новая версия автоматически скачивается и проверяется по SHA256; тихая установка ждёт отключения VPN, без принудительной перезагрузки. Возможен запрос UAC.
- Новое обновление отмечается жёлтым восклицательным знаком в трее и уведомлением; значок подключения остаётся виден.

- Единое название OpenControl Client: окно, установщик, папка установки, ярлыки, автозапуск, сведения о программе и службе. Обновлены значки информации и предупреждения в мастере установки.

- Русский язык по умолчанию при первом запуске; сохранённый выбор языка не сбрасывается.

- Исправлено повторное подключение после неверного пароля: завершённый IPC-канал заменяется новым после очистки сеанса, без перезапуска службы. Кратковременная занятость канала ожидается до 5 секунд; ошибки службы разделены по причинам.
- Исправлено обновление GUID-значка трея: подключение показывает зелёную точку в белой оправе. Крестик окна скрывает и неподключённый клиент; выход только через меню трея.
- Шрифт интерфейса — установленный в Windows Segoe UI. «Client» под названием; справа от переключателя — причина ошибки, без дублирующего статуса. Включение VPN не требует отдельного чекбокса разрешения.
- Пакеты: `OpenControl-client-1.0.0-windows-{x86,x64,arm64}.msi`.

- Переключатель ВКЛ / ВЫКЛ без подписи «Подключить»; вкладки одинаковой ширины, адаптивные ряды для узкого окна.
- Новый крупный зелёный щит на прозрачном фоне. Плавные контуры, сглаживание отметок трея, ICO 16–256 px и PNG 1024 px; картинка в окне подготавливается под текущий DPI.
- При подключении — зелёная точка с белой обводкой, без подключения — красный крестик. Меню трея переведено сразу при запуске и при смене языка.
- Подсказка трея показывает суммарный трафик сессии: отправлено / получено. Автоматическое восстановление соединения сохраняет сумму; новая сессия сбрасывает счётчики.
- После интерактивной установки кнопка «Готово» открывает интерфейс. При входе в Windows интерфейс автоматически запускается в трей, без автоматического подключения VPN. Штатное удаление убирает запись автозапуска.
- В импорте, включая первый запуск, доступен выбор любого CFG. Для дублей нужно выбрать: оставить существующие, заменить данными файла или сохранить оба варианта. Замена сохраняет локальную идентичность профиля и доверие сертификату.
- Экспорт по умолчанию в **user.cfg**. Автоматическая синхронизация раз в час; ручная синхронизация доступна. Во время подключения или редактирования проверка откладывается.
- Новый или изменившийся сертификат требует подтверждения доверия; просроченный требует отдельного согласия. Выбор запоминается для конкретного отпечатка.

**Windows 10/11 · x86 / x64 / ARM64 · RU + EN в каждом MSI.** Установщик русский. Перед обновлением выберите «Выйти» в трее старой версии. Wintun 0.14.1 имеет официальную подпись; EXE/MSI проекта не подписаны издателем.

Проверки сборки и тестов описаны в [VALIDATION.md](https://github.com/nr084/opencontrol-client-windows-releases/blob/v1.0.0/VALIDATION.md). Реальное подключение, полный цикл установки службы и целевая Windows 11 ARM VM на Mac ещё требуют проверки; номер 1.0 не означает, что эти проверки выполнены. В исходниках, пакетах и скриншотах нет личных соединений пользователя.

## English

- About: clickable home page, manual and daily GitHub update checks. New releases download automatically with SHA256 verification; silent installation waits for VPN disconnection, with no forced restart. Windows may request UAC.
- Available updates show a yellow tray exclamation badge and a version notification while retaining the VPN status badge.

- Consistent OpenControl Client branding across the window, installer, installation folder, shortcuts, startup entry, About and service display name. Updated information and warning icons in the installer.

- Russian is the first-launch default; saved language preferences are preserved.

- Fixed retry after an incorrect password: the completed IPC pipe is replaced after session cleanup, without restarting the service. Transient pipe contention is retried for up to 5 seconds; service errors now identify the failure category.
- Fixed GUID-based tray icon updates: connected sessions show a green dot with a white rim. Closing the window hides even an idle client; only tray Exit terminates it.
- Uses the installed Windows Segoe UI font. “Client” appears below the title; the area to the right of the switch shows failure reasons without a duplicate connection status. Enabling VPN requires no separate permission checkbox.
- Packages: `OpenControl-client-1.0.0-windows-{x86,x64,arm64}.msi`.

- ON / OFF switch without a Connect caption; equal-width tabs and adaptive rows for narrow windows.
- Larger green shield on a transparent background. Smooth contours, antialiased tray badges, 16–256 px ICO and 1024 px PNG; the UI image is filtered for the current DPI.
- Connected: green dot with a white rim. Disconnected: red cross. Tray menus localize from startup and immediately on language changes.
- Tray tooltip displays session Upload / Download totals. Automatic reconnect retains totals; a new session resets them.
- Finish opens the interface after an interactive installation. Windows sign-in starts the interface in the tray without connecting VPN automatically. Standard uninstall removes the startup entry.
- Choose any CFG in import, including first launch. Duplicates require Keep existing / Replace from file / Keep both. Replacement preserves local profile identity and certificate trust.
- Export defaults to **user.cfg**. Automatic synchronization is hourly, with manual Sync now; checks defer while connected or editing profiles.
- New or changed server certificates require confirmation; expired certificates require separate consent. Decisions are remembered for that fingerprint.

**Windows 10/11 · x86 / x64 / ARM64 · RU + EN in each MSI.** Russian installer. Exit the previous version from its tray menu before upgrading. Wintun 0.14.1 is officially signed; project EXE/MSI are not publisher-signed.

See [VALIDATION.md](https://github.com/nr084/opencontrol-client-windows-releases/blob/v1.0.0/VALIDATION.md) for actual checks. Real VPN, installed service lifecycle and the target Windows 11 ARM VM on Mac still need acceptance testing; version 1.0 does not imply those checks passed. No personal user connections are included in sources, packages or screenshots.

<details>
<summary>Screenshots / Скриншоты — RU</summary>

![connection ru](https://raw.githubusercontent.com/nr084/opencontrol-client-windows-releases/v1.0.0/assets/connection-ru.png)

![profiles ru](https://raw.githubusercontent.com/nr084/opencontrol-client-windows-releases/v1.0.0/assets/profiles-ru.png)

![settings ru](https://raw.githubusercontent.com/nr084/opencontrol-client-windows-releases/v1.0.0/assets/settings-ru.png)

![networks ru](https://raw.githubusercontent.com/nr084/opencontrol-client-windows-releases/v1.0.0/assets/networks-ru.png)

![about ru](https://raw.githubusercontent.com/nr084/opencontrol-client-windows-releases/v1.0.0/assets/about-ru.png)

</details>

<details>
<summary>Screenshots / Скриншоты — EN</summary>

![connection en](https://raw.githubusercontent.com/nr084/opencontrol-client-windows-releases/v1.0.0/assets/connection-en.png)

![profiles en](https://raw.githubusercontent.com/nr084/opencontrol-client-windows-releases/v1.0.0/assets/profiles-en.png)

![settings en](https://raw.githubusercontent.com/nr084/opencontrol-client-windows-releases/v1.0.0/assets/settings-en.png)

![networks en](https://raw.githubusercontent.com/nr084/opencontrol-client-windows-releases/v1.0.0/assets/networks-en.png)

![about en](https://raw.githubusercontent.com/nr084/opencontrol-client-windows-releases/v1.0.0/assets/about-en.png)

</details>

## Полная история изменений / Full changelog

Исторические примечания сохранены; актуальные правила 1.0 описаны выше. / Historical notes are preserved; current 1.0 behavior is described above.

<details>
<summary>v0.6.0</summary>

# OpenControl Client 0.6.0

## Русский

- Интерфейс работает без прав администратора. MSI устанавливает автоматически запускаемую службу OpenControl VPN (LocalSystem) для адаптера, маршрутов и DNS. Установка и удаление требуют повышения прав.
- Отрисовка на CPU через Windows GDI: убрана зависимость от OpenGL/GPU, из-за которой запуск в ARM64 VM мог завершаться без окна. Ошибки запуска теперь показываются явно.
- Переработаны главное окно и профили: центральный VPN-переключатель, равные кнопки, эмодзи, компактные поля и сворачиваемые параметры сертификата.
- Профили сортируются по названию; удаление — кнопкой с подтверждением. QR можно показать или сохранить в PNG без дополнительного флажка.
- Вкладка «Настройки»: импорт Kerio, экспорт всего списка в Users.cfg, двусторонняя синхронизация локального CFG, включая удаления и явное разрешение конфликтов.
- Зелёный щит увеличен с сохранением красного фона. Закрытие окна оставляет клиент в трее; завершение — через «Выйти».
- Штатное удаление через Windows удаляет программу, службу и ярлыки; профили и внешние CFG сохраняются.

Три MSI: **x86 / x64 / ARM64**. Каждый содержит **RU + EN**, установщик русский. Официальный подписанный Wintun 0.14.1. EXE/MSI проекта не имеют подписи издателя.

**Предварительный выпуск:** 57 тестов, три сборки и проверка содержимого MSI пройдены. Нативное CPU-окно проверено на x64. Установка новой службы под обычным пользователем, запуск в целевой Windows 11 ARM VM на Mac и подключение к реальному firewall ещё требуют проверки. Проверки перечислены в VALIDATION.md.

Перед обновлением выберите «Выйти» в меню трея старой версии. Личные соединения и пароли не включены в исходники и пакеты.

## English

- The interface runs without administrator permission. MSI installs an automatic LocalSystem OpenControl VPN service for the adapter, routes and DNS; installation/removal require elevation.
- CPU rendering through Windows GDI removes the OpenGL/GPU dependency that could prevent startup in ARM64 VMs. Startup failures now show an explicit error.
- Redesigned connection/profile views: central VPN switch, equal-width buttons, emoji labels, compact fields and collapsible certificate options.
- Profiles sort by name; deletion is a button with confirmation. Show QR or save PNG without an extra checkbox.
- Settings tab: Kerio import, whole-list Users.cfg export and bidirectional local CFG synchronization, including deletions and explicit conflict resolution.
- Larger green shield, retained red background. Closing the window keeps the client in the tray; Exit terminates it.
- Standard Windows uninstall removes program, service and shortcuts; profiles and external CFG files are preserved.

Three MSI packages: **x86 / x64 / ARM64**, each containing **RU + EN**, with a Russian installer. Official signed Wintun 0.14.1. Project EXE/MSI are not publisher-signed.

**Preview release:** 57 tests, three builds and extracted MSI checks passed; native CPU window startup was checked on x64. Installed service operation as an ordinary user, the target Windows 11 ARM VM on Mac and a real firewall connection still require acceptance testing. See VALIDATION.md.

Choose Exit in the old version's tray menu before upgrading. Personal connections and passwords are not included in sources or packages.

</details>

<details>
<summary>v0.5.0</summary>

# OpenControl Client 0.5.0

## Русский

- Новая вкладка **«Сети»**: общие IPv4-исключения для всех профилей, как в Android. До 128 CIDR-сетей, нормализация адресов и удаление повторов. Исключения применяются при подключении и обновлениях маршрутов сервера.
- Исключённые сети и DNS-серверы внутри них используют обычное подключение вне VPN. Изменение списка доступно после отключения VPN. IPv6-исключений и выбора приложений нет.
- **«Переподключиться» в трее** завершает старую сессию и очистку маршрутов, затем подключает тот же профиль. Повторные нажатия не создают параллельных соединений; «Отключить» и «Выход» отменяют перезапуск.
- Уведомление **«Туннель „Название профиля“ подключён»** после успешного соединения. Показ зависит от настроек уведомлений Windows.
- Зелёный щит в трее немного увеличен.
- Оформление установщика заново отрисовано в четырёхкратном разрешении для улучшения чёткости логотипа и текста.

Три MSI: x86, x64, ARM64; оба языка приложения RU/EN в каждом. Установщик на русском.
Перед обновлением выберите **«Выход» в меню трея** старой версии.

45 автоматических тестов, Clippy без предупреждений, три нативные сборки и проверки MSI.
EXE/MSI не подписаны издателем; Wintun 0.14.1 имеет официальную подпись. Проверяйте SHA256SUMS.

Предварительная версия: синтетические тесты и рендер не заменяют проверку реального VPN, системных уведомлений, установки/обновления и отображения MSI на физических мониторах с разным DPI. Подробности — в VALIDATION.md.

## English

- New **Networks** tab: shared IPv4 exclusions for all profiles, matching Android. Up to 128 CIDR networks with address normalization and deduplication. Applied on connection and server route updates.
- Excluded networks and DNS servers inside them use the regular connection outside VPN. Disconnect before editing. No IPv6 exclusions or per-app routing.
- Tray **Reconnect** waits for the previous session and route cleanup, then reconnects the same profile. Repeated clicks cannot create parallel sessions; Disconnect and Exit cancel a pending restart.
- **Tunnel “Profile name” connected** notification after successful connection. Windows notification settings control visibility.
- Slightly larger green tray shield.
- Installer artwork freshly rendered at four times the previous resolution to improve logo and text clarity.

Three MSI packages: x86, x64 and ARM64; both RU/EN application languages in every package. Russian installer.
Choose **Exit in the old version's tray menu** before upgrading.

45 automated tests, warning-free Clippy, three native builds and MSI checks.
EXE/MSI have no publisher signature; Wintun 0.14.1 carries its official signature. Verify SHA256SUMS.

Preview: synthetic tests and rendering do not replace live VPN, native notifications, installation/upgrade and physical-monitor MSI DPI acceptance. See VALIDATION.md.

</details>

<details>
<summary>v0.4.0</summary>

# OpenControl Client 0.4.0

## Русский

- После подключения индикатор ожидания больше не вращается.
- Включена поддержка буфера обмена Windows: копирование, вырезание и вставка в редактируемых полях. Вставка пароля работает; скрытый пароль не копируется в буфер.
- Исправлена смена темы: фон, текст и элементы управления переключаются согласованно.
- Добавление профиля сразу сохраняется. Удаление корректно обновляет выбор и профиль по умолчанию; после удаления последнего остаётся пустая форма. Ошибка сохранения отменяет изменение.
- Щит в трее немного увеличен, метка соединения уменьшена. Значок остаётся в трее всегда, крестик окна скрывает приложение.
- Сохранены фирменный установщик, ярлыки «Пуск» и рабочего стола, HiDPI, импорт Kerio и RU/EN.

Три MSI: x86, x64, ARM64; оба языка приложения в каждом. Установщик на русском.
Перед обновлением выберите **«Выход» в меню трея** старой версии.

37 автоматических тестов, три нативные сборки и проверки MSI. Официальный подписанный Wintun 0.14.1; EXE/MSI не подписаны издателем. Проверяйте SHA256SUMS.
Предварительный выпуск: результаты и границы проверок описаны в VALIDATION.md. Чистая установка/обновление, интерактивный буфер Windows, физический ARM64 и реальное VPN-подключение требуют отдельной приёмки.

## English

- The progress indicator stops once connected.
- Enabled Windows clipboard support: copy, cut and paste in editable fields. Password paste works; hidden passwords are not exported to the clipboard.
- Fixed theme changes so backgrounds, text and controls switch together.
- Adding a profile saves immediately. Deletion updates selection and the default profile; deleting the last profile leaves an empty form. Failed saves roll back the change.
- Slightly enlarged the tray shield and reduced its status badge. The tray icon remains present; closing the window hides the application.
- Branded installer, Start menu and desktop shortcuts, HiDPI, Kerio import and RU/EN remain available.

Three MSI packages: x86, x64 and ARM64; both application languages in each. Russian installer.
Choose **Exit in the old version's tray menu** before upgrading.

37 automated tests, three native builds and MSI checks. Official signed Wintun 0.14.1 is included; EXE/MSI have no publisher signature. Verify SHA256SUMS.
Preview release: see VALIDATION.md for evidence and limitations. Clean install/upgrade, interactive Windows clipboard, physical ARM64 and live VPN acceptance remain pending.

</details>

<details>
<summary>v0.3.0</summary>

# OpenControl Client 0.3.0

## Русский

- Исправлены значки ярлыков рабочего стола и меню «Пуск»: MSI теперь содержит корректный PE-ресурс значка с расширением `.exe`.
- Исправлен значок панели задач: окно явно назначает большой значок Windows в дополнение к значку заголовка.
- Значок трея существует постоянно с запуска до выхода, в том числе без VPN. Зелёная галочка означает подключение, красный крестик — отсутствие соединения.
- Крестик окна скрывает приложение в трей без отключения VPN. Левый щелчок по значку открывает окно, «Выход» в меню трея отключает VPN и завершает клиент. Windows может поместить значок в область скрытых значков; его положение регулируется настройками панели задач.
- Главное окно стало компактнее: статус, профиль, сервер и логин, кнопка настройки и сохранение пароля доступны на экране подключения.
- Фирменные изображения установщика в стиле OpenControl Client: логотип, тёмно-зелёная панель и зелёные акценты. Ярлыки «Пуск» и рабочего стола устанавливаются по умолчанию.
- Сохранены автоматический запрос сертификата с подтверждением доверия, импорт Kerio с сохранёнными паролями, HiDPI и RU/EN.

Три MSI: x86, x64, ARM64; оба языка приложения в каждом. Установщик на русском.
Перед обновлением выберите **«Выход» в меню трея** старой версии. Если старый ярлык был
закреплён на панели задач вручную, после обновления при необходимости закрепите новый.

30 автоматических тестов, три сборки и проверки MSI. EXE/MSI не подписаны издателем;
встроен официальный подписанный Wintun 0.14.1. Проверяйте SHA256SUMS.
Предварительный выпуск: реальный корпоративный VPN, чистая установка/обновление,
физический ARM64 и интерактивная проверка панели задач/трея требуют приёмки.

## English

- Fixed desktop and Start menu shortcut icons: the MSI now embeds a valid PE icon resource with the `.exe` extension.
- Fixed the taskbar icon: the window explicitly sets the Windows large icon in addition to its title-bar icon.
- The tray icon exists from startup until Exit, even with no VPN connection. A green check means connected; a red cross means disconnected.
- Closing the window hides it to the tray without disconnecting VPN. Left-click opens it; tray Exit disconnects VPN and quits. Windows may place the icon in notification overflow; placement is controlled by taskbar settings.
- A more compact main window groups status, profile, server, username, Configure and Remember password on the connection screen.
- OpenControl Client installer artwork: original logo, dark green panel and green accents. Start menu and desktop shortcuts are installed by default.
- Automatic certificate review with explicit trust confirmation, saved-password Kerio import, HiDPI and RU/EN remain available.

Three MSI packages: x86, x64 and ARM64; both application languages in every package.
The installer is Russian. Choose **Exit in the old version’s tray menu** before upgrading.
If you manually pinned an old shortcut to the taskbar, repin the updated shortcut if needed.

30 automated tests, three native builds and MSI checks. EXE/MSI have no publisher signature;
official signed Wintun 0.14.1 is included. Verify SHA256SUMS.
Preview release: live corporate VPN, clean installation/upgrade, physical ARM64 and
interactive taskbar/tray acceptance remain pending.

</details>

<details>
<summary>v0.2.0</summary>

# OpenControl Client 0.2.0

## Русский

- При нажатии «Подключиться» сертификат автоматически запрашивается, если доверие ещё не настроено. После однократной проверки SHA-256 и подтверждения подключение продолжается автоматически. Пароль до подтверждения не передаётся.
- Изменившийся сертификат требует нового подтверждения; просроченный — отдельного согласия. Проверка TLS не отключается.
- После успешного подключения окно скрывается в трей. Зелёная галочка означает активный VPN, красный крестик — отсутствие соединения. Левый щелчок открывает окно; меню содержит открытие, отключение и выход.
- HiDPI: PerMonitorV2, масштабируемые значки состояния; проверен программный рендер RU/EN на 100/125/150/200% и изменение масштаба одного контекста.
- Ярлыки в меню «Пуск» и на рабочем столе устанавливаются по умолчанию.
- Импорт соединений Kerio, включая сохранённые D3S-пароли с последующей защитой DPAPI, сохранён. Личные соединения в пакет не включены.
- Три MSI: x86, x64, ARM64. В каждом приложении есть русский и английский; установщик на русском. Без пользовательского split tunneling.

Rust stable 1.99.1, OpenControl Protocol 0.2.0, официальный подписанный Wintun 0.14.1.
EXE/MSI не имеют подписи издателя. Проверяйте SHA256SUMS. Перед обновлением закройте клиент.
Предварительный выпуск: реальный корпоративный VPN, установка/обновление на чистой Windows,
физический ARM64 и перенос окна между физическими мониторами требуют приёмки.

## English

- Connect automatically retrieves the server certificate when trust is not configured. After a one-time SHA-256 review and trust confirmation, connection continues automatically. No password is sent before confirmation.
- Replaced certificates require a new review; expired certificates require separate consent. TLS verification remains enabled.
- Successful connections hide the window to the tray. A green check means connected; a red cross means disconnected. Left-click opens the window; the menu provides Open, Disconnect and Exit.
- HiDPI: PerMonitorV2 and scaled status icons; RU/EN headless rendering checked at 100/125/150/200%, including scale changes in one context.
- Start menu and desktop shortcuts are installed by default.
- Kerio connection import, including saved D3S passwords rewrapped with DPAPI, remains available. No personal connections are included.
- Three MSI packages: x86, x64 and ARM64. Every application includes Russian and English; the installer is Russian. No user split-tunneling controls.

Rust stable 1.99.1, OpenControl Protocol 0.2.0, official signed Wintun 0.14.1.
EXE/MSI have no publisher signature. Verify SHA256SUMS and close the client before upgrading.
Preview release: live corporate VPN, clean Windows installation/upgrade, physical ARM64 and
moving between physical mixed-DPI monitors still require acceptance.

</details>

<details>
<summary>v0.1.1</summary>

# 0.1.1 — Kerio import / Импорт Kerio

## Русский

Добавлена возможность импорта user.cfg из Kerio VPN: предложение при первом запуске,
предварительный просмотр и ручной выбор файла во вкладке «Профили». Перенос выполняется
только после подтверждения пользователя. Названия, серверы, порты, логины и сохранённые пароли D3S (с защитой DPAPI); без переноса
автозапуска и доверия сертификатам. Дубликаты пропускаются, исходный файл
не изменяется. Альтернативные серверы становятся отдельными профилями.

Windows 10/11, x86/x64/ARM64, один MSI на архитектуру, приложение RU/EN. 24 автоматических теста.
Это предварительная версия. Реальное корпоративное подключение и установка/обновление
на чистых Windows ещё требуют приёмки. EXE/MSI без подписи издателя;
официальный Wintun имеет действительную подпись WireGuard LLC.

## English

Added Kerio VPN user.cfg import: first-launch offer, review before confirmation,
and manual file selection in Profiles. Import runs only after user confirmation.
Imports names, servers, ports, usernames and saved D3S passwords protected with DPAPI, without startup settings
or certificate trust. Skips duplicates and leaves the source file unchanged.
Alternative servers become separate profiles.

Windows 10/11, x86/x64/ARM64, one MSI per architecture, RU/EN application. 24 automated tests.
Preview release: real corporate connections and clean Windows install/upgrade
still require acceptance. EXE/MSI have no publisher signature;
official Wintun binaries carry valid WireGuard LLC signatures.

</details>
