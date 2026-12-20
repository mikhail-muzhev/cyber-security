[🏠 Главная](../README.md) › [🧱 Защита](README.md) › [💻 Защищённые ОС](secure-os.md) › Windows

# 🪟 Защищённые варианты Windows

**Содержание** · [Какие варианты существуют](#какие-варианты-существуют) · [Основные механизмы защиты](#основные-механизмы-защиты) · [Наиболее интересные подходы](#наиболее-интересные-подходы) · [Сравнение подходов](#сравнение-подходов) · [Источники](#источники)

Microsoft предлагает несколько способов усилить безопасность Windows. Часть возможностей встроена в обычную Windows 11, для других требуется подходящее оборудование, редакция ОС или настройка администратора.

## Какие варианты существуют

| Вариант | Куда устанавливается | Что даёт для ИБ |
|---|---|---|
| **Windows 11 в S mode** | Совместимые ПК с Windows 11 Home | Пользователь устанавливает приложения из Microsoft Store. Выход из режима снимает это ограничение. |
| **Secured-core PC** | Совместимые ноутбуки и ПК | Комплекс аппаратной, программной и микропрограммной защиты от атак на загрузку, ядро и память. |
| **Windows 11 Pro / Enterprise с политиками безопасности** | Рабочие компьютеры | Управление запуском программ, настройками безопасности и изоляцией. Enterprise предоставляет дополнительные корпоративные возможности. |
| **Windows 11 Enterprise LTSC** | Специализированные рабочие устройства | Длительное обслуживание с сохранением функциональной версии. Механизмы ИБ зависят от версии и конфигурации. |
| **Windows IoT Enterprise** | Терминалы, киоски, промышленное оборудование | Ограничение функций устройства, фильтрация записи на диск, специальное окружение для отдельных приложений. |
| **Windows Server Core / Secured-core server** | Серверы | Server Core сокращает набор установленных компонентов, Secured-core server дополнительно защищает загрузку, прошивку и ядро на совместимом оборудовании. |

Источники — [S mode](https://support.microsoft.com/en-us/windows/experience/platform-variants/windows-10-and-windows-11-in-s-mode-faq), [Secured-core PC](https://learn.microsoft.com/en-us/windows/security/hardware-security/secured-core-pc), [LTSC](https://learn.microsoft.com/windows/whats-new/ltsc/overview), [IoT Enterprise](https://learn.microsoft.com/en-us/windows/iot/iot-enterprise/commercialization/iot-ent-device-lockdown-features), [Server Core](https://learn.microsoft.com/en-us/windows-server/administration/server-core/what-is-server-core), [Secured-core server](https://learn.microsoft.com/en-us/windows-server/security/secured-core-server).

## Основные механизмы защиты

| Механизм | Что защищает | Когда работает |
|---|---|---|
| **Secure Boot и TPM 2.0** | Помогают проверять доверенность загрузки и защищать ключи шифрования. | Зависит от совместимости и настроек оборудования. |
| **BitLocker** | Шифрует диски, защищая данные при физическом доступе. | На подходящих устройствах базовое шифрование может включаться автоматически. Полное управление BitLocker доступно в соответствующих редакциях. |
| **VBS** (Virtualization-based security) | Создаёт изолированную с помощью виртуализации область для критических функций безопасности. | Зависит от устройства и конфигурации. |
| **HVCI** (Memory integrity) | Проверяет допустимость кода ядра с помощью VBS. | Включается по умолчанию на соответствующих требованиям устройствах с чистой установкой Windows 11. |
| **Credential Guard** | Изолирует часть секретов аутентификации, затрудняя их кражу из памяти. | На подходящих устройствах Windows 11 начиная с 22H2 действует автоматически при соблюдении условий Microsoft. |
| **App Control for Business** | Позволяет установить список доверенных приложений и драйверов, ограничивая запуск остальных. | Нужна политика безопасности. |
| **Windows Sandbox** | Запускает приложение в отдельной временной виртуализированной среде. | Нужно включить компонент в поддерживаемой редакции Windows. Сеть и обмен данными с основной ОС можно настраивать. |

Документация — [BitLocker](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/), [HVCI](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/oem-hvci-enablement), [Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/), [App Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/appcontrol-and-applocker-overview), [Windows Sandbox](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-overview).

## Наиболее интересные подходы

### Secured-core PC

Microsoft объединяет в одном устройстве TPM, проверку загрузки, защиту ядра с помощью виртуализации и защиту от прямого доступа внешних устройств к памяти. Например, вредоносный драйвер может получить привилегии обычного ядра, но защищённая область VBS затрудняет извлечение хранящихся там секретов.

Secured-core PC — требования к оборудованию и конфигурации Windows. Возможности конкретной машины необходимо проверять по её характеристикам. [Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/hardware-security/secured-core-pc).

### Windows с ограниченным запуском программ

App Control for Business позволяет задать правила, по которым запускаются приложения и драйверы. Например, компания разрешает офисные приложения и подписанные программы из определённого списка. Запуск загруженного сотрудником вредоносного файла блокируется, если правила его запрещают.

Такой контроль зависит от содержания политики. Разрешённые приложения тоже могут содержать уязвимости. [Документация App Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/appcontrol-and-applocker-overview).

### Windows IoT Enterprise для специализированных устройств

Её возможности ограничения функций включают Assigned Access (ограниченное пользовательское окружение), Shell Launcher (замена обычной оболочки на специализированное приложение) и Unified Write Filter (перенаправление записей в отдельный слой).

Например, терминал оплаты может запускать только свою программу и сбрасывать часть изменений после перезагрузки. При этом критические данные и обновления должны сохраняться и управляться отдельным предусмотренным способом. [Документация IoT Enterprise](https://learn.microsoft.com/en-us/windows/iot/iot-enterprise/commercialization/iot-ent-device-lockdown-features).

## Сравнение подходов

| ОС / конфигурация | Основной подход |
|---|---|
| Windows 11 Secured-core | Защита доверенной загрузки, ядра и критических данных с помощью оборудования и виртуализации |
| Windows IoT Enterprise | Ограничение функций специализированного устройства |
| [GrapheneOS](grapheneos.md) | Усиление защиты смартфона, памяти и приложений |
| [KasperskyOS](kasperskyos.md) | Изоляция компонентов и проверка межпроцессных сообщений |

Для корпоративной Windows Microsoft также публикует наборы рекомендуемых настроек (Security Baselines). Они позволяют привести конфигурацию к известному набору требований, но требуют применения и проверки с учётом роли устройства. [Security Baselines](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-security-baselines).

## Источники

- [Secured-core PC](https://learn.microsoft.com/en-us/windows/security/hardware-security/secured-core-pc), [Windows Security Baselines](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-security-baselines).
- [Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/), [App Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/appcontrol-and-applocker-overview), [Windows Sandbox](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-overview).
- [Windows IoT Enterprise](https://learn.microsoft.com/en-us/windows/iot/iot-enterprise/commercialization/iot-ent-device-lockdown-features), [Enterprise LTSC](https://learn.microsoft.com/windows/whats-new/ltsc/overview).

[← KasperskyOS](kasperskyos.md) · [🧱 Все разборы ОС](README.md#подробные-разборы) · [Kali Linux →](kali-linux.md)
