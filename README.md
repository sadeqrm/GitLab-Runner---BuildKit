# رفع خطای BuildKit در GitLab Runner هنگام Pull کردن Base Image

## شرح مشکل

هنگام اجرای Job مربوط به Build در GitLab CI، رانر در زمان دریافت Base Image از Registry با خطای زیر مواجه شد:

```text
failed to solve: dock.uself.org/dotnet/b2b-aspnet:10.0-base:
failed to resolve source metadata for dock.uself.org/dotnet/b2b-aspnet:10.0-base:
failed commit on ref "manifest-sha256:f6e470fa0e2ecbc125ba2efcfa191fb62f65b24c689a1add6cd9231263d32fed":
"manifest-sha256:f6e470fa0e2ecbc125ba2efcfa191fb62f65b24c689a1add6cd9231263d32fed"
failed size validation: 1630 != 566:
failed precondition
```

خطا در مرحله Build و هنگام Resolve کردن Manifest ایمیج پایه توسط BuildKit رخ می‌داد.

---

## محیط اجرا
<p dir="rtl" align="right">• GitLab Runner به‌صورت Docker Container اجرا شده بود.</p>

<p dir="rtl" align="right">• نام کانتینر Runner برابر <code>gr</code> بود.</p>

```text
gr
```

<p dir="rtl" align="right"> * Docker Socket میزبان داخل کانتینر Runner Mount شده بود:</p>

```text
/var/run/docker.sock -> /var/run/docker.sock
```

<p dir="rtl" align="right">* Buildx از Driver پیش‌فرض Docker استفاده می‌کرد:</p>

```text
NAME/NODE     DRIVER/ENDPOINT   STATUS    BUILDKIT   PLATFORMS
default*      docker
 \_ default    \_ default       running   v0.20.2    linux/amd64 (+4), linux/386
```

بنابراین Jobهای Runner از Docker daemon خود سرور `gitrunner` استفاده می‌کردند و BuildKit مجزایی با Driver نوع `docker-container` وجود نداشت.

---

## بررسی اولیه

ابتدا Pull مستقیم ایمیج روی سرور Runner بررسی شد:

```bash
docker pull dock.uself.org/dotnet/b2b-aspnet:10.0-base
```

خروجی موفق بود:

```text
Digest: sha256:f6e470fa0e2ecbc125ba2efcfa191fb62f65b24c689a1add6cd9231263d32fed
Status: Downloaded newer image for dock.uself.org/dotnet/b2b-aspnet:10.0-base
```

این نتیجه نشان داد:

* دسترسی Runner به Registry برقرار است.
* Authentication و Network مشکلی ندارند.
* ایمیج و Layerهای آن قابل دریافت هستند.
* مشکل اصلی به Cache یا Metadata داخلی BuildKit مربوط است.

---

## علت اصلی

<p dir="rtl" align="right"> BuildKit یک نسخه ناسالم یا ناسازگار از Metadata مربوط به Manifest ایمیج پایه را در Cache نگهداری کرده بود.</p>

در زمان Build، BuildKit اندازه Manifest دریافت‌شده را با مقدار ذخیره‌شده در Descriptor مقایسه می‌کرد و به اختلاف زیر می‌رسید:

```text
1630 != 566
```

با وجود اینکه `docker pull` معمولی موفق بود، BuildKit همچنان از Metadata خراب یا قدیمی خود استفاده می‌کرد و Build شکست می‌خورد.

---

## راه‌حل نهایی

دستورهای زیر روی خود سرور GitLab Runner اجرا شدند، نه داخل کانتینر `gr`.

### 1. پاک‌سازی Cache مربوط به Docker Builder و BuildKit

```bash
docker builder prune -af
docker buildx prune -af
```

در این محیط، به دلیل استفاده از Driver نوع `docker`، دستور اصلی و مؤثر این بود:

```bash
docker builder prune -af
```

### 2. حذف نسخه Local ایمیج پایه

```bash
docker image rm -f dock.uself.org/dotnet/b2b-aspnet:10.0-base
```

### 3. Pull مجدد ایمیج پایه

```bash
docker pull dock.uself.org/dotnet/b2b-aspnet:10.0-base
```

### 4. Restart کردن کانتینر GitLab Runner

```bash
docker restart gr
```

### 5. اجرای مجدد Pipeline

پس از انجام مراحل بالا، Pipeline مجدداً اجرا شد و Build با موفقیت انجام شد.

---

## دستورات کامل راه‌حل

