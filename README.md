<p align="center">
  <img src="./assets/header.svg" alt="Veysel Tülü — Full-stack developer, PHP-first" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/Veysel440">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=900&color=7AA2FF&center=true&vCenter=true&width=720&lines=Laravel+ile+sa%C4%9Flam+API'ler+in%C5%9Fa+ediyorum;Event-driven%3A+Outbox+%E2%86%92+Kafka%2FRabbitMQ+%E2%86%92+DLQ;Next.js+%26+React+Native+ile+u%C3%A7tan+uca+%C3%BCr%C3%BCn;Rust+ile+geli%C5%9Ftirici+ara%C3%A7lar%C4%B1+yaz%C4%B1yorum;SOLID+%2B+Clean+Code+%3D+varsay%C4%B1lan" alt="Yazan animasyon"/>
  </a>
</p>

<p align="center">
  <a href="mailto:veysel.tulu20@gmail.com"><img src="https://img.shields.io/badge/E--posta-yaz-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="E-posta"/></a>
  <a href="https://www.linkedin.com/in/veysel-t%C3%BCl%C3%BC-8b7284235/"><img src="https://img.shields.io/badge/LinkedIn-Veysel%20T%C3%BCl%C3%BC-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/Konum-İstanbul-7AA2FF?style=for-the-badge&logo=googlemaps&logoColor=white" alt="İstanbul"/>
  <img src="https://img.shields.io/badge/Durum-Freelance%20·%20Açık-28C840?style=for-the-badge" alt="Projelere açık"/>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Veysel440&label=Profil%20ziyareti&color=7aa2ff&style=flat-square" alt="Profil ziyaret sayacı"/>
</p>

<p align="center">
  <b><a href="#-hakkımda">Hakkımda</a></b> ·
  <b><a href="#-tech-stack">Tech Stack</a></b> ·
  <b><a href="#-öne-çıkan-projeler">Projeler</a></b> ·
  <b><a href="#-nasıl-çalışıyorum">Mimari</a></b> ·
  <b><a href="#-github-istatistikleri">İstatistikler</a></b> ·
  <b><a href="#-iletişim">İletişim</a></b>
</p>

---

## 🧑‍💻 Hakkımda

```php
<?php

final class Veysel extends Developer
{
    public string $konum   = 'İstanbul / Ataşehir';
    public string $rol     = 'Full-stack · PHP-first';
    public string $durum   = 'Freelance — yeni projelere açık';

    public array $guclu = [
        'API tasarımı', 'RBAC & güvenlik', 'Event-driven mimari',
        'Gözlemlenebilirlik', 'Performans odaklı veri modeli',
    ];

    public array $suAn = [
        'Laravel 12 ile çok katmanlı API’ler',
        'Rust ile geliştirici araçları (kilit, veylog, vana)',
        'Multi-tenant SaaS: Orbit (TypeScript, outbox → Redis)',
    ];

    public function felsefe(): string
    {
        return 'SOLID ve Clean Code varsayılan, istisna değil.';
    }
}
```

PHP/Laravel ağırlıklı çalışıyorum; Node.js/Express, React/Next.js ve React Native ile **uçtan uca ürünler** kuruyorum. MVC + Service + Repository katmanlarını sistematik uygular, **outbox, retry, DLQ** gibi event‑driven desenlerle Kafka/RabbitMQ entegrasyonları geliştiririm. Son dönemde **Rust** ile Laravel ve MySQL ekosistemine yönelik CLI araçları yazıyorum.

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=php,laravel,js,ts,nodejs,express,go,rust,cs&perline=9" alt="Diller ve backend"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=react,nextjs,vue,tailwind,html,css,mysql,mongodb,redis&perline=9" alt="Frontend ve veri"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=kafka,rabbitmq,docker,postman,vscode,phpstorm,webstorm,goland,git&perline=9" alt="Mesajlaşma ve araçlar"/>
</p>

<details>
<summary><b>📋 Kategoriye göre tam liste (tıkla)</b></summary>
<br/>

