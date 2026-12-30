# CatCoreDevs-Ent/.github

Org'un ortak GitHub ayarları. `profile/README.md` org sayfasında görünür.

## Ortak imaj hattı: `.github/workflows/build-image.yml`

Reusable workflow (`workflow_call`). Uygulama repoları commit SHA'sıyla sabitleyerek çağırır; hazır şablon
`workflow-templates/app-ci.yml` (Actions → New workflow → "CatCore uygulama CI'ı"). Bir repodan çok imaj:
[tek derleme, çok imaj](#tek-derleme-çok-imaj-githubworkflowsbuild-imagesyml-v180).

```
gitleaks → test (runner komutu ya da Dockerfile'ın test aşaması) → build (uzak BuildKit)
  → registry'ye ETİKETSİZ push (digest) → Trivy → cosign imza + CycloneDX SBOM (attest) → etiket sha-<12>
```

- Sadece varsayılan dala push'ta ve elle çalıştırmada yayımlar; PR'da ve diğer dallarda test + build.
- Etiket en son konur: taranmamış, imzasız ya da düzeltmesi olan kritik açığı bulunan digest etiket almaz ve
  dağıtıma gidemez (dağıtım yalnızca `sha-*` etiketlerini izler). İstisna: repo kökünde gerekçeli `.trivyignore`.
- İmza anahtarlı (cosign), şeffaflık kaydına yazılmaz; imza ve SBOM OCI 1.1 referrer'ı olarak imajın yanında durur.
  Doğrulama: `cosign verify --key cosign.pub --insecure-ignore-tlog <imaj>` (açık anahtar platform reposunda).
- Etiketten sonra Kargo'ya tek istek gider, yeni imaj aralıklı tarama beklenmeden bulunur (v1.9.0). Adres runner'ın
  ortamından gelir; yoksa adım atlanır, hata işi düşürmez. Çağırandan izin ya da sır istemez.
- Yalnızca org'un özel repolarında çalışır (self-hosted runner `catcore-arc`); herkese açık repodan çağrılırsa iş
  reddedilir. Kimlikler runner'ın ortamından gelir, çağıranın secret vermesi gerekmez.
- Araçlar (cosign, Trivy, crane, gitleaks) sabit sürüm ve sha256 ile indirilir; action'lar commit SHA'sıyla sabit.

### Registry kimliği: `registry-oidc` (v1.7.0)

`true` ise hat Zot'a runner'ın ortak kimliği yerine işin kısa ömürlü GitHub OIDC jetonuyla yazar. Zot'ta
`<uygulama>/**` kuralı o repoya açılmış olmalı (platform işi). Verilmezse hiçbir şey değişmez.

```yaml
jobs:
  image:
    permissions:
      contents: read
      id-token: write
    uses: CatCoreDevs-Ent/.github/.github/workflows/build-image.yml@<commit-sha> # v1.7.0
    with:
      image: <uygulama>/<bileşen>
      registry-oidc: true
```

### Önbellek (v1.6.0)

Yayımlayan derleme önbellekten hiçbir şey okumaz: `--no-cache` ve her çalıştırmaya özgü `--mount=type=cache` ad alanı.
Zot'taki `cache/**` artık okunmaz ve yazılmaz. Dal derlemeleri yalnızca buildkitd'nin yerel önbelleğini kullanır.

- **Bedel:** her yayın soğuk derlenir. `test-target` varsa ortak katmanlar ve indirmeler iki kez koşar (bağ aynı derlemenin
  adımları arasında çalışır, test ve build arasında taşınmaz). `timeout-minutes` buna göre verilir.
- İmaj içeriği değişmez; istisna `hostname` / `uname -n` okuyan `RUN`.
- `build-args`'ta `BUILDKIT_CACHE_MOUNT_NS` ya da `BUILDKIT_SANDBOX_HOSTNAME` verilirse yok sayılır (uyarı).

| Girdi | Varsayılan | |
|---|---|---|
| `image` | (zorunlu) | `<uygulama>/<bileşen>` |
| `context`, `dockerfile`, `target` | `.`, `<context>/Dockerfile`, son aşama | |
| `platform` | `linux/amd64` | tek platform |
| `build-args` | | satır başına `KEY=VALUE` (sır değil) |
| `test-command` / `test-target` | | runner'da komut / BuildKit'te Dockerfile aşaması |
| `trivy-severity` | `CRITICAL` | ya da `HIGH,CRITICAL` |
| `push` | `true` | `false`: hiç yayımlama |
| `timeout-minutes` | `60` | |
| `private-repos` | | git bağımlılığı olarak okunan özel repolar (virgül ya da satırla, sahipsiz: `ccp-sdk`); BuildKit'te `id=github_token` ve `id=git_config` (v1.4.0) |
| `private-go-repos` | | `private-repos`'un eski adı (v1.3.0, Go modülleri); ikisi birleşir |
| `created-from-commit` | `false` | `true`: imajın `created` zamanı commit zamanı (`SOURCE_DATE_EPOCH`, v1.4.0); bedeli aşağıda |
| `registry-oidc` | `false` | Zot'a işin GitHub OIDC jetonuyla yaz (çağıran işte `id-token: write`) |
| `npm-github-packages` | `false` | `true`: GitHub Packages (npm) için işin `GITHUB_TOKEN`'ı; BuildKit'te `id=npm_token` |

Çıktılar: `image`, `digest`, `tag`. Reusable workflow `secrets:` almaz; çağıranın secret vermesi gerekmez.

### Özel bağımlılıklar (git bağımlılıkları, Go modülü, GitHub Packages)

Girdi verilmezse hiçbir şey değişmez. Verilirse:

- **Git bağımlılıkları (`private-repos`; eski adı `private-go-repos`, ikisi birleşir):** `catcore-ci-deps` GitHub
  App'inin kimliği (App ID + özel anahtar) runner pod'unda (`CI_DEPS_APP_DIR`, infra: OpenTofu `ci_deps_github_app` →
  `arc-runners/github-app-ci-deps`), zot-ci ve cosign gibi. Adım içinde App anahtarıyla JWT (9 dk) imzalanır, org
  kurulumundan **yalnızca istenen repolara `contents: read`** kurulum token'ı alınır (ömrü en çok 1 saat) ve build
  biter bitmez iptal edilir. App yalnızca seçili repolara kurulu (`catcore-sdk`, `ccp-kit`, `ccp-sdk`), tek izni
  Contents: Read-only. Kurulumda olmayan bir repo istenirse adım GitHub'ın mesajıyla (HTTP 422) düşer.
- **`git_config` sırrı (v1.4.0):** token **içermeyen** hazır git ayarı. `GIT_CONFIG_GLOBAL=/run/secrets/git_config`
  ile pnpm, cargo ve go aynı satırla çalışır:
  - kimlik yardımcısı yalnızca `https://github.com/CatCoreDevs-Ent/…` yollarında ve yalnızca `get`'te yanıt verir;
    token'ı o anda `/run/secrets/github_token`'dan okur (başka yere bağladıysan `GITHUB_TOKEN_FILE=<yol>`). Token
    URL'ye, komut argümanına, `.git/config`'e ve git'in hata iletilerine girmez (BuildKit'in build geçmişi RUN
    log'larını maskesiz saklar);
  - `ssh://git@github.com/CatCoreDevs-Ent/…`, `git+ssh://…` ve `git@github.com:CatCoreDevs-Ent/…` adresleri
    https'e çevrilir (pnpm kilidindeki, Cargo'daki ssh adresleri de çalışır);
  - imajda git ≥ 2.26 gerekir (Debian bookworm 2.39 denendi).
