<div align="center">

# SignalR — Əsaslar

**ASP.NET Core SignalR-ın əsas anlayışlarını öyrənmək üçün minimal nümunə: hub-lar, qruplar, bağlantı idarəetməsi və avtomatik yenidən qoşulma**

![.NET](https://img.shields.io/badge/.NET-8-512BD4?logo=dotnet&logoColor=white)
![SignalR](https://img.shields.io/badge/SignalR-real--time-512BD4?logo=dotnet&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?logo=jquery&logoColor=white)

</div>

---

## 📌 Haqqında

Bu, **SignalR**-ın necə işlədiyini öyrənmək üçün yazdığım öyrənmə layihəsidir.
Tam chat tətbiqi deyil — məqsəd server ilə client arasında real vaxt əlaqəsinin əsaslarını sadə nümunələrlə görməkdir.
Verilənlər bazası istifadə olunmur.

> Tam chat tətbiqi üçün: [SignalR_Chat](https://github.com/alesskeroov/SignalR_Chat)

---

## 🧠 Öyrənilən mövzular

| Mövzu | Harada | Nə göstərilir |
|---|---|---|
| **Hub və bağlantı hadisələri** | `Hubs/MyHub.cs` | `OnConnectedAsync`, `OnDisconnectedAsync` — qoşulan/ayrılan istifadəçini hamıya bildirmək |
| **Strongly-typed hub** | `Interfaces/IMessageClient.cs` | `Hub<IMessageClient>` — string metod adları əvəzinə interfeys |
| **Mesaj hədəfləri** | `Hubs/MessageHub.cs` | `Caller`, `All`, `Others`, `AllExcept`, `Client`, `Clients`, `Group` |
| **Qruplar** | `Hubs/MessageHub.cs` | `AddGroup` — istifadəçini qrupa əlavə etmək, qrupa mesaj göndərmək |
| **Hub-a kənardan müraciət** | `Business/MyBusiness.cs`, `HomeController` | `IHubContext` ilə controller-dən mesaj göndərmək |
| **Avtomatik yenidən qoşulma** | `SignalR(basic)_Client/index.html` | `withAutomaticReconnect([1000, 1000, 2000])`, `onreconnecting`, `onreconnected`, `onclose` |

---

## 🏗️ Necə işləyir

```mermaid
flowchart LR
    C1[Client 1<br/>index.html] <-->|WebSocket| H1[/MyHub/]
    C2[Client 2<br/>index.html] <-->|WebSocket| H2[/MessageHub/]
    HC[HomeController] -->|IHubContext| H1
    H2 -->|Group| G[(Qrup: istifadəçilər)]
```

| Hub | Ünvan | Vəzifə |
|---|---|---|
| `MyHub` | `/MyHub` | Qoşulan istifadəçilərin siyahısı, qoşulma/ayrılma bildirişləri |
| `MessageHub` | `/MessageHub` | Mesaj göndərmə, connection ID, qruplar |

---

## 🧰 Texnologiyalar

| Sahə | Texnologiya |
|---|---|
| Backend | ASP.NET Core 8, SignalR |
| Client | HTML, JavaScript, jQuery, `@microsoft/signalr` |

---

## 📁 Layihə strukturu

```text
SignalR-basic/
├── SignalR(basic)_Backend/SignalR(basic)/
│   ├── Hubs/            MyHub, MessageHub
│   ├── Interfaces/      IMessageClient (strongly-typed hub)
│   ├── Business/        MyBusiness (IHubContext nümunəsi)
│   ├── Controllers/     HomeController
│   └── Program.cs       AddSignalR, MapHub, CORS
└── SignalR(basic)_Client/
    └── index.html       Test interfeysi
```

---

## 🚀 İşə salma

### Tələblər

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Node.js (client paketləri üçün)

### Addımlar

```bash
git clone https://github.com/alesskeroov/SignalR-basic.git
cd SignalR-basic
```

1. Backend-i işə sal:

```bash
dotnet run --project "SignalR(basic)_Backend/SignalR(basic)"
```

2. Client paketlərini quraşdır və `index.html`-i aç:

```bash
cd "SignalR(basic)_Client"
npm install
```

`index.html` faylını brauzerdə (məsələn, VS Code **Live Server** ilə) bir neçə tabda aç və mesajların real vaxtda necə getdiyini izlə.
Backend-i dayandırıb yenidən işə salaraq **avtomatik yenidən qoşulmanı** müşahidə et.

---

<div align="center">
  <sub>SignalR əsaslarını öyrənmək üçün minimal layihə</sub>
</div>