| Alan | Teknolojiler |
|---|---|
| **Diller** | PHP · JavaScript · TypeScript · Go · Rust · C# |
| **Backend** | Laravel · Express.js · REST · WebSockets · Queue/Jobs · OpenAPI |
| **Frontend & Mobil** | React · Next.js · Vue.js · React Native (Expo) · Tailwind · HTML5 · CSS3 |
| **Veri & Önbellek** | MySQL · MSSQL · Oracle · MongoDB · Redis · Elasticsearch |
| **Mesajlaşma** | Kafka · RabbitMQ (outbox, retry, DLQ) |
| **Test & Kalite** | PHPUnit · Pest · Playwright · Zod |
| **Araçlar** | Docker · Postman · Git · VS Code · PhpStorm · WebStorm · GoLand |

</details>

---

## 🚀 Öne Çıkan Projeler

<table>
<tr>
<td width="50%" valign="top">

### 🦀 [kilit](https://github.com/Veysel440/kilit)
Migration'ı canlıya almadan önce **MySQL'in ne yapacağını** söyler: anlık değişiklik mi, tablo yeniden inşası mı, tam kopya mı; yazmalar bekler mi? Her cevap gerçek MySQL 8.0 ve 8.4 sunucularında ölçülür.

<img src="https://skillicons.dev/icons?i=rust,mysql" height="28"/>

</td>
<td width="50%" valign="top">

### 🛰️ [Orbit](https://github.com/Veysel440/orbit)
Jira / Azure Boards benzeri, **multi‑tenant** proje ve iş takip platformu. Modüler monolit (api + worker), transactional outbox → Redis, ADR'ler ve event kataloğu ile belgelenmiş mimari.

