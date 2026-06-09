## Sprawozdanie - Laboratorium nr 12

### Autor: Mateusz Ł. 101619

---

## 1. Przygotowane pliki

### Struktura katalogów
```
lab12/
├── html/
│   └── index.html
└── logs/
    ├── web1/
    ├── web2/
    └── web3/
```

---


```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
  </head>
  <body>
    <h1>Lab12</h1>
    101619 Mateusz Ł.
  </body>
</html>
```

---

## 2. Tworzenie sieci bridge `lab12net`

```fish
docker network create --driver bridge lab12net
```
```
093dad5e4fa77aac1e5d2ce0d765093db2b9cde4221ce218cb4606352e96c37e
```

```fish
docker network ls
```
```
NETWORK ID     NAME       DRIVER    SCOPE
07c69d56c03c   bridge     bridge    local
4ecc32e2f737   host       host      local
093dad5e4fa7   lab12net   bridge    local
e0817277de37   none       null      local
```

---

## 3. Uruchomienie Kontenerów

Kontenery `web1` `web2` `web3`
- działają na portach `666` `667` `668`
- współdzielony wolumen HTML w trybie read-only
- dedykowany wolumen dla logów

```fish
for i in 1 2 3
    docker run -d \
        --name web$i \
        --network lab12net \
        -p (math 665 + $i):80 \
        --mount type=bind,source=(pwd)/html,target=/usr/share/nginx/html,readonly \
        --mount type=bind,source=(pwd)/logs/web$i,target=/var/log/nginx \
        nginx:latest
end
```

```
9c440afb13621e2292f6f7a0f4fc8274d00fd3820d8309e649af8dd49c3a1fb5
7d68f2d5d85010515cf0fc7bc28cddde0a4b4132b765af18c163fe29f598af81
0ce667a15bf3be702e32f593bfdcfd21340c15ee080c389ba13bf4aa05caa065
```

---

## 4. Weryfikacja statusu kontenerów

```fish
docker ps
```

```
$> docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS                                   NAMES
da6bbf686e0b   nginx:latest   "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes   0.0.0.0:668->80/tcp, [::]:668->80/tcp   web3
fa383af33686   nginx:latest   "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes   0.0.0.0:667->80/tcp, [::]:667->80/tcp   web2
057caa9805c5   nginx:latest   "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes   0.0.0.0:666->80/tcp, [::]:666->80/tcp   web1
```

---

## 5. Weryfikacja konfiguracji sieci `lab12net`

```fish
docker network inspect lab12net
```

```json
[
    {
        "Name": "lab12net",
        "Id": "093dad5e4fa77aac1e5d2ce0d765093db2b9cde4221ce218cb4606352e96c37e",
        "Created": "2026-06-08T21:11:14.425111205+02:00",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv4": true,
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": {},
            "Config": [
                {
                    "Subnet": "172.18.0.0/16",
                    "Gateway": "172.18.0.1"
                }
            ]
        },
        "Containers": {
            "0ce667a...": {
                "Name": "web3",
                "IPv4Address": "172.18.0.4/16"
            },
            "7d68f2d...": {
                "Name": "web2",
                "IPv4Address": "172.18.0.3/16"
            },
            "9c440af...": {
                "Name": "web1",
                "IPv4Address": "172.18.0.2/16"
            }
        }
    }
]
```

---

## 6. Weryfikacja działania serwerów http

```fish
curl http://localhost:666
curl http://localhost:667
curl http://localhost:668
```

```html
curl http://localhost:666
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
  </head>
  <body>
    <h1>Lab12</h1>
    101619 Mateusz Ł.
  </body>
</html>
```


---

## 7. Weryfikacja trybu read-only (wolumen http)


```fish
docker exec web1 touch /usr/share/nginx/html/test.txt
docker exec web2 touch /usr/share/nginx/html/test.txt
docker exec web3 touch /usr/share/nginx/html/test.txt
```

```
touch: cannot touch '/usr/share/nginx/html/test.txt': Read-only file system
touch: cannot touch '/usr/share/nginx/html/test.txt': Read-only file system
touch: cannot touch '/usr/share/nginx/html/test.txt': Read-only file system
```

---

## 8. Weryfikacja konfiguracji wolumenów

```fish
docker inspect web1 | jq '.[0].Mounts'
```

```json
[
  {
    "Type": "bind",
    "Source": "/home/mati/lab12/html",
    "Destination": "/usr/share/nginx/html",
    "Mode": "",
    "RW": false,
    "Propagation": "rprivate"
  },
  {
    "Type": "bind",
    "Source": "/home/mati/lab12/logs/web1",
    "Destination": "/var/log/nginx",
    "Mode": "",
    "RW": true,
    "Propagation": "rprivate"
  }
]
```

ścieżka w kontenerze:
```/usr/share/nginx/html```
<br>na hoście:
```/home/mati/lab12/html```

tryb dostępu ```RW:false``` - tylko odczyt


ścieżka w kontenerze:
```/var/log/nginx```
<br>na hoście:
```/home/mati/lab12/logs/web1```

tryb dostępu ```RW:true``` - zapis/odczyt


---

## 9. Weryfikacja logów

```fish
ls -la (pwd)/logs/web1
ls -la (pwd)/logs/web2
ls -la (pwd)/logs/web3
```

```
razem 20
drwxrwxr-x 2 mati mati 4096 06-08 21:21 .
drwxrwxr-x 5 mati mati 4096 06-08 21:10 ..
-rw-r--r-- 1 root root  331 06-08 21:27 access.log
-rw-r--r-- 1 root root 8158 06-08 21:27 error.log

razem 24
drwxrwxr-x 2 mati mati 4096 06-08 21:21 .
drwxrwxr-x 5 mati mati 4096 06-08 21:10 ..
-rw-r--r-- 1 root root  331 06-08 21:27 access.log
-rw-r--r-- 1 root root 8483 06-08 21:27 error.log

razem 24
drwxrwxr-x 2 mati mati 4096 06-08 21:21 .
drwxrwxr-x 5 mati mati 4096 06-08 21:10 ..
-rw-r--r-- 1 root root  331 06-08 21:27 access.log
-rw-r--r-- 1 root root 8290 06-08 21:27 error.log
```


