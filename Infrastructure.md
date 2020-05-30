## Networks
* 172.24.0.0/24 - WireGuard
* 10.10.10.0/24 - Tinc
* 192.168.44.0/24 - Home network

***

## Hosts
| Hostname | WireGuard | Tinc |
|:--------:|:---------:|:----:|
| mixanemca.ru | 172.24.0.1 | 10.10.10.1 |
| pi01.mixanemca.ru | | 10.10.10.11 |
| pi02.mixanemca.ru | | 10.10.10.12 |
| pi03.mixanemca.ru | | 10.10.10.13 |
| pi04.mixanemca.ru | | 10.10.10.14 |

## Services
| Name | Host | URL |
|:----:|:----:|:---:|
| Prometheus | pi04.mixanemca.ru | http://prometheus.mixanemca.ru |
| Grafana | pi04.mixanemca.ru | http://grafana.mixanemca.ru |
| Apt repo | pi04.mixanemca.ru | http://apt.mixanemca.ru |