<img src="https://skillicons.dev/icons?i=ts,nodejs,nextjs,redis" height="28"/>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛡️ [vana](https://github.com/Veysel440/vana)
PHP uygulamalarının önünde duran, Rust ile yazılmış **aşırı yük koruma proxy'si**: hangi isteğin, hangi sırayla ve kaçının aynı anda PHP'ye ulaşacağına karar verir. *(pre‑alpha)*

<img src="https://skillicons.dev/icons?i=rust,php" height="28"/>

</td>
<td width="50%" valign="top">

### 📜 [veylog](https://github.com/Veysel440/veylog)
Laravel loglarını **özetleyen ve kalıplara ayıran** Rust komut satırı aracı. Binlerce satırlık log'u saniyeler içinde okunabilir bir rapora çevirir.

<img src="https://skillicons.dev/icons?i=rust,laravel" height="28"/>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 💰 [Finance Master](https://github.com/Veysel440/FinanceMaster)
Kişisel finans defteri: gelir, gider, hesaplar, bütçeler ve hedefler. Laravel 13 REST API, Next.js 16 SPA, Sanctum, PHP 8.4. Go API ve mobil istemcisi de var.

<img src="https://skillicons.dev/icons?i=laravel,nextjs,mysql,go,ts" height="28"/>
<br/><sub>İlgili: <a href="https://github.com/Veysel440/finance-master-api">finance-master-api</a> · <a href="https://github.com/Veysel440/finance-master-mobile">finance-master-mobile</a></sub>

</td>
<td width="50%" valign="top">

### 📦 [OrderLogix](https://github.com/Veysel440/OrderLogix) / [OrderPulse](https://github.com/Veysel440/Orderpulse-API)
Sipariş akışları için **event‑driven** mimari: outbox deseni, Kafka/RabbitMQ, retry ve DLQ ile güvenilir mesajlaşma.

<img src="https://skillicons.dev/icons?i=php,go,kafka,rabbitmq" height="28"/>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧰 [FieldOps](https://github.com/Veysel440/Fieldops-Web)
Work‑order ve varlık (asset) yönetimi, offline‑first yaklaşımlar.

<img src="https://skillicons.dev/icons?i=laravel,vue,ts" height="28"/>
<br/><sub>İlgili: <a href="https://github.com/Veysel440/Field-Api">Field-Api</a> · <a href="https://github.com/Veysel440/Fieldops-backend-">Fieldops-backend</a></sub>

</td>
<td width="50%" valign="top">

### 💬 [Chatapp](https://github.com/Veysel440/Chatapp)
Go ile yazılmış gerçek zamanlı sohbet backend'i: Hub ile WebSocket fan‑out, yatay ölçek için Redis Pub/Sub, PostgreSQL, AES‑GCM şifreleme, JWT, Prometheus metrikleri.

<img src="https://skillicons.dev/icons?i=go,redis,postgres,prometheus" height="28"/>

</td>
</tr>
</table>

<details>
<summary><b>🗂️ Diğer projeler (tıkla)</b></summary>
<br/>

| Proje | Konu | Stack |
|---|---|---|
| [Haberify](https://github.com/Veysel440/Haberify) | Güvenlik odaklı haber yönetim platformu, TOTP 2FA, Meilisearch | Laravel 12 · Next.js 15 |
| [EduSocial](https://github.com/Veysel440/EduSocial) | Öğrenci, mezun ve eğitimcileri buluşturan sosyal öğrenme platformu | PHP / Laravel |
| [Hello-Devops](https://github.com/Veysel440/Hello-Devops) | CI, güvenlik taraması, Prometheus/Grafana/Loki ile gözlem | Node.js · TS · Docker |
| [Movie_API](https://github.com/Veysel440/Movie_API) | IMDb scraper + API | Node.js / Express |
| [Eventops-SaaS](https://github.com/Veysel440/Eventops-SaaS) | Etkinlik operasyonları | PHP / Laravel |
| [Elastic_Project](https://github.com/Veysel440/Elastic_Project) | Elasticsearch ile arama | Laravel |
| [Go-audit](https://github.com/Veysel440/Go-audit) | Audit servisi | Go |

</details>

> 💡 Her projede README, lisans, testler ve issue board bulunur. Tümü için **[Repositories](https://github.com/Veysel440?tab=repositories)** sekmesine göz at.

---

## 🧭 Nasıl Çalışıyorum

<p align="center">
  <img src="./assets/event-flow.svg" alt="Event-driven akış şeması" width="100%"/>
</p>

<table>
<tr>
<td width="33%" valign="top">

#### 🏗️ Mimari
- MVC + Service + Repository
- DTO / Resource katmanları
- Küçük arayüzler, DI
- Açık sözleşmeler (OpenAPI)

</td>
<td width="33%" valign="top">

#### 🔐 Güvenli API
- RBAC (Spatie)
- Rate limit
- Idempotency key
- Request‑id ile izlenebilirlik

</td>
<td width="33%" valign="top">

#### ⚡ Performans & Gözlem
- N+1 kaçınma, doğru indeks
- Pagination & cache stratejisi
- Yapılandırılmış log, metrik
- Health‑check'ler

</td>
</tr>
</table>

---

## 📊 GitHub İstatistikleri

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Veysel440&theme=tokyonight&hide_border=true&locale=tr&date_format=j%20M%5B%20Y%5D" alt="GitHub seri istatistikleri" height="170"/>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Veysel440/Veysel440/output/github-snake-dark.svg"/>
    <img src="https://raw.githubusercontent.com/Veysel440/Veysel440/output/github-snake.svg" alt="Katkıları yiyen yılan animasyonu"/>
  </picture>
</p>

---

## 🔗 İletişim

<p align="center">
  Bir projen mi var, ya da sadece merhaba mı demek istiyorsun? Yaz, konuşalım. 👋
  <br/><br/>
  <a href="mailto:veysel.tulu20@gmail.com"><img src="https://img.shields.io/badge/veysel.tulu20@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="E-posta"/></a>
  <a href="https://www.linkedin.com/in/veysel-t%C3%BCl%C3%BC-8b7284235/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://github.com/Veysel440"><img src="https://img.shields.io/badge/GitHub-Veysel440-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6d5dfc,50:b18cff,100:ff5fa2&height=110&section=footer" width="100%" alt=""/>
</p>
