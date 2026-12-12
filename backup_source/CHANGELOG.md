# 0.3.0-rc.2

- Исправлен запуск в HAOS при большом системном лимите tmpfs. Сохранены проверки изоляции, добавлены остановка при росте буфера и ограничение размера отдельного файла Syncthing.
- Выбор часового пояса из браузера, подсказки для готового VPN, переключение порта при выборе режима, выделение кода для ручного копирования и обновление формы после подготовки копии.
- Первое задание учитывается в расписании. Повторное создание в тот же день блокируется.
- HA собирает приложение из базового образа, закреплённого по SHA-256, и исходников этого выпуска.
- При работе с Server в режиме резервных копий HA автоматическое удаление запрещено. При достижении лимита Client остановит новые задания.
- Предварительный выпуск. Нужна проверка на рабочей паре HAOS и отдельное восстановление.

# 0.3.0-rc.1

- Native Client with administrative Ingress setup and direct TLS or embedded WireGuard.
- Encrypted resumable delivery, independent receiver readback and explicit restore acceptance.
- OpenSSL and final security-review fixes; local deletion defaults to disabled.
- Experimental release: native HAOS lifecycle and genuine restoration acceptance remain open.
- Source 0.2 upgrades require reading the migration guide and preparing new pairing.
