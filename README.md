# 📚 Kompendium Wiedzy: Wprowadzenie do Teleinformatyki

## 📋 Spis Treści

1. [Podstawy Internetu i Sieci](#1-podstawy-internetu-i-sieci)
2. [Modele Warstwowe](#2-modele-warstwowe)
3. [Warstwa Aplikacji](#3-warstwa-aplikacji)
4. [Warstwa Transportowa](#4-warstwa-transportowa)
5. [Warstwa Sieciowa](#5-warstwa-sieciowa)
6. [Warstwa Łącza Danych](#6-warstwa-łącza-danych)
7. [Komunikacja Bezprzewodowa](#7-komunikacja-bezprzewodowa)
8. [Sieci Centrów Danych](#8-sieci-centrów-danych)
9. [Zagadnienia Egzaminacyjne](#9-zagadnienia-egzaminacyjne)

---

# 1. Podstawy Internetu i Sieci

## 1.1 Czym jest Internet?

Internet to **„sieć sieci"** - globalny system połączonych sieci komputerowych używający protokołu TCP/IP.

### Praktyczne spojrzenie na Internet:
- **Miliardy podłączonych urządzeń** (hosty = systemy końcowe)
- **Łącza komunikacyjne**: światłowody, miedź, radio, satelita
- **Przełączniki**: routery i switche przekazujące pakiety/ramki
- **Sieci**: zbiory urządzeń zarządzane przez organizacje (ISP)

### Kluczowe elementy:
| Element | Opis |
|---------|------|
| **Host** | Urządzenie końcowe (komputer, telefon, IoT) |
| **Router** | Urządzenie przekazujące pakiety między sieciami |
| **Switch** | Urządzenie przekazujące ramki w sieci lokalnej |
| **ISP** | Dostawca usług internetowych |

## 1.2 Protokoły

> **Definicja**: Protokół określa **format**, **kolejność** wysyłanych i odbieranych komunikatów oraz **działania** podejmowane podczas transmisji i odbioru.

### Przykłady protokołów:
- **HTTP** - protokół WWW
- **TCP/IP** - podstawowe protokoły Internetu
- **SMTP** - poczta elektroniczna
- **DNS** - system nazw domenowych
- **WiFi (802.11)** - sieci bezprzewodowe

### Standardy:
- **RFC** (Request for Comments) - dokumenty definiujące standardy
- **IETF** (Internet Engineering Task Force) - organizacja tworząca standardy

## 1.3 Krawędź Sieci

### Systemy końcowe (hosty):
- **Klienci** - urządzenia żądające usług
- **Serwery** - urządzenia świadczące usługi (często w centrach danych)

### Sieci dostępowe:

#### 1. Dostęp kablowy (HFC - Hybrid Fiber Coax)
- Asymetryczna transmisja: do 1,2 Gb/s w dół, 30-100 Mb/s w górę
- FDM - multipleksowanie z podziałem częstotliwości

#### 2. DSL (Digital Subscriber Line)
- Wykorzystuje istniejącą linię telefoniczną
- 24-52 Mb/s w dół, 3,5-16 Mb/s w górę
- Dedykowane połączenie do centrali

#### 3. Sieci domowe
- Router/modem łączący z ISP
- WiFi (54-450+ Mb/s) i Ethernet (1 Gb/s)

#### 4. Sieci przedsiębiorstw
- Ethernet: 100 Mb/s - 10 Gb/s
- WiFi: punkty dostępowe
- Połączenie z ISP przez dedykowane łącze

#### 5. Sieci komórkowe
- 4G/5G: dziesiątki-setki Mb/s
- Zasięg ~10 km od stacji bazowej

## 1.4 Nośniki Fizyczne

### Przewodowe:

| Typ | Charakterystyka | Prędkość |
|-----|-----------------|----------|
| **Skrętka (TP)** | Dwa izolowane przewody miedziane | Cat5: 1 Gb/s, Cat6: 10 Gb/s |
| **Kabel koncentryczny** | Dwukierunkowy, szerokopasmowy | ~100 Mb/s na kanał |
| **Światłowód** | Impulsy świetlne, niski błąd | 10-100 Gb/s |

### Bezprzewodowe:

| Typ | Zasięg | Prędkość |
|-----|--------|----------|
| **WiFi** | ~100 m | 10-100+ Mb/s |
| **Komórkowe 4G/5G** | ~10 km | 100+ Mb/s |
| **Bluetooth** | ~10 m | kilka Mb/s |
| **Satelita** | globalny | <100 Mb/s |

## 1.5 Szkielet Sieci

### Przełączanie pakietów vs kanałów:

```
┌──────────────────────────────────────────────────────────────┐
│         PRZEŁĄCZANIE PAKIETÓW    vs    PRZEŁĄCZANIE KANAŁÓW  │
├──────────────────────────────────────────────────────────────┤
│ • Dane dzielone na pakiety        • Dedykowany kanał         │
│ • Współdzielenie zasobów          • Zarezerwowane zasoby     │
│ • Brak gwarancji opóźnienia       • Gwarantowana przepust.   │
│ • Prostsze, elastyczne            • Tradycyjna telefonia     │
│ • Możliwe przeciążenie            • Brak współdzielenia      │
└──────────────────────────────────────────────────────────────┘
```

### Multipleksowanie:
- **FDM** (Frequency Division Multiplexing) - podział pasma częstotliwości
- **TDM** (Time Division Multiplexing) - podział czasu na szczeliny

### Funkcje szkieletu:
1. **Przekazywanie (Forwarding)** - lokalne przenoszenie pakietu z wejścia na wyjście
2. **Routing** - globalne określanie ścieżki od źródła do celu

## 1.6 Struktura Internetu

```
                    ┌─────────────────┐
                    │   Tier-1 ISP    │ ←── Globalni dostawcy
                    │ (np. AT&T, NTT) │     (peering/IXP)
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
     ┌────────▼────────┐ ┌───▼───┐ ┌────────▼────────┐
     │ Regionalny ISP  │ │  IXP  │ │ Sieć dostawcy   │
     │                 │ │       │ │ treści (Google) │
     └────────┬────────┘ └───────┘ └─────────────────┘
              │
     ┌────────▼────────┐
     │  Lokalny ISP    │
     │ (dostęp domowy) │
     └────────┬────────┘
              │
     ┌────────▼────────┐
     │  Użytkownik     │
     │  końcowy        │
     └─────────────────┘
```

## 1.7 Opóźnienia i Wydajność

### Cztery źródła opóźnienia pakietu:

```
d_nodal = d_proc + d_queue + d_trans + d_prop
```

| Typ | Symbol | Opis | Typowa wartość |
|-----|--------|------|----------------|
| **Przetwarzanie** | d_proc | Sprawdzenie błędów, określenie wyjścia | < µs |
| **Kolejkowanie** | d_queue | Oczekiwanie na transmisję | zmienna |
| **Transmisja** | d_trans | L/R (długość pakietu / szybkość łącza) | µs - ms |
| **Propagacja** | d_prop | d/s (odległość / prędkość sygnału) | µs - ms |

### Intensywność ruchu:
```
La/R  gdzie: L = długość pakietu, a = średnia częstość przybyć, R = przepustowość

La/R → 0  : małe opóźnienie
La/R → 1  : duże opóźnienie
La/R > 1  : nieskończone opóźnienie (przeciążenie)
```

### Przepustowość (Throughput):
- **Wąskie gardło** - najwolniejsze łącze na ścieżce
- Przepustowość end-to-end = min(R1, R2, ..., Rn)

---

# 2. Modele Warstwowe

## 2.1 Model ISO/OSI (7 warstw)

```
┌─────────────────────────────────────────────────────────────┐
│  7. APLIKACJA     │ Interfejs użytkownika, HTTP, FTP, SMTP │
├───────────────────┼─────────────────────────────────────────┤
│  6. PREZENTACJA   │ Szyfrowanie, kompresja, konwersja      │
├───────────────────┼─────────────────────────────────────────┤
│  5. SESJA         │ Zarządzanie połączeniami               │
├───────────────────┼─────────────────────────────────────────┤
│  4. TRANSPORT     │ Segmentacja, kontrola przepływu (TCP)  │
├───────────────────┼─────────────────────────────────────────┤
│  3. SIEĆ          │ Routing, adresacja IP                  │
├───────────────────┼─────────────────────────────────────────┤
│  2. ŁĄCZE DANYCH  │ Ramki, adresacja MAC, Ethernet         │
├───────────────────┼─────────────────────────────────────────┤
│  1. FIZYCZNA      │ Bity, sygnały elektryczne/optyczne     │
└─────────────────────────────────────────────────────────────┘
```

## 2.2 Model TCP/IP (4 warstwy)

```
┌─────────────────────────────────────────────────────────────┐
│  APLIKACJA        │ HTTP, SMTP, DNS, FTP, SSH              │
├───────────────────┼─────────────────────────────────────────┤
│  TRANSPORT        │ TCP, UDP                               │
├───────────────────┼─────────────────────────────────────────┤
│  SIEĆ (INTERNET)  │ IP, ICMP, protokoły routingu           │
├───────────────────┼─────────────────────────────────────────┤
│  DOSTĘP DO SIECI  │ Ethernet, WiFi, PPP                    │
└─────────────────────────────────────────────────────────────┘
```

## 2.3 Enkapsulacja

```
Warstwa aplikacji:     [  Wiadomość  M  ]
                              ↓
Warstwa transportu:    [ Ht |    M     ]  ← Segment
                              ↓
Warstwa sieci:         [ Hn | Ht |  M  ]  ← Pakiet/Datagram
                              ↓
Warstwa łącza:       [ Hl | Hn | Ht | M | CRC ]  ← Ramka
```

---

# 3. Warstwa Aplikacji

## 3.1 Paradygmaty Architektury

### Klient-Serwer:
- **Serwer**: zawsze aktywny, stały adres IP
- **Klient**: inicjuje komunikację, może mieć dynamiczny IP
- Przykłady: HTTP, IMAP, FTP

### Peer-to-Peer (P2P):
- Brak stałego serwera
- Węzły są zarówno klientami jak i serwerami
- Samoistna skalowalność
- Przykład: BitTorrent

## 3.2 Gniazda (Sockets)

> Gniazdo to **interfejs** między warstwą aplikacji a transportu.

```
┌─────────────┐                    ┌─────────────┐
│  Aplikacja  │                    │  Aplikacja  │
│     ↓       │                    │     ↑       │
│  [Gniazdo]  │ ←────Internet────→ │  [Gniazdo]  │
│     ↓       │                    │     ↑       │
│  Transport  │                    │  Transport  │
└─────────────┘                    └─────────────┘
```

### Identyfikacja procesu:
- **Adres IP** (32 bity) - identyfikuje hosta
- **Numer portu** (16 bitów) - identyfikuje proces

### Popularne porty:
| Port | Usługa |
|------|--------|
| 20/21 | FTP |
| 22 | SSH |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |

## 3.3 Poczta Elektroniczna

### Komponenty:
1. **Agent użytkownika** (UA) - klient poczty
2. **Serwer pocztowy** - przechowuje skrzynki
3. **SMTP** - protokół przesyłania

### SMTP (Simple Mail Transfer Protocol)
- Port: **25**
- Używa TCP
- Trzy fazy: uzgadnianie → transfer → zamknięcie

```
Przykładowa sesja SMTP:
─────────────────────────────────────────────
S: 220 serwer.pl
C: HELO klient.pl
S: 250 Hello klient.pl
C: MAIL FROM: <jan@klient.pl>
S: 250 OK
C: RCPT TO: <anna@serwer.pl>
S: 250 OK
C: DATA
S: 354 Start mail input
C: Treść wiadomości...
C: .
S: 250 OK
C: QUIT
S: 221 Bye
```

### IMAP (Internet Mail Access Protocol)
- Pobieranie wiadomości z serwera
- Możliwość tworzenia folderów na serwerze
- Wiadomości pozostają na serwerze

## 3.4 DNS (Domain Name System)

### Funkcje DNS:
1. **Tłumaczenie nazw** na adresy IP
2. **Aliasowanie hostów** (nazwy kanoniczne)
3. **Aliasowanie serwerów pocztowych**
4. **Rozkładanie obciążenia**

### Hierarchia DNS:

```
                    ┌──────────────────┐
                    │   Serwery Root   │ ← 13 logicznych serwerów
                    │   (a-m.root-*)   │
                    └────────┬─────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
   ┌────▼────┐         ┌─────▼─────┐        ┌─────▼─────┐
   │  .com   │         │   .org    │        │   .pl     │
   │  TLD    │         │   TLD     │        │   TLD     │
   └────┬────┘         └───────────┘        └───────────┘
        │
   ┌────▼────────────┐
   │ google.com      │
   │ Autorytatywny   │
   └─────────────────┘
```

### Typy rekordów DNS:

| Typ | Nazwa | Wartość |
|-----|-------|---------|
| **A** | nazwa hosta | adres IPv4 |
| **AAAA** | nazwa hosta | adres IPv6 |
| **NS** | domena | serwer DNS |
| **CNAME** | alias | nazwa kanoniczna |
| **MX** | domena | serwer poczty |

### Rozwiązywanie nazw:

**Iteracyjne**: serwer DNS zwraca odsyłacz do następnego serwera

**Rekurencyjne**: serwer DNS sam kontaktuje się dalej

### Buforowanie DNS:
- Przyspiesza odpowiedzi
- Wpisy wygasają po TTL (Time To Live)
- Może powodować problemy przy zmianach

---

# 4. Warstwa Transportowa

## 4.1 Usługi Transportowe

### Porównanie TCP vs UDP:

| Cecha | TCP | UDP |
|-------|-----|-----|
| **Połączenie** | Tak (3-way handshake) | Nie |
| **Niezawodność** | Tak (potwierdzenia) | Nie |
| **Kolejność** | Zachowana | Nie gwarantowana |
| **Kontrola przepływu** | Tak | Nie |
| **Kontrola przeciążenia** | Tak | Nie |
| **Nagłówek** | 20+ bajtów | 8 bajtów |

## 4.2 Multipleksowanie i Demultipleksowanie

```
┌─────────────────────────────────────────────────┐
│                    HOST                         │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐         │
│  │ Proces1 │  │ Proces2 │  │ Proces3 │         │
│  │ Port:80 │  │Port:443 │  │Port:8080│         │
│  └────┬────┘  └────┬────┘  └────┬────┘         │
│       └────────────┼────────────┘               │
│                    │                            │
│           ┌────────▼────────┐                   │
│           │ Warstwa transp. │ ← Demultipleksuje │
│           │ (TCP/UDP)       │   na podstawie    │
│           └────────┬────────┘   numeru portu    │
│                    │                            │
└────────────────────┼────────────────────────────┘
```

### Demultipleksowanie UDP:
- Na podstawie **portu docelowego**
- Pakiety z różnych źródeł do tego samego portu → to samo gniazdo

### Demultipleksowanie TCP:
- Na podstawie **4-krotki**: (IP źr., port źr., IP docel., port docel.)
- Każde połączenie → osobne gniazdo

## 4.3 UDP (User Datagram Protocol)

### Charakterystyka:
- Bezpołączeniowy
- Bez gwarancji dostarczenia
- Brak kontroli przepływu/przeciążenia
- Minimalny narzut

### Format segmentu UDP:

```
 0      15 16     31
┌────────┬─────────┐
│Port źr.│Port doc.│  ← 32 bity
├────────┼─────────┤
│Długość │Suma ktr.│
├────────┴─────────┤
│                  │
│   Dane (payload) │
│                  │
└──────────────────┘
```

### Suma kontrolna:
- Wykrywa błędy transmisji
- Obliczana jako dopełnienie jedynkowe sumy

### Zastosowania UDP:
- DNS
- Streaming wideo/audio
- Gry online
- SNMP
- HTTP/3 (QUIC)

## 4.4 TCP (Transmission Control Protocol)

### Charakterystyka:
- Zorientowany połączeniowo
- Niezawodny transfer (potwierdzenia, retransmisje)
- Kontrola przepływu i przeciążenia
- Dane w kolejności

### Format segmentu TCP:

```
 0                   15 16                  31
┌─────────────────────┬─────────────────────┐
│    Port źródłowy    │   Port docelowy     │
├─────────────────────┴─────────────────────┤
│              Numer sekwencyjny            │
├───────────────────────────────────────────┤
│              Numer potwierdzenia          │
├────┬──────┬─┬─┬─┬─┬─┬─┬─────────────────┤
│Dł. │Rezer.│U│A│P│R│S│F│      Okno       │
│nag.│      │R│C│S│S│Y│I│                 │
│    │      │G│K│H│T│N│N│                 │
├────┴──────┴─┴─┴─┴─┴─┴─┼─────────────────┤
│   Suma kontrolna      │  Wskaźnik pilny │
├───────────────────────┴─────────────────┤
│             Opcje (opcjonalne)          │
├─────────────────────────────────────────┤
│                 DANE                    │
└─────────────────────────────────────────┘
```

### Flagi TCP:
| Flaga | Znaczenie |
|-------|-----------|
| **SYN** | Synchronizacja (rozpoczęcie połączenia) |
| **ACK** | Potwierdzenie |
| **FIN** | Zakończenie połączenia |
| **RST** | Reset połączenia |
| **PSH** | Push - natychmiastowe przekazanie |
| **URG** | Dane pilne |

### Nawiązywanie połączenia (3-way handshake):

```
Klient                          Serwer
   │                               │
   │──── SYN seq=x ──────────────→│
   │                               │
   │←─── SYN-ACK seq=y, ack=x+1 ──│
   │                               │
   │──── ACK seq=x+1, ack=y+1 ───→│
   │                               │
   │     [Połączenie ustanowione]  │
```

### Zamykanie połączenia (4-way handshake):

```
Klient                          Serwer
   │                               │
   │──── FIN ─────────────────────→│
   │←─── ACK ─────────────────────│
   │                               │
   │←─── FIN ─────────────────────│
   │──── ACK ─────────────────────→│
   │                               │
```

### Kontrola przepływu:
- **Okno przesuwne** (sliding window)
- Odbiornik ogłasza rozmiar bufora (rwnd)
- Nadawca nie może wysłać więcej niż rwnd niepotwierdz. danych

### Kontrola przeciążenia:
- **Slow start**: podwajanie okna przy każdym ACK
- **Congestion avoidance**: liniowy wzrost po przekroczeniu progu
- **Fast retransmit**: retransmisja po 3 duplikatach ACK

## 4.5 TLS (Transport Layer Security)

- Szyfrowanie połączeń TCP
- Uwierzytelnianie
- Integralność danych
- Implementowany w warstwie aplikacji (nad TCP)

---

# 5. Warstwa Sieciowa

## 5.1 Podstawowe koncepcje

### Płaszczyzna danych:
- Funkcje lokalne na routerze
- Przekazywanie pakietów z wejścia na wyjście

### Płaszczyzna sterowania:
- Logika obejmująca całą sieć
- Określanie tras routing

## 5.2 Protokół IP

### Format datagramu IPv4:

```
 0       4       8      16      19          31
┌───────┬───────┬───────┬───────────────────┐
│ Wersja│IHL    │  ToS  │   Całkowita dług. │
├───────┴───────┼───────┼───────────────────┤
│ Identyfikator │Flagi  │Fragment offset    │
├───────────────┼───────┼───────────────────┤
│     TTL       │Protokół│  Suma kontrolna  │
├───────────────┴───────┴───────────────────┤
│              Adres źródłowy (32 bity)     │
├───────────────────────────────────────────┤
│              Adres docelowy (32 bity)     │
├───────────────────────────────────────────┤
│              Opcje (opcjonalne)           │
├───────────────────────────────────────────┤
│                   DANE                    │
└───────────────────────────────────────────┘
```

### Kluczowe pola:
| Pole | Rozmiar | Opis |
|------|---------|------|
| **Wersja** | 4 bity | IPv4 = 4, IPv6 = 6 |
| **TTL** | 8 bitów | Maksymalna liczba przeskoków |
| **Protokół** | 8 bitów | TCP=6, UDP=17, ICMP=1 |
| **Adres źr./docel.** | 32 bity | Adresy IP |

## 5.3 Adresowanie IP

### Format adresu IPv4:
```
32 bity = 4 oktety
Przykład: 192.168.1.1 = 11000000.10101000.00000001.00000001
```

### Podsieci i CIDR:

```
Adres:     192.168.1.0/24
                    └── 24 bity sieci, 8 bitów hosta

Maska:     255.255.255.0  lub  /24
           11111111.11111111.11111111.00000000
```

### Klasy adresów (historyczne):
| Klasa | Zakres | Maska domyślna |
|-------|--------|----------------|
| A | 0-127.x.x.x | /8 |
| B | 128-191.x.x.x | /16 |
| C | 192-223.x.x.x | /24 |

### Adresy specjalne:
| Adres | Znaczenie |
|-------|-----------|
| 127.0.0.1 | Localhost (loopback) |
| 0.0.0.0 | Adres nieokreślony |
| 255.255.255.255 | Broadcast |
| 10.0.0.0/8 | Adresy prywatne |
| 172.16.0.0/12 | Adresy prywatne |
| 192.168.0.0/16 | Adresy prywatne |

## 5.4 DHCP (Dynamic Host Configuration Protocol)

### Proces uzyskiwania adresu:

```
Klient                          Serwer DHCP
   │                               │
   │── DHCP DISCOVER (broadcast) ─→│
   │                               │
   │←─ DHCP OFFER (proponowany IP)─│
   │                               │
   │── DHCP REQUEST (akceptacja) ─→│
   │                               │
   │←─ DHCP ACK (potwierdzenie) ──│
   │                               │
```

### DHCP dostarcza:
- Adres IP
- Maskę podsieci
- Adres bramy domyślnej
- Adres serwera DNS

## 5.5 NAT (Network Address Translation)

### Koncepcja:

```
Sieć lokalna                    Internet
(adresy prywatne)               (adresy publiczne)
                    
10.0.0.1 ─┐                    
10.0.0.2 ─┼── [Router NAT] ────── 203.0.113.1
10.0.0.3 ─┘    138.76.29.7         │
                    │              │
              Tabela NAT:          ▼
    Wewnętrzny    │    Zewnętrzny
    10.0.0.1:3345 │ 138.76.29.7:5001
    10.0.0.2:4567 │ 138.76.29.7:5002
```

### Zalety NAT:
- Jeden publiczny adres IP dla wielu urządzeń
- Ukrywa wewnętrzną strukturę sieci
- Możliwość zmiany ISP bez rekonfiguracji

### Wady NAT:
- Narusza zasadę end-to-end
- Problemy z niektórymi protokołami
- Trudności z połączeniami przychodzącymi

## 5.6 IPv6

### Motywacja:
- Brak adresów IPv4 (4,3 miliarda)
- Szybsze przetwarzanie (stały nagłówek 40 bajtów)

### Format adresu IPv6:
```
128 bitów = 8 grup po 16 bitów (zapis hex)
Przykład: 2001:0db8:85a3:0000:0000:8a2e:0370:7334

Skrócony: 2001:db8:85a3::8a2e:370:7334
```

### Różnice IPv4 vs IPv6:
| Cecha | IPv4 | IPv6 |
|-------|------|------|
| Długość adresu | 32 bity | 128 bitów |
| Suma kontrolna | Tak | Nie |
| Fragmentacja | Przez routery | Tylko przez nadawcę |
| ARP | Tak | NDP (Neighbor Discovery) |

### Tunelowanie IPv6 przez IPv4:
```
[IPv4 Header][IPv6 Datagram jako payload]
```

## 5.7 Routing

### Klasyfikacja algorytmów:

**Według informacji:**
- **Globalne (link-state)**: pełna topologia (OSPF, IS-IS)
- **Zdecentralizowane (distance-vector)**: tylko od sąsiadów (RIP, BGP)

**Według dynamiki:**
- **Statyczne**: ręczna konfiguracja
- **Dynamiczne**: automatyczna aktualizacja

### Systeme Autonomiczne (AS):
- Internet podzielony na AS (domeny)
- **Routing wewnątrz AS**: OSPF, IS-IS
- **Routing między AS**: BGP

---

# 6. Warstwa Łącza Danych

## 6.1 Podstawy

### Terminologia:
- **Węzły**: hosty, routery
- **Łącza**: kanały komunikacyjne
- **Ramka**: jednostka danych warstwy łącza

### Usługi warstwy łącza:
- Ramkowanie i dostęp do medium
- Niezawodna dostawa (opcjonalnie)
- Kontrola przepływu
- Wykrywanie i korekcja błędów

## 6.2 Adresowanie MAC

### Adres MAC (Media Access Control):
- 48 bitów (6 bajtów)
- Format: `1A:2F:BB:76:09:AD`
- Zapisany w ROM karty sieciowej
- Unikalny globalnie

### Porównanie:
| Cecha | Adres IP | Adres MAC |
|-------|----------|-----------|
| Warstwa | 3 (sieć) | 2 (łącze) |
| Długość | 32/128 bitów | 48 bitów |
| Zmienność | Dynamiczny | Stały |
| Hierarchia | Tak | Nie (płaski) |

## 6.3 ARP (Address Resolution Protocol)

### Funkcja:
Tłumaczy adres IP na adres MAC w sieci lokalnej.

### Działanie:

```
1. A chce wysłać do B (zna IP, nie zna MAC)
   A: "Kto ma IP 192.168.1.5?" → BROADCAST (FF:FF:FF:FF:FF:FF)

2. B: "To ja! Mój MAC to 1A:2F:BB:76:09:AD" → UNICAST do A

3. A zapisuje w tablicy ARP: (192.168.1.5, 1A:2F:BB:76:09:AD, TTL)
```

### Tablica ARP:
| IP | MAC | TTL |
|----|-----|-----|
| 192.168.1.5 | 1A:2F:BB:76:09:AD | 600s |

## 6.4 Ethernet

### Topologie:
- **Magistrala** (stara): współdzielone medium, kolizje
- **Gwiazda** (dominująca): przełącznik w centrum, brak kolizji

### Format ramki Ethernet:

```
┌─────────┬─────────┬─────────┬──────┬───────────────┬─────┐
│Preambuła│MAC dest.│MAC src. │ Typ  │     Dane      │ CRC │
│ 8 B     │  6 B    │  6 B    │ 2 B  │  46-1500 B    │ 4 B │
└─────────┴─────────┴─────────┴──────┴───────────────┴─────┘
```

### Pola:
- **Preambuła**: synchronizacja (7 × 10101010 + 10101011)
- **Typ**: protokół wyższej warstwy (0x0800 = IPv4, 0x86DD = IPv6)
- **CRC**: kontrola błędów

### Standardy Ethernet:
| Standard | Prędkość | Medium |
|----------|----------|--------|
| 10BASE-T | 10 Mb/s | Skrętka |
| 100BASE-TX | 100 Mb/s | Skrętka Cat5 |
| 1000BASE-T | 1 Gb/s | Skrętka Cat5e/6 |
| 10GBASE-T | 10 Gb/s | Skrętka Cat6a |
| 100GBASE-SR4 | 100 Gb/s | Światłowód |

## 6.5 Przełączniki Ethernet

### Charakterystyka:
- Działają w warstwie 2
- Przezroczyste dla hostów
- Plug-and-play, samouczące się

### Działanie:

```
1. Ramka przychodzi na port X z MAC źródłowym A
   → Zapisz: "A osiągalny przez port X"

2. Sprawdź MAC docelowy w tablicy:
   - Znaleziony → Przekaż na odpowiedni port
   - Nieznany → Flood (wyślij na wszystkie porty oprócz X)
```

### Tablica przełącznika:
| MAC | Port | TTL |
|-----|------|-----|
| A | 1 | 60 |
| B | 5 | 45 |

### Przełącznik vs Router:

| Cecha | Przełącznik | Router |
|-------|-------------|--------|
| Warstwa | 2 (łącze) | 3 (sieć) |
| Adresowanie | MAC | IP |
| Tablica | Uczona automatycznie | Protokoły routingu |

## 6.6 VLAN (Virtual LAN)

### Koncepcja:
Logiczny podział jednego fizycznego przełącznika na wiele wirtualnych sieci.

```
Fizyczny przełącznik z 16 portami:

Porty 1-8:  VLAN "Dział IT"      → Izolowana domena broadcast
Porty 9-16: VLAN "Księgowość"    → Izolowana domena broadcast
```

### Zalety:
- Izolacja ruchu (bezpieczeństwo)
- Elastyczność (łatwe przenoszenie użytkowników)
- Skalowalność

### Trunk i 802.1Q:
- **Trunk**: łącze przenoszące wiele VLAN-ów
- **802.1Q**: dodaje tag VLAN do ramki (12 bitów ID = 4096 VLAN-ów)

```
Ramka 802.1Q:
┌─────────┬─────────┬───────────┬──────┬───────┬─────┐
│MAC dest.│MAC src. │VLAN Tag   │ Typ  │ Dane  │ CRC │
│         │         │(4 bajty)  │      │       │     │
└─────────┴─────────┴───────────┴──────┴───────┴─────┘
```

## 6.7 MPLS (Multiprotocol Label Switching)

### Koncepcja:
Szybkie przekazywanie pakietów używając etykiet zamiast adresów IP.

```
Standardowy routing IP:   [IP Header] → analiza adresu → przekazanie
MPLS:                     [MPLS Label | IP Header] → szybkie przełączenie
```

### Zalety:
- Szybsze przekazywanie (etykiety stałej długości)
- Inżynieria ruchu
- VPN warstwy 3
- Szybkie przekierowanie przy awarii

---

# 7. Komunikacja Bezprzewodowa

## 7.1 Podstawy Transmisji Radiowej

### Fala elektromagnetyczna:
- Propaguje się w przestrzeni bez medium
- Charakteryzowana przez częstotliwość (f) i długość fali (λ)
- Związek: `c = f × λ` gdzie c ≈ 3×10⁸ m/s

### Domena czasu i częstotliwości:
```
Sygnał w czasie ←──Transformata Fouriera──→ Widmo częstotliwości
      g(t)                                          G(f)
```

### Szerokość pasma (B):
Zakres częstotliwości zajmowany przez sygnał.

### Wzór Friisa (moc odbierana):

```
        Pt × Gt × Gr × λ²
Pr = ─────────────────────
           (4πd)²

gdzie:
Pt = moc nadawana
Gt, Gr = zysk anteny (nadawczej, odbiorczej)  
λ = długość fali
d = odległość
```

**Wnioski:**
- Moc maleje z kwadratem odległości
- Wyższe częstotliwości → większe tłumienie

## 7.2 Klasyfikacja Systemów Bezprzewodowych

| Typ | Nazwa | Zasięg | Przykład |
|-----|-------|--------|----------|
| **WAN** | Wide Area Network | 100+ km | LTE, 5G NR |
| **MAN** | Metropolitan Area Network | 10+ km | WiMAX |
| **LAN** | Local Area Network | 100+ m | WiFi |
| **PAN** | Personal Area Network | 10+ m | Bluetooth |
| **BAN** | Body Area Network | <1 m | Sensory medyczne |

## 7.3 Systemy Komórkowe

### Koncepcja komórki:
- Obszar pokrycia podzielony na **komórki**
- Każda komórka ma własną stację bazową
- Umożliwia **reuse** częstotliwości

```
       ___         ___         ___
      /   \   f1  /   \   f1  /   \
     / f2  \─────/  f3 \─────/  f2 \
     \     /     \     /     \     /
      \___/   f3  \___/   f2  \___/
      /   \       /   \       /   \
     / f1  \     / f2  \     / f1  \
     \     /     \     /     \     /
      \___/       \___/       \___/
      
Reuse Factor = 3 (różne częstotliwości co 3 komórki)
```

### Łącze w górę (Uplink) i w dół (Downlink):
- **Downlink**: stacja bazowa → terminal
- **Uplink**: terminal → stacja bazowa

### Dupleks:
- **FDD** (Frequency Division Duplex): różne częstotliwości UP/DOWN
- **TDD** (Time Division Duplex): ta sama częstotliwość, podział czasowy

### Ewolucja systemów komórkowych:
| Generacja | Rok | Prędkość | Cechy |
|-----------|-----|----------|-------|
| 1G | 1980s | analogowa | Głos |
| 2G (GSM) | 1991 | 9.6-14.4 kb/s | Cyfrowa, SMS |
| 3G (UMTS) | 2001 | 2 Mb/s | Dane, Internet |
| 4G (LTE) | 2009 | 100+ Mb/s | IP, multimedia |
| 5G (NR) | 2019 | 1+ Gb/s | IoT, niskie opóźnienia |

## 7.4 Metody Wielodostępu

### FDMA (Frequency Division Multiple Access):
Każdy użytkownik ma przydzielone pasmo częstotliwości.

### TDMA (Time Division Multiple Access):
Użytkownicy nadają w przydzielonych szczelin czasowych.

### CDMA (Code Division Multiple Access):
Użytkownicy używają różnych kodów rozpraszających.

### OFDMA (Orthogonal FDMA):
Podnośne ortogonalne, używane w LTE i WiFi.

### CSMA/CA (w WiFi):
```
1. Sprawdź czy kanał wolny (Carrier Sense)
2. Jeśli wolny przez DIFS → Nadaj
3. Jeśli zajęty → Losowe opóźnienie (backoff)
4. Po nadaniu czekaj na ACK
```

## 7.5 WiFi (802.11)

### Ewolucja standardów:

| Standard | Rok | Pasmo | Prędkość maks. |
|----------|-----|-------|----------------|
| 802.11b | 1999 | 2.4 GHz | 11 Mb/s |
| 802.11a | 1999 | 5 GHz | 54 Mb/s |
| 802.11g | 2003 | 2.4 GHz | 54 Mb/s |
| 802.11n (WiFi 4) | 2009 | 2.4/5 GHz | 600 Mb/s |
| 802.11ac (WiFi 5) | 2013 | 5 GHz | 6.93 Gb/s |
| 802.11ax (WiFi 6) | 2019 | 2.4/5/6 GHz | 9.6 Gb/s |
| 802.11be (WiFi 7) | 2024 | 2.4/5/6 GHz | 46 Gb/s |

### Pasmo ISM 2.4 GHz:
- 13 kanałów (w Europie)
- Tylko 3 nieprzekrywające się: 1, 6, 11
- Zakłócenia od Bluetooth, mikrofalówek

## 7.6 Bluetooth

### Charakterystyka:
- Pasmo ISM 2.4 GHz
- 79 kanałów × 1 MHz
- FHSS (Frequency Hopping Spread Spectrum)
- Zasięg: 10-100 m

### Wersje:
| Wersja | Rok | Prędkość | Nowości |
|--------|-----|----------|---------|
| 1.0 | 1999 | 721 kb/s | Podstawowa |
| 2.0+EDR | 2004 | 3 Mb/s | Enhanced Data Rate |
| 4.0 | 2010 | 1 Mb/s | Bluetooth Low Energy |
| 5.0 | 2016 | 2 Mb/s | Większy zasięg |
| 5.2 | 2020 | - | LE Audio |

### Bluetooth Low Energy (BLE):
- 40 kanałów (3 reklamowe)
- Bardzo niskie zużycie energii
- Idealne dla IoT, sensorów

## 7.7 NFC (Near Field Communication)

### Charakterystyka:
- Częstotliwość: 13.56 MHz
- Zasięg: 5-10 cm
- Prędkość: 106-424 kb/s
- Sprzężenie indukcyjne

### Tryby pracy:
- **Aktywny**: oba urządzenia generują pole
- **Pasywny**: tag moduluje pole czytnika

### Zastosowania:
- Płatności zbliżeniowe
- Kontrola dostępu
- Parowanie urządzeń
- Smart posters

## 7.8 Wyzwania Komunikacji Bezprzewodowej

### Zakłócenia:
- Interferencje między systemami
- Wielodrogowość (multipath)
- Zanik sygnału (fading)

### Kompatybilność EM:
- Systemy muszą współdziałać bez zakłóceń
- Regulowane przez Krajową Tablicę Przeznaczeń Częstotliwości
- Zarządzane przez UKE w Polsce

### Brak zasobów widmowych:
- Rosnące zapotrzebowanie na pasmo
- Dynamiczne przydzielanie spektrum
- Sieci kognitywne

---

# 8. Sieci Centrów Danych

## 8.1 Architektura

```
            ┌─────────────────────────────────┐
            │      Routery brzegowe           │ ← Połączenie z Internetem
            └────────────┬────────────────────┘
                         │
            ┌────────────▼────────────────────┐
            │    Przełączniki Tier-1 (Core)   │ ← 40-100G
            └────────────┬────────────────────┘
                         │
       ┌─────────────────┼─────────────────────┐
       │                 │                     │
┌──────▼─────┐    ┌──────▼─────┐       ┌──────▼─────┐
│Tier-2 (Agg)│    │Tier-2 (Agg)│  ...  │Tier-2 (Agg)│ ← 10-40G
└──────┬─────┘    └──────┬─────┘       └──────┬─────┘
       │                 │                     │
  ┌────▼────┐       ┌────▼────┐          ┌────▼────┐
  │TOR Sw.  │       │TOR Sw.  │    ...   │TOR Sw.  │ ← Top of Rack
  └────┬────┘       └────┬────┘          └────┬────┘
       │                 │                     │
┌──────▼──────┐   ┌──────▼──────┐      ┌──────▼──────┐
│ [Serwery ]  │   │ [Serwery ]  │      │ [Serwery ]  │
│ [  Rack  ]  │   │ [  Rack  ]  │      │ [  Rack  ]  │
└─────────────┘   └─────────────┘      └─────────────┘
```

## 8.2 Elementy

### Szafy serwerowe (Racks):
- 20-40 serwerów kasetowych (blade servers)
- Wspólne zasilanie i chłodzenie

### Przełączniki ToR (Top of Rack):
- Łączą serwery w szafie
- 100G-400G Ethernet do serwerów

### Load Balancery:
- Rozdzielają ruch między serwery
- Zapewniają wysoką dostępność

## 8.3 VXLAN (Virtual Extensible LAN)

- Rozszerza VLAN poza jedno centrum danych
- Enkapsulacja ramek Ethernet w UDP
- 24-bitowy identyfikator (16M sieci wirtualnych)

---

# 9. Zagadnienia Egzaminacyjne - Szczegółowe Odpowiedzi

---

## 9.1 BLOK PODSTAW KOMUNIKACJI

---

### 📌 Pytanie 1: System telekomunikacyjny i jego elementy

**Narysuj elementarny schemat blokowy systemu telekomunikacyjnego, opisz bloki i sygnały w systemie.**

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   ŹRÓDŁO    │───→│  NADAJNIK   │───→│    KANAŁ    │───→│  ODBIORNIK  │───→ ODBIORCA
│ INFORMACJI  │    │             │    │ (+ zakłóc.) │    │             │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
      m(t)              s(t)              r(t)              m̂(t)
```

**Elementy systemu:**

| Blok | Funkcja | Przykład |
|------|---------|----------|
| **Źródło informacji** | Generuje wiadomość do przesłania | Mikrofon, kamera, klawiatura |
| **Nadajnik** | Przetwarza sygnał na formę nadającą się do transmisji | Modulator, koder, wzmacniacz |
| **Kanał** | Medium transmisyjne + zakłócenia | Kabel, fala radiowa, światłowód |
| **Odbiornik** | Odtwarza oryginalny sygnał | Demodulator, dekoder |
| **Odbiorca** | Otrzymuje informację | Głośnik, ekran, drukarka |

**Rola nadajnika:**
- **Kodowanie źródłowe** - kompresja danych (usunięcie redundancji)
- **Kodowanie kanałowe** - dodanie redundancji dla ochrony przed błędami
- **Modulacja** - przeniesienie sygnału na częstotliwość nośną
- **Wzmocnienie** - zwiększenie mocy sygnału

**Rola odbiornika:**
- **Demodulacja** - wyodrębnienie sygnału z nośnej
- **Dekodowanie kanałowe** - korekcja błędów
- **Dekodowanie źródłowe** - dekompresja

**Przykłady kanałów telekomunikacyjnych:**
1. **Kabel miedziany** - skrętka, kabel koncentryczny; tanie, ale podatne na zakłócenia EM
2. **Światłowód** - transmisja optyczna; bardzo szybki, odporny na zakłócenia EM
3. **Kanał radiowy** - fale elektromagnetyczne; mobilność, ale wielodrogowość i zaniki

---

### 📌 Pytanie 2: Sygnał analogowy vs cyfrowy

**Wyjaśnij różnicę między sygnałem analogowym a cyfrowym.**

| Cecha | Sygnał analogowy | Sygnał cyfrowy |
|-------|------------------|----------------|
| **Wartości** | Ciągłe (nieskończona liczba) | Dyskretne (skończona liczba) |
| **Czas** | Ciągły | Dyskretny (próbkowany) |
| **Odporność na szum** | Niska (szum kumuluje się) | Wysoka (regeneracja) |
| **Przykład** | Fala dźwiękowa, napięcie | Dane binarne 0/1 |

```
Sygnał analogowy:          Sygnał cyfrowy:
    ╭───╮                      ┌─┐   ┌─┐
   ╱    ╲                      │ │   │ │
  ╱      ╲                   ──┘ └───┘ └───
 ╱        ╲  ───               1  0  1  0
```

**Zalety transmisji cyfrowej:**
- Możliwość regeneracji sygnału (usuwanie szumu)
- Łatwiejsze szyfrowanie i kompresja
- Multipleksowanie różnych typów danych
- Kompatybilność z systemami komputerowymi

---

### 📌 Pytanie 3: Analiza widmowa sygnałów

**W jaki sposób wykonuje się analizę widmową sygnałów deterministycznych okresowych?**

Używa się **szeregu Fouriera** - każdy sygnał okresowy można przedstawić jako sumę sinusoid:

```
          ∞
x(t) = a₀ + Σ [aₙcos(nω₀t) + bₙsin(nω₀t)]
         n=1

gdzie: ω₀ = 2π/T (częstotliwość podstawowa)
       T = okres sygnału
```

**Co znaczy, że relacja między domenami jest odwrotna?**

Im **krótszy** sygnał w dziedzinie czasu → tym **szersze** widmo w dziedzinie częstotliwości (i odwrotnie).

```
Sygnał wąski w czasie:        Sygnał szeroki w czasie:
    │▓│                           ▓▓▓▓▓▓▓▓▓
    ───────  → Fourier →          ───────
    Szeroka domena                Wąska domena
    częstotliwości                częstotliwości
```

**Analiza sygnałów losowych:**

Używa się **gęstości widmowej mocy (PSD)** obliczanej jako transformata Fouriera funkcji autokorelacji:

```
S(f) = ∫ R(τ) e^(-j2πfτ) dτ
```

**Sygnał stacjonarny** - jego właściwości statystyczne (średnia, wariancja) nie zmieniają się w czasie.

---

### 📌 Pytanie 4: Szerokość pasma

**Jak definiuje się szerokość pasma sygnału?**

**Szerokość pasma (B)** - zakres częstotliwości, w którym koncentruje się energia sygnału.

Definicje:
- **Pasmo 3dB** - zakres, gdzie moc spada do połowy wartości maksymalnej
- **Pasmo 99%** - zakres zawierający 99% energii sygnału

```
Moc
 │
 │      ╭────────╮
 │     ╱          ╲
 │────╱────────────╲────  ← -3dB
 │   │              │
 └───┼──────────────┼─── f
     f₁             f₂
     
     B = f₂ - f₁
```

**Sygnał wąskopasmowy** - szerokość pasma B << częstotliwość środkowa fc

**Sygnał dolnopasmowy vs pasmowy:**
- **Dolnopasmowy (baseband)** - od 0 Hz do pewnej częstotliwości (np. głos 0-4kHz)
- **Pasmowy (passband)** - skupiony wokół częstotliwości nośnej (np. radio FM 88-108 MHz)

---

### 📌 Pytanie 5: Modulacja

**Podaj pożądane właściwości sygnału zmodulowanego:**
1. Efektywne wykorzystanie dostępnego pasma
2. Odporność na zakłócenia i szumy
3. Możliwość multipleksacji wielu sygnałów
4. Kompatybilność z charakterystyką kanału

**Rodzaje modulacji analogowej:**

| Typ | Zmieniany parametr | Zastosowanie |
|-----|-------------------|--------------|
| **AM** (Amplitude Modulation) | Amplituda nośnej | Radio AM, lotnictwo |
| **FM** (Frequency Modulation) | Częstotliwość nośnej | Radio FM, telewizja |
| **PM** (Phase Modulation) | Faza nośnej | Transmisja danych |

```
Sygnał nośny:    ∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿

AM:              ∿∿∿∿∿∿∿∿∿∿∿∿∿∿  (zmienna amplituda)
                 ╱  ╲  ╱  ╲

FM:              ∿∿∿∿∿∿∿∿∿∿∿∿∿∿  (zmienna częstotliwość)
                 gęsto │ rzadko
```

**Modulacje cyfrowe:**

| Typ | Opis | Efektywność |
|-----|------|-------------|
| **ASK** (Amplitude Shift Keying) | Zmiana amplitudy: 0→mała, 1→duża | 1 bit/symbol |
| **FSK** (Frequency Shift Keying) | Zmiana częstotliwości: 0→f₁, 1→f₂ | 1 bit/symbol |
| **PSK** (Phase Shift Keying) | Zmiana fazy: 0→0°, 1→180° | 1-n bit/symbol |
| **QAM** (Quadrature AM) | Zmiana amplitudy i fazy | 2-8 bit/symbol |

---

### 📌 Pytanie 6: Modulacja PCM

**Podaj etapy procedury kodowania sygnału mowy z wykorzystaniem modulacji PCM:**

```
┌────────────┐    ┌────────────┐    ┌────────────┐    ┌────────────┐
│ 1. PRÓBKO- │───→│ 2. KWANTY- │───→│ 3. KODOWA- │───→│  TRANSMISJA │
│    WANIE   │    │    ZACJA   │    │    NIE     │    │             │
└────────────┘    └────────────┘    └────────────┘    └────────────┘
```

**Etap 1: Próbkowanie**
- Konwersja sygnału ciągłego na dyskretne próbki
- **Twierdzenie Nyquista**: fs ≥ 2·fmax
- Dla głosu (4 kHz): fs = 8 kHz

**Etap 2: Kwantyzacja**
- Przypisanie próbek do skończonej liczby poziomów
- Wprowadza błąd kwantyzacji (szum)
- Typowo 256 poziomów (8 bitów)

**Etap 3: Kodowanie**
- Zamiana poziomów na ciąg bitów
- Dla głosu: 8 kHz × 8 bitów = 64 kb/s

```
Sygnał           Próbkowanie        Kwantyzacja         Kodowanie
analogowy
   ╭╮              ·  ·              ┌─┐ ·              01101100
  ╱  ╲            · ·  ·            │ │┌┐              11001010
 ╱    ╲        ─·─────────        ─┴─┴┴┴─            10101011
```

---

### 📌 Pytanie 7: Aliasing

**Na czym polega zjawisko aliasingu w procesie próbkowania sygnału?**

**Aliasing** występuje gdy częstotliwość próbkowania jest zbyt niska (fs < 2·fmax), powodując nakładanie się widm i nieodwracalne zniekształcenie sygnału.

```
Prawidłowe próbkowanie (fs ≥ 2fmax):

Widmo: ─┬─        ─┬─        ─┬─
        -fs        0         fs    (widma nie nachodzą)


Aliasing (fs < 2fmax):

Widmo: ─╱╲─      ─╱╲─      ─╱╲─
       ╱XX╲    ╱    ╲    ╱XX╲      (widma nachodzą - XXX)
```

**Zapobieganie:**
- Filtr antyaliasingowy (dolnoprzepustowy) przed próbkowaniem
- Zwiększenie częstotliwości próbkowania

---

## 9.2 BLOK SIECIOWY

---

### 📌 Pytanie 1: Sieci dostępowe

**Wymień i scharakteryzuj rodzaje sieci dostępowych.**

| Typ sieci | Technologia | Prędkość | Zalety | Wady |
|-----------|-------------|----------|--------|------|
| **Kablowa (HFC)** | Kabel koncentryczny + światłowód | Do 1 Gb/s | Duża przepustowość | Współdzielone medium |
| **DSL** | Linia telefoniczna | 24-100 Mb/s | Dedykowane łącze | Zależność od odległości |
| **Światłowodowa (FTTH)** | Światłowód do domu | 1-10 Gb/s | Najszybsza, niezawodna | Droga instalacja |
| **WiFi** | Fale radiowe 2.4/5 GHz | 100-1000 Mb/s | Mobilność, łatwość | Zasięg, interferencje |
| **Komórkowa (4G/5G)** | Sieć komórkowa | 50-1000 Mb/s | Mobilność, zasięg | Koszty, przeciążenia |

**Najlepszy wybór** zależy od potrzeb:
- **Dla domu**: Światłowód (jeśli dostępny) lub kablowa
- **Dla mobilności**: 5G lub WiFi
- **Dla terenów wiejskich**: LTE lub satelita

---

### 📌 Pytanie 2: Nośniki fizyczne

**Porównaj podstawowe rodzaje nośników fizycznych.**

| Nośnik | Medium | Prędkość | Zasięg | Zalety | Wady |
|--------|--------|----------|--------|--------|------|
| **Skrętka (UTP)** | Miedź | Do 10 Gb/s | 100 m | Tania, łatwa instalacja | Podatna na EMI |
| **Kabel koncentryczny** | Miedź | Do 1 Gb/s | 500 m | Lepsza ekranacja | Sztywny, droższy |
| **Światłowód** | Szkło/plastik | Do 100 Tb/s | 100+ km | Brak EMI, ogromna przepustowość | Delikatny, drogi |
| **Fale radiowe** | Eter | Do 10 Gb/s | km-global | Mobilność, brak kabli | Interferencje, bezpieczeństwo |

---

### 📌 Pytanie 3: Gniazda (Sockets)

**Wyjaśnij pojęcie gniazda w kontekście komunikacji sieciowej.**

**Socket (gniazdo)** to interfejs programowy między warstwą aplikacji a transportową, umożliwiający komunikację między procesami przez sieć.

```
        PROCES A                              PROCES B
    ┌─────────────┐                      ┌─────────────┐
    │  Aplikacja  │                      │  Aplikacja  │
    └──────┬──────┘                      └──────┬──────┘
           │                                    │
    ┌──────▼──────┐                      ┌──────▼──────┐
    │   SOCKET    │◄────── Internet ─────►   SOCKET    │
    │ IP:Port     │                      │ IP:Port     │
    └──────┬──────┘                      └──────┬──────┘
           │                                    │
    ┌──────▼──────┐                      ┌──────▼──────┐
    │  Transport  │                      │  Transport  │
    └─────────────┘                      └─────────────┘
```

**Identyfikacja:**
- **Adres IP** - identyfikuje hosta (32 bity IPv4)
- **Numer portu** - identyfikuje proces (16 bitów, 0-65535)
- Para (IP, Port) jednoznacznie identyfikuje punkt końcowy

**Przykład w pseudokodzie:**
```python
# Serwer
socket = create_socket(TCP)
socket.bind("192.168.1.1", 80)  # Przypisz IP i port
socket.listen()
client = socket.accept()        # Czekaj na połączenie
data = client.receive()         # Odbierz dane

# Klient
socket = create_socket(TCP)
socket.connect("192.168.1.1", 80)  # Połącz z serwerem
socket.send("Hello!")              # Wyślij dane
```

---

### 📌 Pytanie 4: Przełącznik Ethernet

**Wyjaśnij zasadę działania przełącznika Ethernetowego.**

**Przełącznik (switch)** - urządzenie warstwy 2 (łącza), które przekazuje ramki Ethernet na podstawie adresów MAC.

**Działanie:**

```
1. Ramka przychodzi na port 1 z MAC źródłowym AA:AA
   → Switch zapisuje: "AA:AA → Port 1"

2. Switch sprawdza MAC docelowy BB:BB w tablicy:
   - Jeśli znany → przekaż na odpowiedni port
   - Jeśli nieznany → FLOOD (wyślij na wszystkie porty oprócz 1)

3. Host BB:BB odpowiada
   → Switch poznaje: "BB:BB → Port 3"
```

**Tablica przełącznika (CAM Table):**

| MAC Address | Port | TTL |
|-------------|------|-----|
| AA:AA:AA:AA:00:01 | 1 | 300s |
| BB:BB:BB:BB:00:02 | 3 | 290s |
| CC:CC:CC:CC:00:03 | 5 | 180s |

**Cechy przełącznika:**
- **Przezroczysty** - hosty nie wiedzą o jego istnieniu
- **Samouczący się** - buduje tabelę automatycznie
- **Plug-and-play** - nie wymaga konfiguracji
- **Eliminuje kolizje** - każdy port to osobna domena kolizyjna

---

### 📌 Pytanie 5: Router

**Wyjaśnij zasadę działania routera.**

**Router** - urządzenie warstwy 3 (sieciowej), które przekazuje pakiety IP między różnymi sieciami na podstawie adresów IP.

```
Sieć A: 192.168.1.0/24          Sieć B: 10.0.0.0/8
         │                              │
    ┌────┴────┐                    ┌────┴────┐
    │ Host A  │                    │ Host B  │
    │.1.100   │                    │.0.0.50  │
    └────┬────┘                    └────┬────┘
         │                              │
    ═════╪══════════════════════════════╪═════
         │        ┌─────────┐           │
         └────────┤  ROUTER ├───────────┘
                  │ .1.1    │
                  │ .0.0.1  │
                  └────┬────┘
                       │
                  Tablica routingu:
                  Dest.        Gateway      Interface
                  192.168.1.0  bezpośrednio eth0
                  10.0.0.0     bezpośrednio eth1
                  0.0.0.0      ISP          eth2
```

**Proces routingu:**
1. **Rozpakowanie** - router odbiera ramkę, wyodrębnia pakiet IP
2. **Decyzja** - sprawdza adres docelowy w tablicy routingu
3. **Dopasowanie** - znajduje najdłuższy pasujący prefiks (longest prefix match)
4. **Przekazanie** - enkapsuluje pakiet w nową ramkę, wysyła przez odpowiedni interfejs

**Tablica routingu** zawiera:
- Sieci docelowe (prefiksy)
- Bramki (next hop)
- Interfejsy wyjściowe
- Metryki (koszty ścieżek)

---

### 📌 Pytanie 6: NAT

**Do czego służy mechanizm NAT?**

**NAT (Network Address Translation)** - mechanizm tłumaczenia adresów prywatnych na publiczne, umożliwiający wielu urządzeniom w sieci lokalnej korzystanie z jednego publicznego adresu IP.

```
Sieć lokalna (prywatna)              Internet (publiczny)

PC1: 192.168.1.10 ─┐
                   │    ┌────────────────┐
PC2: 192.168.1.11 ─┼───►│  Router NAT    │──── 203.0.113.5 ────►
                   │    │ 192.168.1.1    │
PC3: 192.168.1.12 ─┘    └────────────────┘
```

**Działanie na przykładzie:**

1. PC1 (192.168.1.10:3456) wysyła pakiet do serwera (8.8.8.8:80)
2. Router NAT:
   - Zapisuje: (192.168.1.10:3456 ↔ 203.0.113.5:5001)
   - Zmienia źródło na: 203.0.113.5:5001
3. Serwer odpowiada na 203.0.113.5:5001
4. Router NAT:
   - Sprawdza tabelę, znajduje mapowanie
   - Zmienia cel na: 192.168.1.10:3456
   - Przekazuje do PC1

**Tabela NAT:**
| Wewnętrzny | Zewnętrzny |
|------------|------------|
| 192.168.1.10:3456 | 203.0.113.5:5001 |
| 192.168.1.11:4567 | 203.0.113.5:5002 |

**Zalety NAT:**
- Oszczędność publicznych adresów IPv4
- Ukrycie struktury sieci wewnętrznej (bezpieczeństwo)
- Możliwość zmiany ISP bez rekonfiguracji sieci wewnętrznej

**Wady NAT:**
- Narusza zasadę end-to-end
- Problemy z niektórymi protokołami (VoIP, P2P)
- Utrudnia połączenia przychodzące

---

### 📌 Pytanie 7: Podział adresacji IPv4

**Przedstaw podział adresacji IPv4.**

| Kategoria | Zakres | Zastosowanie |
|-----------|--------|--------------|
| **Publiczne** | Przydzielane przez IANA/RIR | Globalna komunikacja internetowa |
| **Prywatne** | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 | Sieci lokalne (bez routingu w Internecie) |
| **Loopback** | 127.0.0.0/8 | Testowanie lokalnego stosu TCP/IP |
| **Link-local** | 169.254.0.0/16 | Automatyczna konfiguracja gdy brak DHCP |
| **Multicast** | 224.0.0.0/4 | Transmisja grupowa |
| **Broadcast** | 255.255.255.255 | Wysyłka do wszystkich w sieci |

**Adresy prywatne - szczegóły:**

| Klasa | Zakres | Liczba adresów | Typowe użycie |
|-------|--------|----------------|---------------|
| A | 10.0.0.0 - 10.255.255.255 | 16 milionów | Duże przedsiębiorstwa |
| B | 172.16.0.0 - 172.31.255.255 | 1 milion | Średnie firmy |
| C | 192.168.0.0 - 192.168.255.255 | 65 tysięcy | Sieci domowe |

---

### 📌 Pytanie 8: Agregacja i podsieci

**Wyjaśnij agregację adresów i podział na podsieci.**

**Podział na podsieci (subnetting)** - dzielenie dużej sieci na mniejsze.

```
Sieć 192.168.1.0/24 (256 adresów) dzielimy na 4 podsieci:

192.168.1.0/26   → 192.168.1.0   - 192.168.1.63   (64 adresy)
192.168.1.64/26  → 192.168.1.64  - 192.168.1.127  (64 adresy)
192.168.1.128/26 → 192.168.1.128 - 192.168.1.191  (64 adresy)
192.168.1.192/26 → 192.168.1.192 - 192.168.1.255  (64 adresy)
```

**Agregacja (supernetting)** - łączenie wielu mniejszych sieci w jedną większą.

```
Łączymy 4 sieci /24 w jedną /22:

192.168.0.0/24  ┐
192.168.1.0/24  ├─→  192.168.0.0/22  (1024 adresy)
192.168.2.0/24  │
192.168.3.0/24  ┘
```

**Obliczanie:**
- Liczba hostów = 2^(32-prefix) - 2
- Przykład /26: 2^(32-26) - 2 = 2^6 - 2 = 62 hosty

---

### 📌 Pytanie 9: IPv6 i autokonfiguracja

**Czy w protokole IPv6 wykorzystuje się DHCP?**

IPv6 oferuje dwa mechanizmy konfiguracji:

**1. SLAAC (Stateless Address Autoconfiguration) - BEZ DHCP**
- Host sam generuje adres na podstawie prefiksu sieci i swojego adresu MAC
- Router ogłasza prefiks sieci przez Router Advertisement (RA)
- Nie wymaga serwera

```
Prefiks od routera: 2001:db8:1234::/64
MAC hosta:          00:1A:2B:3C:4D:5E
                         ↓
Wygenerowany adres: 2001:db8:1234::21a:2bff:fe3c:4d5e
```

**2. DHCPv6 - Z DHCP**
- Podobne do DHCP w IPv4
- Może dostarczać dodatkowe informacje (DNS, domeny)
- Dwa tryby: stateful (pełna konfiguracja) lub stateless (tylko opcje)

**Odpowiedź:** IPv6 może, ale NIE MUSI używać DHCP - SLAAC pozwala na pełną autokonfigurację bez serwera.

---

### 📌 Pytanie 10: Systemy Autonomiczne

**Wyjaśnij podział Internetu na systemy autonomiczne (AS).**

**System Autonomiczny (AS)** - zbiór sieci i routerów pod wspólną administracją, z jednolitą polityką routingu.

```
┌─────────────────────────────────────────────────────────┐
│                    INTERNET GLOBALNY                    │
│                                                         │
│    ┌──────────┐         ┌──────────┐                   │
│    │  AS 100  │◄──BGP──►│  AS 200  │                   │
│    │  (Orange)│         │ (Google) │                   │
│    └────┬─────┘         └────┬─────┘                   │
│         │                    │                          │
│     ┌───┴───┐            ┌───┴───┐                     │
│     │ OSPF  │            │ IS-IS │  ← Routing wewnątrz │
│     │wewnątrz│           │wewnątrz│                    │
│     └───────┘            └───────┘                     │
└─────────────────────────────────────────────────────────┘
```

**Routing wewnątrz AS (IGP - Interior Gateway Protocol):**
- OSPF, IS-IS, RIP
- Optymalizuje trasy wewnątrz domeny
- Szybka konwergencja

**Routing między AS (EGP - Exterior Gateway Protocol):**
- BGP (Border Gateway Protocol)
- Wymiana informacji o osiągalności sieci
- Uwzględnia polityki biznesowe (nie tylko metryki)

**Rola routerów brzegowych:**
- Łączą AS z innymi AS
- Uruchamiają zarówno IGP jak i BGP
- Tłumaczą polityki routingu

---

### 📌 Pytanie 11: Klient-Serwer vs P2P

**Opisz różnice między architekturą klient-serwer a P2P.**

| Aspekt | Klient-Serwer | Peer-to-Peer (P2P) |
|--------|---------------|---------------------|
| **Struktura** | Scentralizowana | Rozproszona |
| **Serwer** | Stały, dedykowany | Każdy peer to serwer |
| **Skalowalność** | Ograniczona przez serwer | Samoistna (więcej peerów = więcej zasobów) |
| **Awaria** | Single point of failure | Odporna na awarie |
| **Zarządzanie** | Proste, centralne | Trudne, rozproszone |
| **Przykłady** | HTTP, email, DNS | BitTorrent, Bitcoin |

```
Klient-Serwer:                    Peer-to-Peer:

    ┌────────┐                     P1 ←───→ P2
    │ SERWER │                      ↑  ╲ ╱  ↑
    └───┬────┘                      │   ╳   │
   ╱    │    ╲                      ↓  ╱ ╲  ↓
  K1    K2    K3                   P3 ←───→ P4
```

---

### 📌 Pytanie 12: Protokół sieciowy

**Wyjaśnij pojęcie protokołu sieciowego i podaj dwa przykłady.**

**Protokół sieciowy** - zbiór reguł określających format, kolejność i znaczenie komunikatów wymienianych między urządzeniami sieciowymi.

**Przykład 1: HTTP (Hypertext Transfer Protocol)**
- Warstwa: Aplikacji
- Port: 80 (HTTP), 443 (HTTPS)
- Funkcja: Pobieranie stron WWW

```
Klient                          Serwer
   │                               │
   │── GET /index.html HTTP/1.1 ──►│
   │                               │
   │◄── HTTP/1.1 200 OK ──────────│
   │    <html>...</html>           │
```

**Przykład 2: DNS (Domain Name System)**
- Warstwa: Aplikacji
- Port: 53 (UDP/TCP)
- Funkcja: Tłumaczenie nazw domen na adresy IP

```
Klient: "Jaki jest IP dla www.google.com?"
     ↓
DNS Resolver → Root → TLD (.com) → Autorytatywny
     ↓
Odpowiedź: "142.250.185.206"
```

---

## 9.3 BLOK BEZPRZEWODOWY

---

### 📌 Pytanie 1: Czas vs częstotliwość

**Wyjaśnij zależność między reprezentacją sygnału w dziedzinie czasu i częstotliwości.**

Każdy sygnał można opisać w dwóch domenach połączonych **transformatą Fouriera**:

```
        Transformata Fouriera
g(t) ─────────────────────────► G(f)
     ◄─────────────────────────
        Odwrotna TF
```

**Dlaczego ważne dla systemów bezprzewodowych?**

1. **Przydział pasma** - każdy system nadaje w określonym zakresie częstotliwości
2. **Interferencje** - nakładające się widma powodują zakłócenia
3. **Przepustowość** - szersze pasmo = większa szybkość transmisji (tw. Shannona)
4. **Projektowanie filtrów** - separacja sygnałów w dziedzinie częstotliwości
5. **Modulacja** - przeniesienie sygnału na częstotliwość nośną

```
Widmo sygnału radiowego:

Moc
 │    WiFi       LTE      5G
 │   ╭─────╮   ╭─────╮  ╭─────╮
 │  ╱       ╲ ╱       ╲╱       ╲
 └──┴───────┴─┴───────┴─┴───────┴─► f [GHz]
    2.4      0.7-2.6   3.5-28
```

---

### 📌 Pytanie 2: Krajowa Tablica Przeznaczeń Częstotliwości

**Do czego służy Krajowa Tablica Przeznaczeń Częstotliwości?**

**KTPC** określa, jakie systemy mogą nadawać w jakich pasmach częstotliwości na terenie danego kraju.

**Zarządzanie spektrum:**
- **Globalnie**: ITU (International Telecommunication Union)
- **W Polsce**: UKE (Urząd Komunikacji Elektronicznej)

**Przykładowe przydziały:**

| Pasmo | Przeznaczenie |
|-------|---------------|
| 87.5-108 MHz | Radio FM |
| 470-790 MHz | Telewizja naziemna (DVB-T) |
| 700-2600 MHz | Sieci komórkowe (LTE) |
| 2.4 GHz | ISM (WiFi, Bluetooth, mikrofalówki) |
| 3.4-3.8 GHz | 5G |
| 5 GHz | WiFi 5/6 |

**Dlaczego potrzebna regulacja?**
- Unikanie interferencji między systemami
- Efektywne wykorzystanie ograniczonego zasobu
- Koordynacja międzynarodowa (na granicach)

---

### 📌 Pytanie 3: Wzór Friisa

**Od czego zależy moc odebranego sygnału? Wyjaśnij znaczenie wzoru Friisa.**

```
        Pt × Gt × Gr × λ²
Pr = ─────────────────────
           (4πd)²
```

| Symbol | Znaczenie |
|--------|-----------|
| Pr | Moc odbierana [W] |
| Pt | Moc nadawana [W] |
| Gt | Zysk anteny nadawczej |
| Gr | Zysk anteny odbiorczej |
| λ | Długość fali [m] = c/f |
| d | Odległość [m] |

**Wnioski praktyczne:**

1. **Moc maleje z kwadratem odległości**
   - 2× większa odległość → 4× mniejsza moc

2. **Wyższe częstotliwości mają większe tłumienie**
   - Sygnał 5 GHz dociera krócej niż 2.4 GHz
   - 5G (28 GHz) wymaga gęstej sieci nadajników

3. **Anteny kierunkowe zwiększają zasięg**
   - Większy zysk G → większy zasięg w danym kierunku

**Przykład:**
- WiFi 2.4 GHz: λ = 0.125 m
- WiFi 5 GHz: λ = 0.06 m
- Przy tej samej mocy, 5 GHz ma ~4× mniejszy zasięg

---

### 📌 Pytanie 4: Klasyfikacja systemów bezprzewodowych

| Typ | Nazwa | Zasięg | Przykłady | Zastosowanie |
|-----|-------|--------|-----------|--------------|
| **WAN** | Wide Area | 100+ km | LTE, 5G, satelita | Komunikacja komórkowa |
| **MAN** | Metropolitan | 10+ km | WiMAX | Miejskie sieci dostępowe |
| **LAN** | Local Area | 100+ m | WiFi (802.11) | Sieci domowe/biurowe |
| **PAN** | Personal Area | 10+ m | Bluetooth, Zigbee | Połączenie urządzeń osobistych |
| **BAN** | Body Area | <1 m | IEEE 802.15.6 | Medyczne sensory noszone |

```
         ┌─────────────────────────────────────────────┐
         │                    WAN                      │
         │     ┌─────────────────────────────────┐    │
         │     │              MAN                 │    │
         │     │    ┌───────────────────────┐    │    │
         │     │    │         LAN           │    │    │
         │     │    │   ┌───────────────┐   │    │    │
         │     │    │   │     PAN       │   │    │    │
         │     │    │   │  ┌─────────┐  │   │    │    │
         │     │    │   │  │   BAN   │  │   │    │    │
         └─────┴────┴───┴──┴─────────┴──┴───┴────┴────┘
Zasięg:   km        km        m          m       cm
```

---

### 📌 Pytanie 5: Uplink/Downlink, FDD/TDD

**Czym jest łącze w górę i w dół? Na czym polega FDD i TDD?**

**Łącza:**
- **Downlink (DL)** - transmisja od stacji bazowej do terminala użytkownika
- **Uplink (UL)** - transmisja od terminala do stacji bazowej

**Tryby dupleksu:**

| Tryb | Opis | Zalety | Wady |
|------|------|--------|------|
| **FDD** | Różne częstotliwości dla UL i DL | Ciągła transmisja w obu kierunkach | Wymaga podwójnego pasma |
| **TDD** | Ta sama częstotliwość, podział czasowy | Elastyczny podział UL/DL | Opóźnienia przełączania |

```
FDD (Frequency Division Duplex):

Częstotliwość
     │
     │  ┌─────────┐          ┌─────────┐
     │  │ Uplink  │          │Downlink │
     │  │         │          │         │
     └──┴─────────┴──────────┴─────────┴──► f
        1920 MHz              2110 MHz


TDD (Time Division Duplex):

Czas
     │
     │ ┌────┬────┬────┬────┬────┬────┐
     │ │ DL │ UL │ DL │ UL │ DL │ UL │
     └─┴────┴────┴────┴────┴────┴────┴──►
       Jedna częstotliwość
```

---

### 📌 Pytanie 6: Metody wielodostępu

**Wyjaśnij problem wielodostępu. Czym jest FDMA, TDMA, CDMA, OFDMA?**

**Problem:** Jak pozwolić wielu użytkownikom współdzielić ograniczone zasoby radiowe?

**Rozwiązania:**

| Metoda | Sposób podziału | Zastosowanie |
|--------|-----------------|--------------|
| **FDMA** | Częstotliwość | Radio analogowe |
| **TDMA** | Czas | GSM |
| **CDMA** | Kod | 3G UMTS |
| **OFDMA** | Podnośne ortogonalne | LTE, WiFi 6 |

```
FDMA - podział pasma:          TDMA - podział czasu:
    │U1│U2│U3│U4│                 t1  t2  t3  t4
    └──┴──┴──┴──┴─► f            ┌──┬──┬──┬──┐
    Każdy ma swoje pasmo         │U1│U2│U3│U4│ powtarza się
                                 └──┴──┴──┴──┘

CDMA - kody rozpraszające:     OFDMA - podnośne + czas:
    U1 ∿∿∿∿ (kod 1)             ┌──┬──┬──┬──┐
    U2 ≋≋≋≋ (kod 2)             │U1│U2│U1│U3│
    U3 ≈≈≈≈ (kod 3)             ├──┼──┼──┼──┤ (siatka
    Wszyscy na tym samym f      │U2│U3│U4│U1│  zasobów)
                                └──┴──┴──┴──┘
```

**Wielodostęp w WLAN (CSMA/CA):**
1. Nasłuchuj czy kanał wolny (Carrier Sense)
2. Jeśli wolny przez czas DIFS → nadaj
3. Jeśli zajęty → losowe opóźnienie (backoff)
4. Po nadaniu czekaj na ACK

---

### 📌 Pytanie 7: Koncepcja systemu komórkowego

**Dlaczego potrzebujemy komórek?**

1. **Ograniczona moc nadajnika** - użytkownicy poza zasięgiem
2. **Reuse częstotliwości** - te same f mogą być używane w odległych komórkach
3. **Zwiększona pojemność** - więcej komórek = więcej użytkowników

```
Jedna stacja (niepraktyczne):    System komórkowy:
                                 
    300 km                          ___     ___     ___
    ┌─────────────────┐           _/   \_f1/   \_f1/   \_
    │       🗼        │          /  f2  \ /  f3  \ /  f2  \
    │   Mała moc     │          \_     _/ \_     _/ \_     _/
    │   na skraju    │           /_   _\f3/_   _\f2/_   _\
    └─────────────────┘          \_f1_/  \_f2_/  \_f1_/
```

**Problemy związane z komórkami:**

| Problem | Opis | Rozwiązanie |
|---------|------|-------------|
| **Handover** | Przełączanie między komórkami | Protokoły przekazania |
| **Interferencje** | Sąsiednie komórki zakłócają się | Reuse factor, ICIC |
| **Planowanie** | Rozmieszczenie stacji | Optymalizacja położenia |

---

### 📌 Pytanie 8: FHSS

**Na czym polega koncepcja skakania po częstotliwościach (FHSS)?**

**FHSS (Frequency Hopping Spread Spectrum)** - technika, w której nadajnik i odbiornik przełączają się między wieloma częstotliwościami według pseudolosowego wzorca.

```
Częst.
 │
70│    ●           ●
60│        ●               ●
50│  ●             ●   ●
40│            ●               ●
 └─────────────────────────────► Czas
   Sekwencja skoków (znana obu stronom)
```

**Zalety FHSS:**
- **Odporność na interferencje** - zakłócenia na jednej f wpływają na mały ułamek transmisji
- **Bezpieczeństwo** - trudne do podsłuchu bez znajomości sekwencji
- **Współistnienie** - wiele systemów może dzielić pasmo

**Zastosowania:**
- Bluetooth (79 kanałów, 1600 skoków/s)
- Wojskowe systemy radiowe
- Starsze sieci WLAN (802.11)

---

### 📌 Pytanie 9: Kompatybilność elektromagnetyczna

**Wyjaśnij zagadnienie EMC (Electromagnetic Compatibility).**

**EMC** - zdolność urządzeń do poprawnego działania bez wzajemnego zakłócania się.

**Dwa aspekty:**
1. **Emisyjność** - urządzenie nie emituje zakłóceń wpływających na inne
2. **Odporność** - urządzenie działa poprawnie mimo zewnętrznych zakłóceń

```
Źródło         Ścieżka           Ofiara
zakłóceń       sprzężenia        zakłóceń
   ◯  ─────────────────►  ◯
       Promieniowanie
       Przewodnictwo
       Sprzężenie indukcyjne
```

**Regulacje:**
- Dyrektywa EMC (2014/30/UE)
- Normy CISPR (przewodzone i promieniowane)
- Znak CE na urządzeniach

**Przykłady problemów EMC:**
- Telefon zakłóca głośniki
- Silnik elektryczny zakłóca radio
- WiFi i Bluetooth na tym samym paśmie 2.4 GHz

---

### 📌 Pytanie 10: Brak zasobów widmowych

**Na czym polega wyzwanie związane z brakiem zasobów częstotliwościowych?**

**Problem:** Widmo elektromagnetyczne jest ograniczonym zasobem naturalnym, a zapotrzebowanie na pasmo stale rośnie.

```
Zapotrzebowanie vs dostępność:

         │           ╱ Zapotrzebowanie
         │         ╱
Ruch     │       ╱
danych   │     ╱
         │   ╱  ╌╌╌╌╌ Dostępne widmo
         │ ╱
         └───────────────────► Czas
              Luka widmowa
```

**Rozwiązania:**

1. **Efektywniejsze techniki** - OFDM, MIMO, beamforming
2. **Dynamiczny przydział** - cognitive radio, spectrum sensing
3. **Współdzielenie pasma** - SAS (Spectrum Access System), licencje współdzielone
4. **Nowe pasma** - milimetrowe (28, 39 GHz), THz
5. **Małe komórki** - gęstsza infrastruktura

---

### 📌 Pytanie 11: SDN/SDR/Radio kognitywne

**Wyjaśnij koncepcję sieci i radia definiowanych programowo.**

**SDR (Software Defined Radio):**
- Funkcje radiowe realizowane w oprogramowaniu zamiast sprzętu
- Elastyczność - można zmieniać parametry bez wymiany hardware
- Przykłady: USRP, BladeRF, LimeSDR

```
Tradycyjne radio:           Radio programowalne (SDR):
┌─────────────────┐         ┌─────────────────┐
│ Sprzęt:         │         │ Sprzęt:         │
│ FM, AM, GSM     │         │ Uniwersalny     │
│ (jeden standard)│         │ front-end       │
└─────────────────┘         └────────┬────────┘
                                     │
                            ┌────────▼────────┐
                            │ Oprogramowanie: │
                            │ FM, LTE, WiFi,  │
                            │ 5G, DVB...      │
                            └─────────────────┘
```

**SDN (Software Defined Networking):**
- Separacja płaszczyzny sterowania od danych
- Centralne zarządzanie siecią przez kontroler
- OpenFlow jako protokół

**Radio kognitywne:**
- System radiowy "świadomy" swojego otoczenia
- Dynamicznie dostosowuje parametry (częstotliwość, moc)
- Cykl: Obserwuj → Analizuj → Decyduj → Działaj

---

### 📌 Pytanie 12: Bezpieczeństwo sieci bezprzewodowych

**Wyjaśnij zagrożenia bezpieczeństwa sieci bezprzewodowych.**

| Zagrożenie | Opis | Przeciwdziałanie |
|------------|------|------------------|
| **Podsłuch (Eavesdropping)** | Przechwytywanie transmisji | Szyfrowanie (WPA3, TLS) |
| **Jamming** | Celowe zakłócanie sygnału | FHSS, DS-SS, wykrywanie |
| **Spoofing** | Podszywanie się pod legalne urządzenie | Uwierzytelnianie, certyfikaty |
| **MITM** | Przechwytywanie i modyfikacja komunikacji | Certyfikaty, klucze publiczne |
| **Rogue AP** | Fałszywy punkt dostępowy | 802.1X, detekcja |
| **DoS** | Przeciążenie zasobów | Filtrowanie, rate limiting |

```
Atak jamming:                  Rogue AP (Evil Twin):

Źródło         Zakłócacz           Legalne AP  →  ◎ Atakujący AP
zakłóceń       (jammer)                 ↓              ↓
   ◯              ⚡                 Użytkownik ────→ ?
   ↓              ↓                 (nie wie który)
   💀 Sygnał zagłuszony
```

**Ataki na oprogramowanie sieciowe:**
- Exploity w firmware routerów
- Ataki na protokoły (KRACK na WPA2)
- Złośliwe oprogramowanie w urządzeniach IoT

**Podatności sieci rozproszonych:**
- Brak centralnej kontroli
- Trudna aktualizacja bezpieczeństwa
- Węzły o różnym poziomie zabezpieczeń

---

# 📖 Kluczowe Wzory i Formuły

## Opóźnienie pakietu:
```
d_nodal = d_proc + d_queue + d_trans + d_prop

d_trans = L/R  (długość pakietu / przepustowość)
d_prop = d/s   (odległość / prędkość propagacji)
```

## Intensywność ruchu:
```
ρ = La/R
L = długość pakietu [bit]
a = średnia częstość przybyć [pakiet/s]
R = przepustowość łącza [bit/s]
```

## Wzór Friisa:
```
Pr = (Pt × Gt × Gr × λ²) / (4πd)²
```

## Adresowanie IPv4:
```
Liczba hostów = 2^(32-prefix) - 2
Przykład: /24 → 2^8 - 2 = 254 hosty
```

---

# 📚 Słownik Pojęć

| Termin | Definicja |
|--------|-----------|
| **ACK** | Potwierdzenie (Acknowledgment) |
| **ARP** | Address Resolution Protocol - tłumaczy IP na MAC |
| **AS** | Autonomous System - domena routingu |
| **BGP** | Border Gateway Protocol - routing między AS |
| **CIDR** | Classless Inter-Domain Routing |
| **CSMA/CD** | Carrier Sense Multiple Access with Collision Detection |
| **DHCP** | Dynamic Host Configuration Protocol |
| **DNS** | Domain Name System |
| **FDD** | Frequency Division Duplex |
| **FHSS** | Frequency Hopping Spread Spectrum |
| **ICMP** | Internet Control Message Protocol |
| **ISP** | Internet Service Provider |
| **LAN** | Local Area Network |
| **MAC** | Media Access Control (adres warstwy 2) |
| **MPLS** | Multiprotocol Label Switching |
| **NAT** | Network Address Translation |
| **NFC** | Near Field Communication |
| **OSPF** | Open Shortest Path First |
| **QoS** | Quality of Service |
| **RFC** | Request for Comments (dokument standardu) |
| **RTT** | Round-Trip Time |
| **SDN** | Software Defined Networking |
| **SMTP** | Simple Mail Transfer Protocol |
| **TCP** | Transmission Control Protocol |
| **TDD** | Time Division Duplex |
| **TLS** | Transport Layer Security |
| **TTL** | Time To Live |
| **UDP** | User Datagram Protocol |
| **VLAN** | Virtual Local Area Network |
| **VPN** | Virtual Private Network |
| **WAN** | Wide Area Network |

---

## 📝 Autorzy Materiałów Źródłowych

- **Prof. Piotr Zwierzykowski** - Wykłady sieciowe (w01-w04)
- **Prof. Adrian Kliks** - Wykłady bezprzewodowe
- Materiały oparte na: *Kurose, Ross: "Computer Networking: A Top-Down Approach"*

---

*Kompendium wygenerowano na podstawie prezentacji wykładowych z przedmiotu "Wprowadzenie do Teleinformatyki", Politechnika Poznańska, 2025.*
