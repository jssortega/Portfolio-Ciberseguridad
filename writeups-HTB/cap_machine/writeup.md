# Cap Machine Writeup

-Autor: Jesús Ortega Castillo

## Reto

![alt text](image-5.png)

## Resolución

Comienzo haciendo un escaneo de puertos con `nmap`:

![alt text](image.png)

Observo que hay un servidor web, así que lo busco para ver que me encuentro:

![alt text](image-1.png)

Es un dashboard que monitoriza eventos de seguridad, hay un usuario con sesión iniciada por defecto, Nathan.

Voy a analizar ahora que páginas contiene el sitio web, para eso voy a usar `gobuster` con la lista de SecList `common.txt` para que me busque páginas comunes.

```
~
❯ gobuster dir -u http://10.129.153.213/ -w ~/wordlists/common.txt
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://10.129.153.213/
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /home/jortega/wordlists/common.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.6
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/data                 (Status: 302) [Size: 208] [--> http://10.129.153.213/]
/ip                   (Status: 200) [Size: 17455]
/netstat              (Status: 200) [Size: 28503]
Progress: 4752 / 4752 (100.00%)
===============================================================
Finished
===============================================================
```

Me ha encontrado 3 páginas, voy a echarles un vistazo.

- /data contiene un contador de distintos paquetes que recibe, pero lo interesante es la ruta, parece tener un identificador que indica que puede contar de distintos destinos.
- /ip muestra las interfaces de red del host
- /netstat información de la red

En data, si con la herramienta `ffuf` probamos numerosos ids para ver que encontramos, obtengo lo siguiente:

```
~
❯ ffuf -u http://10.129.153.213/data/FUZZ -w ~/wordlists/numeros.txt -c

        /'___\  /'___\           /'___\       
       /\ \__/ /\ \__/  __  __  /\ \__/       
       \ \ ,__\\ \ ,__\/\ \/\ \ \ \ ,__\      
        \ \ \_/ \ \ \_/\ \ \_\ \ \ \ \_/      
         \ \_\   \ \_\  \ \____/  \ \_\       
          \/_/    \/_/   \/___/    \/_/       

       v2.1.0-dev
________________________________________________

 :: Method           : GET
 :: URL              : http://10.129.153.213/data/FUZZ
 :: Wordlist         : FUZZ: /home/jortega/wordlists/numeros.txt
 :: Follow redirects : false
 :: Calibration      : false
 :: Timeout          : 10
 :: Threads          : 40
 :: Matcher          : Response status: 200-299,301,302,307,401,403,405,500
________________________________________________

4                       [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 51ms]
11                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 54ms]
14                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 56ms]
31                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 57ms]
9                       [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 60ms]
6                       [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 61ms]
8                       [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 62ms]
5                       [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 64ms]
20                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 64ms]
36                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 66ms]
12                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 65ms]
3                       [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 66ms]
16                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 67ms]
38                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 69ms]
29                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 69ms]
17                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 68ms]
37                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 71ms]
27                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 72ms]
39                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 71ms]
32                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 73ms]
26                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 75ms]
24                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 77ms]
35                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 76ms]
25                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 79ms]
15                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 78ms]
7                       [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 78ms]
21                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 80ms]
33                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 79ms]
22                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 81ms]
34                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 81ms]
13                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 82ms]
28                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 84ms]
10                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 83ms]
30                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 83ms]
19                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 85ms]
23                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 89ms]
18                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 88ms]
40                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
41                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
2                       [Status: 200, Size: 17144, Words: 7066, Lines: 371, Duration: 58ms]
42                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
43                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
45                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 44ms]
44                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
46                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
48                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
47                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
49                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
50                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 44ms]
51                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 45ms]
54                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
55                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 44ms]
53                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 45ms]
52                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 47ms]
57                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 44ms]
59                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 42ms]
58                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 45ms]
56                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 47ms]
62                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
1                       [Status: 200, Size: 17144, Words: 7066, Lines: 371, Duration: 79ms]
60                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 46ms]
61                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 46ms]
63                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 45ms]
67                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 42ms]
65                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 45ms]
64                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 46ms]
66                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 46ms]
69                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 45ms]
68                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 46ms]
70                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 45ms]
71                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 44ms]
72                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 45ms]
0                       [Status: 200, Size: 17147, Words: 7066, Lines: 371, Duration: 89ms]
73                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 46ms]
74                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 47ms]
75                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 45ms]
76                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 46ms]
77                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
78                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
79                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
80                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
81                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
83                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 42ms]
82                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
84                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
86                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
85                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 44ms]
87                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
88                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
89                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 42ms]
90                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 42ms]
91                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
96                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
94                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 44ms]
93                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 46ms]
95                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
92                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 47ms]
98                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
99                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 44ms]
97                      [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 43ms]
100                     [Status: 302, Size: 208, Words: 21, Lines: 4, Duration: 44ms]
:: Progress: [101/101] :: Job [1/1] :: 0 req/sec :: Duration: [0:00:00] :: Errors: 0 ::
```

Hay algunos identificadores los cuales puedo acceder, en concreto del 0 al 3.

El id 1 y 2 no contienen paquetes, pero el 0 sí:

![alt text](image-2.png)

Si lo descargo, es un pcap, que puedo analizar con wireshark:

![alt text](image-3.png)

El pcap es bastante corto, tras analizarlo brevemente se encuentran un usuario y su credencial en texto plano:

![alt text](image-4.png)

La flag se encuentra en el directorio home de ese usuario, por lo que nos conectamos a través de ssh, ya que es probable que el usuario y la contraseña sea la misma que de FTP y ya vimos cuando hice el escaneo que el servicio ssh estaba abierto:

```
~
❯ ssh nathan@10.129.153.213
The authenticity of host '10.129.153.213 (10.129.153.213)' can't be established.
ED25519 key fingerprint is SHA256:UDhIJpylePItP3qjtVVU+GnSyAZSr+mZKHzRoKcmLUI.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.129.153.213' (ED25519) to the list of known hosts.
nathan@10.129.153.213's password: 
Permission denied, please try again.
nathan@10.129.153.213's password: 
Welcome to Ubuntu 20.04.2 LTS (GNU/Linux 5.4.0-80-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Tue Dec  1 20:11:21 UTC 2026

  System load:           0.04
  Usage of /:            36.7% of 8.73GB
  Memory usage:          22%
  Swap usage:            0%
  Processes:             227
  Users logged in:       0
  IPv4 address for eth0: 10.129.153.213
  IPv6 address for eth0: dead:beef::a0de:adff:fe82:430e

  => There are 3 zombie processes.


63 updates can be applied immediately.
42 of these updates are standard security updates.
To see these additional updates run: apt list --upgradable


The list of available updates is more than a week old.
To check for new updates run: sudo apt update

Last login: Thu May 27 11:21:27 2021 from 10.10.14.7
nathan@cap:~$ ls
user.txt
nathan@cap:~$ cat user.txt 
534360a92aa38f8eef456c430bfebb49
```

