# mxnc.ru

Сокращалка ссылок.  
[Репозиторий](https://github.com/mixanemca/mxnc)  

## Составные части
* NGINX
* Golang app mxnc
* Database (MongoDB or PostgreSQL)

Для статистики лучше сразу заложить Prometheus endpoint в mxnc, Loki для логов, Grafana.
Собирать бинарники лучше через Github Actions. Ansible для всего остального.

## mxnc
- [x] создание короткий ссылки с сохранением в базе
- [x] поиск по существующей короткой ссылке
- [x] подсчет количества посещений
- [ ] лог запросов (http referer, IP, time, browser...)
- [ ] статистика запросов по короткой ссылке если в конец URL добавить "+"
- [ ] oAuth2 через Google, Github, Apple...
- [ ] красивые сслыки, на пример mxnc.ru/nicelink
- [ ] QR Codes
- [ ] графики открытия ссылок (смотреть время посещения и количество)