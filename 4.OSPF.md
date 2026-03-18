<img width="731" height="362" alt="image" src="https://github.com/user-attachments/assets/fab42216-f8fa-425b-a482-1a4cc7b65d3f" />

# HQ-RTR

Зайдем в frr, введя команду `vtysh`. Далее, переходим в `conf t`, пропишем `ip forwarding` и затем в `router ospf`. Прописываем следующие команды:

`passive-interface default`

`network 192.168.100.0/26 area 0`

`network 192.168.200.0/28 area 0`

`network 10.10.0.0/30 area 0`

`area 0 authentication`

`exit`

`interface tun1`

`no ip ospf network broadcast`

`no ip ospf passive`

`ip ospf authentication`

`ip ospf authentication-key password`

`exit`

❗❗❗ `do write` - САМОЕ ГЛАВНОЕ, ОНА СОХРАНЯЕТ КОНФИГ. БЕЗ НЕЕ БУДЕТ СБРОС ВЫШЕУПОМЯНУТЫХ КОМАНД

Выходим из frr командой exit и перезапускаем службу `systemctl restart frr`

# BR-RTR

`vtysh`

`conf t`

`ip forwarding`

`router ospf`

`passive-interface default`

`network 192.168.0.0/27 area 0`

`network 10.10.0.0/30 area 0`

`area 0 authentication`

`exit`

`interface tun1`

`no ip ospf network broadcast`

`no ip ospf passive`

`ip ospf authentication`

`ip ospf authentication-key password`

`exit`