- **npm (`npm-github-packages`):** işin `GITHUB_TOKEN`'ı. Bu workflow workflow düzeyinde `permissions` tanımlamaz: token
  çağıran işin izinleriyle gelir. İzni çağıran verir (`packages: read`); burada istenseydi izni vermeyen her çağıran
  başlamadan düşerdi. Paketin çağıran repoya Read erişimi olmalı (paket → Package settings → Manage Actions access).
- Token'lar `--secret id=…,src=…` ile yalnızca BuildKit'in `RUN --mount=type=secret` adımlarına gider: build-arg'a,
  log'a (maskeli, hiç basılmaz), cache export'a ve imaj katmanına girmez. Runner'da `0600` dosyada durur, `test-command`
  adımından sonra yazılır (o adım görmez), build biter bitmez silinir. `test-target` aşaması (BuildKit) da alır.
- Eksik kimlik açık hata verir: `private-repos` verildi ama runner'da App kimliği yoksa iş ilk adımda düşer; App
  repoya kurulu değilse token adımı GitHub'ın mesajıyla düşer.
- Token'ı katmana yazmak Dockerfile'ın elindedir: secret'ı yalnızca `RUN --mount=type=secret` ile kullan, dosyaya
  (`.npmrc`, `.netrc`, `.gitconfig`) ya da `ENV`'e yazma. RUN root değilse mount'a `uid=<n>` ver (varsayılan 0400
  root). İndirmeyi Dockerfile'ın başında yap: token en çok 1 saat geçerli.