```bash
docker builder prune -af

docker buildx prune -af

docker image rm -f dock.uself.org/dotnet/b2b-aspnet:10.0-base

docker pull dock.uself.org/dotnet/b2b-aspnet:10.0-base

docker restart gr
```

سپس Pipeline از داخل GitLab مجدداً Retry شد.

---

## چرا دستورات روی Host اجرا شدند؟

با بررسی Mountهای کانتینر Runner مشخص شد Docker Socket میزبان به کانتینر متصل است:

```bash
docker inspect gr --format '{{json .Mounts}}' | jq
```

بخش مهم خروجی:

```json
{
  "Type": "bind",
  "Source": "/var/run/docker.sock",
  "Destination": "/var/run/docker.sock",
  "Mode": "rw",
  "RW": true
}
```

در نتیجه Docker CLI داخل Runner به Docker daemon میزبان متصل بود.

بنابراین عملیات زیر باید روی Host انجام می‌شد:

* پاک‌سازی Builder Cache
* حذف Local Image
* Pull مجدد Image
* بررسی Buildx
* بررسی Containerهای BuildKit

ورود به کانتینر `gr` برای اجرای این دستورات ضروری نبود.

---

## بررسی نوع Buildx

برای مشاهده Builder فعال از دستور زیر استفاده شد:

```bash
docker buildx ls
```

خروجی:

```text
NAME/NODE     DRIVER/ENDPOINT   STATUS    BUILDKIT
default*      docker
 \_ default    \_ default       running   v0.20.2
```

Driver نوع `docker` نشان می‌دهد BuildKit از Docker daemon اصلی استفاده می‌کند.

اگر Driver از نوع زیر بود:

```text
docker-container
```

لازم بود Container مربوط به BuildKit نیز بررسی یا حذف شود:

```bash
docker ps -a --filter name=buildkit
```

اما در این Incident چنین Container مجزایی وجود نداشت.

---

## نکات عیب‌یابی

### بررسی دسترسی مستقیم به Base Image

```bash
docker pull dock.uself.org/dotnet/b2b-aspnet:10.0-base
```

اگر این دستور نیز خطا بدهد، باید موارد زیر بررسی شوند:

* وضعیت Registry
* Authentication
* Proxy یا Load Balancer جلوی Registry
* خراب بودن Manifest
* Push ناقص Base Image
* Replication یا Storage مربوط به Registry

### بررسی Docker Socket رانر

```bash
docker inspect gr --format '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}'
```

خروجی مورد انتظار:

```text
/var/run/docker.sock -> /var/run/docker.sock
```

### بررسی Builder فعال

```bash
docker buildx ls
```

### مشاهده تنظیمات Runner

```bash
docker exec gr cat /etc/gitlab-runner/config.toml
```

یا از روی Host:

```bash
cat /srv/services/gitlab-runner/config.toml
```

---

## نکات پیشگیرانه

### از Overwrite مکرر Base Image Tag جلوگیری شود

به‌جای استفاده دائمی از یک Tag قابل تغییر مانند:

```text
10.0-base
```

بهتر است Tag نسخه‌دار و Immutable استفاده شود:

```text
10.0-base-1
10.0-base-20260714
10.0.0-base
```

### Cache فقط هنگام بروز مشکل پاک شود

اجرای دائمی دستور زیر در هر Pipeline توصیه نمی‌شود:

```bash
docker builder prune -af
```

زیرا باعث حذف Cache و افزایش زمان Build می‌شود.

### Pull ایمیج در مرحله عیب‌یابی داخل Job

برای تشخیص تفاوت محیط Host و محیط Job می‌توان موقتاً این دستورات را به Job اضافه کرد:

```yaml
before_script:
  - echo "DOCKER_HOST=$DOCKER_HOST"
  - docker version
  - docker info
  - docker buildx ls
  - docker pull dock.uself.org/dotnet/b2b-aspnet:10.0-base
```

پس از پایان عیب‌یابی بهتر است دستورات Debug حذف شوند.

---

## نتیجه نهایی

مشکل از Network، Credential، Dockerfile یا خود GitLab Runner نبود.

علت اصلی، Cache یا Metadata ناسالم BuildKit برای Manifest ایمیج پایه بود.

با انجام اقدامات زیر مشکل رفع شد:

1. پاک‌سازی Cache مربوط به Docker Builder و BuildKit
2. حذف Local Image
3. Pull مجدد Base Image
4. Restart کردن GitLab Runner
5. Retry کردن Pipeline
   ::: 
