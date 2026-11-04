# elpay-keepalive

Раз в 10 минут обращается к `https://ai-director-platform-2.onrender.com/api/v1/health`,
чтобы API El-Pay Dashboard на бесплатном тарифе Render не засыпал: во сне
останавливается фоновый сбор данных ElPay.

Нагрузки на ElPay не добавляет — пинг идёт на сервер дашборда, а не в API ElPay.

Раз в месяц задача сама делает коммит `last-keepalive.txt`: GitHub отключает
расписание в публичных репозиториях без изменений 60 дней.

Остановить: Actions → keep-awake → «…» → Disable workflow.