- **Kabul edilen risk:** `catcore-arc`'ta koşan her org reposu (yalnızca özel repolar) bu App token'ını üretebilir;
  yetkisi `catcore-sdk`, `ccp-kit` ve `ccp-sdk`'yı okumak. Zot'a push ve cosign imzası gibi ortak CI kimliğiyle aynı
  sınıf. Yayımlayan derleme önbellek okumaz (yukarıda).

Çağıran (iş düzeyinde izinler; `secrets` yok):

```yaml
jobs:
  image:
    permissions:
      contents: read
      packages: read            # yalnızca npm-github-packages için
    uses: CatCoreDevs-Ent/.github/.github/workflows/build-image.yml@<commit-sha> # v1.6.0
    with:
      image: urun/api
      private-repos: catcore-sdk      # ya da ccp-sdk, ccp-kit (virgülle)
      npm-github-packages: true
```

Git bağımlılığı (pnpm, `git_config` ile; `required=true`: secret gelmezse build `secret … not found` ile düşer):

```dockerfile
# Derleme aşamasında git gerekir (apt-get install git); runtime aşamasına geçmez.
RUN --mount=type=cache,id=<uygulama>-pnpm,target=/pnpm-store,sharing=locked \
    --mount=type=secret,id=github_token,required=true \
    --mount=type=secret,id=git_config,required=true \
    GIT_CONFIG_GLOBAL=/run/secrets/git_config GIT_TERMINAL_PROMPT=0 \
    pnpm install --frozen-lockfile --store-dir /pnpm-store
```

`package.json`: `"@ccp/sdk": "git+ssh://git@github.com/CatCoreDevs-Ent/ccp-sdk.git#v0.N.0"` (alt dizin:
`#v0.N.0&path:/<dizin>`). `pnpm-lock.yaml`'da çözüm `type: git` olmalı (`resolution: {commit: …, repo: …, type:
git}`); `tarball: https://codeload.github.com/…` olursa build kırılır, codeload'a kimlik gitmez.

Cargo (`.cargo/config.toml` `[net] git-fetch-with-cli = true` ya da ortamda `CARGO_NET_GIT_FETCH_WITH_CLI=true`):

```dockerfile
RUN --mount=type=cache,id=<uygulama>-cargo-registry,target=/usr/local/cargo/registry,sharing=locked \
    --mount=type=cache,id=<uygulama>-cargo-git,target=/usr/local/cargo/git,sharing=locked \
    --mount=type=secret,id=github_token,required=true \
    --mount=type=secret,id=git_config,required=true \
    GIT_CONFIG_GLOBAL=/run/secrets/git_config GIT_TERMINAL_PROMPT=0 CARGO_NET_GIT_FETCH_WITH_CLI=true \
    cargo fetch --locked
```

Go modülü `git_config` ile (`GIT_CONFIG_GLOBAL=/run/secrets/git_config GOPRIVATE=github.com/CatCoreDevs-Ent/* go mod
download`) ya da aşağıdaki v1.3.0 örneğiyle çalışır; ikisi de desteklenir.

v1.3.0 örnekleri (`# syntax=docker/dockerfile:1`; `env=` için Dockerfile 1.10+). Token yalnızca o `RUN`'ın ortamında,
hiçbir dosyaya yazılmaz:

```dockerfile
# Go: git, CatCoreDevs-Ent URL'lerini token'lı adrese çevirir (yalnızca bu süreçte; Go'nun vcs önbelleğine girmez).
RUN --mount=type=secret,id=github_token,env=GITHUB_TOKEN,required=true \
    GIT_CONFIG_COUNT=1 \
    GIT_CONFIG_KEY_0="url.https://x-access-token:${GITHUB_TOKEN}@github.com/CatCoreDevs-Ent/.insteadOf" \
    GIT_CONFIG_VALUE_0="https://github.com/CatCoreDevs-Ent/" \
    GOPRIVATE=github.com/CatCoreDevs-Ent/* \
    go mod download

# npm (pnpm): geçici .npmrc tmpfs'te ve token'ı değil ${NPM_TOKEN} referansını taşır.
RUN --mount=type=secret,id=npm_token,env=NPM_TOKEN,required=true \
    --mount=type=tmpfs,target=/run/npmrc \
    printf '%s\n' '@catcoredevs-ent:registry=https://npm.pkg.github.com' \
                  '//npm.pkg.github.com/:_authToken=${NPM_TOKEN}' >/run/npmrc/.npmrc && \
    NPM_CONFIG_USERCONFIG=/run/npmrc/.npmrc pnpm install --frozen-lockfile
```

Repodaki `.npmrc` zaten `//npm.pkg.github.com/:_authToken=${NPM_TOKEN}` biçimindeyse tmpfs'e gerek yok:
`RUN --mount=type=secret,id=npm_token,env=NPM_TOKEN,required=true pnpm install --frozen-lockfile`.
`required=true`: secret gelmezse build `secret … not found` ile düşer (boş token'la sessizce devam etmez).

### İmajın yaratılış zamanı (`created-from-commit`)

`true` verilirse checkout'tan sonra `SOURCE_DATE_EPOCH = git log -1 --format=%ct` ayarlanır; BuildKit imaj
config'inin ve geçmişinin `created` alanını commit zamanına eşitler (dosya zamanları değişmez). Kargo'nun NewestBuild
sırası böylece build sırasını değil commit sırasını izler.

- **Bedel:** BuildKit epoch'u `WORKDIR`'ın oluşturma işlemine yazar: ilk `WORKDIR`'dan sonraki katmanlar her
  commit'te önbelleksiz koşar.
- Committer zamanı eski bir commit (eski dalın fast-forward'ı) ya da geçişteki ilk build, önceki imajın build
  zamanlı `created`'ından eski görünebilir; o zaman Kargo yeni Freight çıkarmaz.
- `ARG SOURCE_DATE_EPOCH` diyen Dockerfile değeri RUN ortamında da görür; demeyen görmez.

## Tek derleme, çok imaj: `.github/workflows/build-images.yml` (v1.8.0)

Aynı Dockerfile'dan birden çok imaj çıkaran repolar için: ortak derleme aşaması bir kez koşar, bütün imajlar tek işte
yayımlanır. `build-image.yml` tek imajlı yol olarak aynen kalır.

```yaml
jobs:
  images:
    uses: CatCoreDevs-Ent/.github/.github/workflows/build-images.yml@<commit-sha> # v1.9.0
    with:
      dockerfile: Dockerfile
      test-target: test
      # imaj          Dockerfile aşaması   [CRITICAL | HIGH,CRITICAL]
      images: |
        shop/api      api
        shop/worker   worker
        shop/web      web                  HIGH,CRITICAL
```

```
gitleaks → TEK docker buildx bake (test aşaması + bütün imajlar) → etiketsiz push
  → imaj başına, 4'ü aynı anda: Trivy → cosign imza + SBOM → doğrulama → etiket sha-<12>
```

- **Düşen imaj:** derleme ya da test düşerse hiçbir imaj etiketlenmez. Bir imaj taramada ya da imzada düşerse yalnız o
  etiketlenmez, ötekiler yayımlanır, iş kırmızı biter; özetteki tablo her imajın sonucunu yazar.
- **Yeniden çalıştırma:** yalnız etiketi eksik imajlar derlenir, var olan etiket taşınmaz. Registry'ye ulaşılamazsa iş durur.
- **Kargo'ya haber:** bütün imajlar bittikten sonra uygulama (`shop/…`) başına tek istek; yalnız bu çalıştırmada `sha-` alan
  uygulama için. `release: false` koşusunda ve bir imajı düşen uygulamada gitmez, orada aralıklı tarama geçerlidir.
- **Önceden hazırlama:** `release: false` ile imajlar derlenir, taranır, imzalanır ve `hazir-<12>` etiketi alır; dağıtım yalnız
  `sha-<12>`'yi izlediği için hiçbir ortama gitmez. Aşağıda.
- **Girdiler** `build-image.yml` ile aynı anlamda: `context`, `dockerfile`, `platform`, `build-args`, `test-target`, `push`,
  `timeout-minutes`, `private-repos`, `created-from-commit`, `registry-oidc`, `npm-github-packages`. `test-command` yok.
  Ek girdiler: `release` (varsayılan `true`), `affected-command`, `affected-all`. Çıktılar: `images` (JSON: `[{image, digest, tag}]`) ve `tag`.
- **`build-args` ortaktır, imaj başına verilemez:** ortak aşama ancak bütün hedeflerde aynıysa bir kez koşar. İmajlar arası
  fark Dockerfile aşamasında olur (`FROM runtime AS api` / `COPY --from=build /out/api …`).
- **`registry-oidc`:** Zot kuralı iş akışının adını da denetler; `build-images.yml` için ayrıca açılmalı (platform işi).
- **BuildKit yükü:** `bake` birbirinden bağımsız aşamaların hepsini aynı anda başlatır. Ağır işi tek ortak `RUN`'da topla;
  imaj başına ağır bir aşama kalıyorsa aynı anda koşanı kilitli önbellek bağıyla sınırla (aynı `id` = aynı sıra):

```dockerfile
FROM install AS build-api
RUN --mount=type=cache,id=sira-1,target=/sira,sharing=locked  <ağır komut>
FROM install AS build-web
RUN --mount=type=cache,id=sira-2,target=/sira,sharing=locked  <ağır komut>
```

### Yalnız değişen imajlar (`affected-command`, v1.9.0)

```yaml
    with:
      affected-command: python3 ci/affected.py
      images: |
        shop/api      api
        shop/worker   worker
```

1. Hat tam git geçmişiyle checkout eder ve her imajın **tabanını** bulur: Kargo'nun (NewestBuild) seçeceği imajın commit'i, yani
   kayıttaki `sha-<12>` etiketlerinden `created`'ı en yeni olan (`hazir-` sayılmaz). O commit `HEAD`'in geçmişinde değilse taban
   yoktur; eski bir etikete düşülmez.
2. Komut repo kökünde koşar. `BASES_FILE` tabanları gösterir: `{"shop/api": "<40 haneli commit>"}`; tabanı olmayan imaj
   dosyada yoktur. Etkilenenleri stdout'a yazar (günlük için stderr): `[{"app": "shop", "component": "api", "package": "api-service"}]`.
3. Yalnız o imajlar derlenir; aşama ve seviye `images` satırından gelir. Paketler boşlukla ayrılıp `PACKAGES` build-arg'ı olur.
   `[]` ise özet "Değişen yok" der, iş yeşil biter. Değişmeyen imaj yeni etiket almaz, eski `sha-` etiketiyle kalır.

- **Tabanı olmayan imaj** komut ne derse desin derlenir. Komut onu listelemezse paketi bilinmez: `PACKAGES` hiç verilmez, uyarı
  basılır. Dockerfile `PACKAGES` boşken **bütün** paketleri derlemeli.
- **Hepsini derle:** `affected-all: true` ile komut koşmaz, bütün imajlar derlenir; bu commit'in etiketi olan yine atlanır.
  Çağıran, elle tetikte varsayılanı `false` olan bir girdi açıp buraya bağlar.
- **Tek bileşenli repo** da değişmeyeni atlamak istiyorsa bu yolu tek satırlık `images` ile çağırır: `build-image.yml`'de
  `affected-command` yok, taban bulma ve çıktı denetimi iki ayrı yerde yaşamasın.
- `images` listesinde olmayan imaj uyarıyla atlanır. Komut hata verir ya da çıktısı bozuk olursa iş durur.
- Komut temiz ortamla koşar: jeton, kimlik yolu ve `GITHUB_ENV`/`GITHUB_OUTPUT` geçmez. Runner'da `python3` (3.12), `jq` ve
  `git` var; Node ve Rust (`cargo`) yok.
- Tam geçmiş `.git`'i büyütür: `.dockerignore`'da `.git` olmalı.

### Önce hazırla, sonra yayımla (`release`)

```yaml
on:
  workflow_dispatch:
    inputs:
      release:
        description: "Yayımla (sha-). Kapalıyken yalnız hazırlar (hazir-)"
        type: boolean
        default: false
jobs:
  images:
    uses: CatCoreDevs-Ent/.github/.github/workflows/build-images.yml@<commit-sha> # v1.9.0
    with:
      release: ${{ inputs.release }}
      created-from-commit: true
      images: |
        shop/api      api
        shop/worker   worker
```

1. `release: false`: derle → tara → imzala → `hazir-<12>`.
2. **Aynı commit'te** `release: true`: derleme yok. Her imajın imzası, tarama kapısı, SBOM'u ve commit'i doğrulanır, aynı digest'e
   `sha-<12>` eklenir. Hazırı olmayan imaj normal yoldan derlenir.

- Doğrulanmayan hazır imaj `sha-` almaz ve yeniden derlenmez; iş kırmızı biter. Kapı seviyesi imzanın notundadır
  (`trivy-kapisi`): `CRITICAL` ile hazırlanan imaj `HIGH,CRITICAL` isteyen yayından geçmez.
- **Dal ilerlediyse** yayın yeni commit'i görür: hazır imajlar kullanılmaz, yeni commit baştan derlenip yayımlanır. Hazırlıkla
  yayın arasında varsayılan dala birleştirme yapma.
- Yayında yeniden taranmaz: hazırlıktan sonra çıkan açıkları bu adım görmez.
- **Kargo sırası bozulmaz:** NewestBuild imajın `created` zamanına bakar, etiketin ne zaman konduğuna değil; `created`
  değişmez. Aynı repoda `created`'ı daha yeni bir `sha-` imajı varsa sonradan yayımlanan eski imaj seçilmez.
  `created-from-commit: true` kullan: sıra derleme zamanını değil commit zamanını izler.
