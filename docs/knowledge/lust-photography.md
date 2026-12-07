# Lust Photography: სესიის შეჯამება

## 0. პროექტის ბარათი

- **Repo:** `easyvibesuxui-sketch/LustPhotography` (GitHub).
- **ბრენჩები:** გამოიყენებოდა მხოლოდ ერთი, `claude/sharp-albattani-fiz6yp`. ის არის ერთადერთი და ყველაზე ახალი ბრენჩი (remote-ზეც, GitHub-ის default branch-იც ეს არის). `main` არ არსებობს.
- **Pull request-ები:** ღია ან დახურული PR არ არის (GitHub API-მ ცარიელი სია დააბრუნა).
- **ლაივ ბმულები:**
  - https://lustyphotography.com და https://www.lustyphotography.com (Cloudflare Worker custom domain).
  - https://lust-photography.khomerik-nod.workers.dev (იგივე Worker, workers.dev მისამართი).
  - Netlify: პროექტის დასაწყისში იყო Netlify-ის კონფიგი (commit `2b41ffb`), მოგვიანებით Cloudflare-ზე გადავიდა. `netlify.toml` აღარ არსებობს. ძველი Netlify საიტის მისამართი და სტატუსი: უცნობია.
  - Figma: არ გამოყენებულა (უცნობია / არ არსებობს).
- **Tech stack:**
  - Next.js 16 (App Router, `output: export`, სტატიკური ექსპორტი `out/`-ში), React 19, TypeScript, Tailwind CSS 4, `motion` (motion/react) და `lenis` (smooth scroll).
  - Cloudflare Worker (`worker/index.ts`), D1 ბაზა `lust-db`, R2 bucket `lust-media`. Deploy-ს აკეთებს `wrangler`.
  - მედიის დამუშავება ხდება Python-ით (Pillow, imageio_ffmpeg/ffmpeg).
- **ბრძანებები:**
  ```bash
  npm ci
  npm run dev                 # http://localhost:3000 (მედია ლოკალურად public/media-დან, თუ არის)
  npm run lint                # = tsc --noEmit (ტესტები არ არსებობს)
  npx tsc --noEmit -p worker  # Worker-ის ტიპები
  npm run build               # სტატიკური ექსპორტი out/-ში
  npm run deploy:cf           # NEXT_PUBLIC_MEDIA_BASE=/media next build && rm -rf out/media && scripts/sync-site.sh && wrangler deploy
  python3 scripts/gen-dims.py # მედიის ზომები → src/lib/dims.ts (ყოველი მედიის დამატება/წაშლის შემდეგ)
  ```
  - Deploy-სთვის საჭიროა `CLOUDFLARE_API_TOKEN` და `CLOUDFLARE_ACCOUNT_ID` გარემოს ცვლადები. Claude Code-ის cloud გარემოში ტოკენს network proxy ამატებს (environment secret). ამიტომ `CLOUDFLARE_API_TOKEN`-ს ნებისმიერი placeholder მნიშვნელობა ეძლევა, მაგალითად `placeholder-injected-by-proxy`. რეალური ტოკენი repo-ში ან ჩატში არასდროს იწერება.
  - ავტომატური ტესტები არ არის. შემოწმება ხდება `tsc`-ით, build-ით და ლაივზე `curl`-ით (HTTP სტატუსები).

## 1. მიზანი: რას ვაკეთებდით და რატომ

- **რა არის:** Lust Photography (სლოგანი "La Dolce Lussuria") არის ზრდასრულთა (18+) საიტი AI-ით გენერირებული ეროტიკული სურათების, short-ებისა (ვერტიკალური რილსი) და ფილმების (ჰორიზონტალური) საჩვენებლად.
- **სტილი:** იტალიური/ტოსკანური რეტრო, მუქი მწვანე, "old money", პრემიუმ UI, ანალოგური ფირის ესთეტიკა.
- **ბიზნეს მოდელი:** გამოწერის სამი დონე: Dolce Vita (უფასო), Boudoir და Privé (ფასიანი). დამატებით არის For Brands / For Creators განაცხადები.
- **ამ სესიის ძირითადი სამუშაო:**
  1. მომხმარებლის მიერ მოწოდებული მედიის პარტიების დამატება (Dropbox-იდან).
  2. ყველა სურათისა და ვიდეოს ცალ-ცალკე შემოწმება უსაფრთხოებაზე (არაფერი, რაც 18 წლამდე ადამიანს შეიძლება ჰგავდეს).
  3. ნავიგაციის და კოლექციების რეორგანიზაცია სცენების მიხედვით.
  4. საიტის გადატანა Cloudflare-ზე, საკუთარ დომენზე.
  5. სამოქმედო გეგმა, ატვირთვის სკრიპტის გასწორება, კონტენტის პოლიტიკა და იურიდიული გვერდები.

## 2. რა გაკეთდა

### ეკრანები და ფუნქციები
- **მთავარი გვერდი** (`src/app/page.tsx`): Hero სრულეკრანიანი ვიდეოთი, კატეგორიები, "now showing", Shorts rail, სურათები, კოლექციები, მუზები, Fantasies, For Brands, For Creators.
- **ძირითადი გვერდები:**

  | გვერდი | ფაილი |
  |---|---|
  | Images | `src/app/images` (გვერდებად დაყოფილი გალერეა) |
  | Shorts | `src/app/shorts` (feed) |
  | Films/Browse | `src/app/browse` |
  | Watch | `src/app/watch/[slug]` (breadcrumb, კოლექციის rail) |
  | Collections | `src/app/collections`, `src/app/collection/[slug]` |
  | Muses | `src/app/muses`, `src/app/muse/[slug]` |
  | Pricing | `src/app/pricing` |
  | Account | `src/app/account` |

- **იურიდიული გვერდები** (`src/app/legal/[slug]`, ტექსტი `src/lib/legal.ts`-ში):

  | გვერდი | slug |
  |---|---|
  | Terms & Conditions | `terms` |
  | Privacy | `privacy` |
  | Cookies | `cookies` |
  | Billing Support | `billing` |
  | Compliance Statement | `compliance` |
  | Complaints & Content Removal | `complaints` (+ ფორმა) |
  | Anti-Trafficking | `anti-trafficking` |

  ფუტერის ბმულები ამ გვერდებზე მიდის.
- **ნავიგაცია:**
  - `Breadcrumbs.tsx`;
  - `SubNav.tsx` (sticky სექციების ნავიგაცია, IntersectionObserver);
  - `PrevNext.tsx`;
  - Header-ში აქტიური სექციის მონიშვნა (`usePathname`).
- **18+ Age gate** (`AgeGate.tsx` + boot script `layout.tsx`-ში) ჩნდება ბრაუზერის ყოველ ახალ სესიაზე (`sessionStorage`, `lp-age`).
- **Soundtrack** (`Soundtrack.tsx`): ღილაკი header-ის ნავიგაციაშია, მუსიკა ერთხელ უკრავს (age gate-ის გავლის შემდეგ) და აქვს mute.
- **Veil (დაბინდვა):** ჩაკეტილი მასალა ჩანს ბლურ-პრევიუდ. Privé მომხმარებლისთვის veil საერთოდ ითიშება (`lp-prive` localStorage-ში).
- **ავტორიზაცია:** რეგისტრაცია და შესვლა (`/api/register`, `/api/login`, `/api/logout`, `/api/me`). ფორმებს აქვს double-submit-ისგან დაცვა (`src/lib/useSubmit.ts`).
- **მედია ყველგან ორიგინალი პროპორციით** ჩანს (`src/lib/dims.ts`).
- **Lightbox** (focus trap), `StillsGrid` (ჯერ ღია, მერე ჩაკეტილი, `page` prop), `FilteredStills`, `Player`, `ReelViewer`.
- **Favicon/app icon:** LP-ის ბეჭედი.
- **საჩივრის ფორმა** (`ReportForm.tsx`) აგზავნის `/api/report`-ზე და ინახება D1-ის `reports` ცხრილში.

### მნიშვნელოვანი ფაილები და საქაღალდეები

| Path | რა არის |
|---|---|
| `src/lib/data.ts` | მთელი კონტენტი: films, shorts, stills (`extraSeeds` row-ები), muses, categories, collections, packages |
| `src/lib/taxonomy.ts` | სცენა (setting) → collection, category, muse, outdoor, სათაურები. `VIDEO_SETTING`, `settingOf`, `nameFor` |
| `src/lib/scenes.ts` | გენერირებული `SCENE_OF` map: სურათის id → სცენა |
| `scripts/data/scenes.txt` | სცენების წყარო ("scene id id …") |
| `src/lib/tiers.ts` | დონეები/tier-ები, `VIDEO_LEVEL`, `POSTER_LEVEL`, `imageLevel`, `tierForMedia`. Worker-იც იყენებს |
| `src/lib/dims.ts` | მედიის ზომები (`scripts/gen-dims.py` აგენერირებს) |
| `src/lib/legal.ts` | იურიდიული გვერდების ტექსტი |
| `worker/index.ts` | Worker: საიტის სერვინგი R2-დან, API D1-ზე, tier-ით დაცული მედია |
| `worker/schema.sql` | D1-ის სქემა |
| `scripts/sync-site.sh` | `out/` ინკრემენტულად იტვირთება R2-ის `site/`-ში. ზედმეტი გვერდები იშლება (prune) |
| `scripts/r2-list.py` | R2 bucket-ის key-ების სია (Cloudflare API) |
| `scripts/media-manifest.txt` | ყველა მედია ფაილის სია (`img/…`, `vid/…`) |
| `scripts/upload-media.mjs`, `scripts/fetch-media.mjs` | მედიის ატვირთვა და ჩამოტვირთვა |
| `docs/CONTENT_POLICY.md` | კონტენტის წესები და ახალი პარტიის შემოწმების checklist |
| `public/media/` | ლოკალური მედია. **git-ში არ ინახება** (gitignored), მთავარი წყაროა R2 |

### ბოლო commit-ები (ახლიდან ძველისკენ)
```
11929c9 2026-11-07 Add legal pages (terms, privacy, cookies, billing, compliance, complaints, anti-trafficking) and report form
171a5af 2026-10-09 Prune removed pages on sync, add content policy, drop unused duplicate image
9aaaec2 2026-10-09 Remove two more borderline videos (Night Sheets, Dinner Laugh)
332b812 2026-10-09 Remove 14 videos where the model looks too young after a second review
229479d 2026-10-09 Remove 56 young-looking images from earlier batches after a second review
2d8e306 2026-10-09 Remove 71 young-looking images from the new batch after a second review
999f79e 2026-10-09 Add Dropbox batch: 368 images (724-1091), 25 shorts (n32-n56), cafe setting
b0d838e 2026-10-09 Serve the site on lustyphotography.com (and www) as Worker custom domains
fc2fe3f 2026-10-09 Show the age gate every browser session; serve the site from R2; add 4 stills
5ba1f73 2026-09-30 Add the Citroën still to Autostrada
9e1682b 2026-09-29 Add 100 stills, 3 shorts and an Autostrada, 1976 collection
dcef4b2 2026-09-29 No veil or click-to-reveal for Privé members
0c5bfe8          Site-wide wayfinding: breadcrumbs, sticky section nav, prev/next and active nav state
047cba7          Group everything by setting: real collections, muse profiles and categories
2fb6dd6          Frame every image and video at its original aspect ratio
```
სულ 45 commit-ია. პირველი არის `f9f738b` (2026-09-25).

### კონტენტის მდგომარეობა (ბოლო commit-ის მიხედვით)
- `extraSeeds`-ში 939 სურათის row-ია, plus ძველი `dolceSeeds`.
- 13 ფილმი, 45 short-ის row.
- მანიფესტში 1929 ფაილია, მათ შორის 59 mp4.
- ორ შემოწმებაზე ამოღებულია: 127 სურათი (71 ახალი პარტიიდან, 56 ძველიდან) და 16 ვიდეო (14 + Night Sheets + Dinner Laugh).

## 3. გადაწყვეტილებები და მიზეზები

### მომხმარებლის წესები და პრეფერენციები
- **პასუხის ენა:** მომხმარებელი ქართულად წერს, პასუხიც ქართულად უნდა იყოს. საიტის ტექსტი ინგლისურადაა.
- **ყოველი ცვლილება დაუყოვნებლივ ლაივზე:** "ყველა ცვლილება ეგრევე ლაივზე". ცვლილების შემდეგ deploy, ლაივზე შემოწმება, commit და push.
- **ხელს ნუ შეუშლი:** ზედმეტი კითხვები არ დაუსვა, იმოქმედე და შედეგი მოახსენე.
- **ყოველი ელემენტის ცალ-ცალკე განხილვა:** სერია მთლიანად არასდროს უარყო და არც მთლიანად მიიღო.
- **"რისკი არ გვინდა":** საეჭვო, ზღვრული შემთხვევა ამოიღე. მომხმარებელმა პირდაპირ დაადასტურა Night Sheets-ისა და Dinner Laugh-ის ამოღება.
- **ზედმეტი სიმკაცრე არ უნდა:** მანქანის ლოგოები (მაგ. Citroën) რჩება, ის სურათი ხელახლა დაემატა.
- **Hero:** სრულეკრანიანი ვიდეო ურჩევნია.
- **უსაფრთხოება:** ტოკენი ან პაროლი ჩატში არასდროს ითხოვება. credentials ინახება environment secret-ებში.

### კონტენტის გამოტოვების კრიტერიუმები (დეტალურად: `docs/CONTENT_POLICY.md`)
- ვინც 18 წლამდე შეიძლება ჩანდეს: ახალგაზრდული სახე, ბრეკეტები, სასკოლო სტილი.
- სკოლის ან გამოსაშვების კონტექსტი.
- ანიმე/მულტფილმის სტილის გოგოები.
- მძინარე ადამიანები.
- ფარული/voyeur კადრი, უცნობი დამკვირვებლები, ხანდაზმული კაცი ახალგაზრდულ ქალთან.
- სექს-სცენა, სადაც ქალი ახალგაზრდული ჩანს.
- რეალური სახელები (რეჟისორები, ცნობილი ადამიანები), რეალური ადამიანის მსგავსება.
- მოდის დიდი ბრენდის ბანერი ან ვიტრინა (მაგ. Balenciaga).
- საშინელება ან მონსტრები.
- პარკის სერიის ერთი მოდელი (შავთმიანი გოგო ოფისის პერანგში, სელფი სკამზე): ყველაზე ახალგაზრდული კადრები და ვიდეოები ამოღებულია, დანარჩენი დარჩა. მომხმარებელს ვკითხე, ამოვიღოთ თუ არა მთლიანად. **პასუხი უცნობია** (ღია კითხვა).

### ტექნიკური გადაწყვეტილებები
- **ჰოსტინგი:** Netlify-დან Cloudflare Worker-ზე გადავიდა. მიზეზი: ერთი Worker აერთიანებს სტატიკურ საიტს, ავტორიზაციას (D1) და tier-ით დაცულ მედიას (R2).
- **საიტი R2-იდან სერვინგდება (`site/` prefix), Workers Assets binding-ით არა.** მიზეზი: Workers asset upload-ი ამ გარემოდან ავტორიზაციის პრობლემის (401) გამო ბლოკავდა.
- **მედია git-ში არ ინახება:** მოცულობის გამო მხოლოდ R2-შია და `public/media` gitignored-ია.
- **Age gate სესიაზეა (`sessionStorage`), localStorage-ზე არა:** მომხმარებელს უნდოდა, რომ ყოველ ახალ ვიზიტზე ჩანდეს.
- **ყველაფერი სცენით (setting) ჯგუფდება:** სცენა თვითონ განსაზღვრავს კოლექციას, კატეგორიას და მუზას, ამიტომ კოლექცია ერთ "ამბავს" ჰყვება.
- **ავტომატური სათაურები:** placeholder სათაურები (", No. N"-ით დამთავრებული) ავტომატურად იცვლება სცენის სახელებით (`nameFor`).
- **`sync-site.sh` prune:**
  - წაშლილი გვერდები, მაგალითად `/watch/<slug>/`, ადრე ბმულით ისევ იხსნებოდა, ახლა ავტომატურად იშლება.
  - `_next/static` ინახება ძველი ბრაუზერებისთვის.
  - დაცვა: 150-ზე მეტ წაშლაზე სკრიპტი ჩერდება (`PRUNE_MAX`).
- **ორი SFW თიზერი (`vid/f02t.mp4`, `vid/f11t.mp4`) დატოვებულია:** `tiers.ts`-ში dolce-დაა, ამჟამად არსად ჩანს.
- **იურიდიული ტექსტი რეალობას ეყრდნობა:** ერთი cookie (`lp_session`), გარე ტრეკერები არ არის, ფონტები self-hosted-ია (next/font), ფასიანი წევრობა ჯერ არ იყიდება.

## 4. ტექნიკური დეტალები

### არქიტექტურა
- `next build` (static export) → `out/`.
- `scripts/sync-site.sh` → R2 `lust-media/site/…`.
- `wrangler deploy` → Worker `lust-photography`.
- Worker მარშრუტები:
  - `/api/*`: JSON API D1-ზე. POST მხოლოდ same-origin და `application/json`.
  - `/media/(img|vid)/…`: R2-იდან. ჯერ `tierForMedia` ამოწმებს საჭირო tier-ს. `.blur.webp` ყოველთვის საჯაროა. ჩაკეტილზე 401 (არ არის შესული) ან 403 (დონე არ ყოფნის).
  - ყველაფერი დანარჩენი: `site()` R2-იდან. დირექტორიაზე `index.html` (308 slash-ზე), თუ არ არის, `404.html`. html/txt იღებს `no-cache`, `_next/static` იღებს immutable cache-ს.

### D1 (`lust-db`) ცხრილები (`worker/schema.sql`)

| ცხრილი | რა ინახება |
|---|---|
| `users` | email, pass_hash (PBKDF2-SHA256, 100k iterations), salt, tier, created_at |
| `sessions` | token_hash, user_id, expires_at. Cookie `lp_session`: HttpOnly, Secure, SameSite=Lax, 30 დღე |
| `subscribers` | newsletter |
| `waitlist` | user_id, plan |
| `login_failures` | brute-force-ისგან დაცვა |
| `leads` | brand/creator განაცხადები |
| `reports` | kind, email, url, details, status (`new`), created_at |

- API endpoint-ები: `register`, `login`, `logout`, `me`, `subscribe`, `lead`, `waitlist`, `report`.
- Tier-ების ID-ები: `free` | `amante` | `maison` (+ `public`). UI-ში ჩანს Dolce Vita / Boudoir / Privé.
- Privé (maison) სატესტო ანგარიში არსებობს მფლობელისთვის, D1-ში ხელით დაყენებული. მონაცემები აქ არ იწერება.

### მედია
- **ID-ები:**
  - სურათი: `c###` / `b###` / `i###` (დონის მიხედვით), ფაილი `img/<id>.webp`. Boudoir/Privé სურათებს აქვს `img/<id>.blur.webp` თიზერიც.
  - ვიდეო: `nNN`, `sNN`, `dNN`, `fNN` (ფაილები `vid/<id>.mp4`, `.jpg` poster, `.blur.webp`).
- **შემდეგი თავისუფალი id:** სურათისთვის **1092**, ვიდეოსთვის **n57**. რიცხვები არ მეორდება, წაშლილი ID-ები არ გამოიყენება.
- **სურათის დამუშავება:**
  - webp, მაქს. 1400px, quality 80;
  - blur: 40px thumbnail, GaussianBlur 2.2, q60.
- **ვიდეოს დამუშავება:**
  - libx264, crf 27, `+faststart`, აუდიოს გარეშე;
  - poster `.jpg` (1 წამზე);
  - `.blur.webp`.
- **ახალი short-ის დამატება:**
  1. row `data.ts`-ის shorts მასივში;
  2. `VIDEO_LEVEL` და `POSTER_LEVEL` `tiers.ts`-ში;
  3. `VIDEO_SETTING` `taxonomy.ts`-ში;
  4. manifest;
  5. `gen-dims`.
- **დუბლიკატები:** ახალი ფაილები მოწმდება md5-ით, არსებულ მედიასთან შედარებით.
- **მედიის წაშლა:**
  1. row `data.ts`-იდან (ვიდეოსთვის `tiers.ts`/`taxonomy.ts`-იდანაც);
  2. `scenes.txt`, `scenes.ts`, `media-manifest.txt`;
  3. R2 (`wrangler r2 object delete lust-media/<key> --remote`);
  4. `gen-dims`, deploy (prune ავტომატურია).

### კომპონენტები (`src/components`)
- **ჩარჩოები და მედია:** `ArtFrame`, `Hero`, `Player`, `ReelViewer`, `ReelCard`/`FilmTile`, `ShortsFeed`, `ShortsRail`, `StillsGrid`, `ImagesGallery`, `Lightbox`, `Lock`.
- **ბარათები და გვერდის ნაწილები:** `CollectionTile`, `MuseCard`, `CategoryCard`, `PageHead`, `SectionHead`, `PosterTitle`.
- **ნავიგაცია:** `Breadcrumbs`, `SubNav`, `PrevNext`, `Header`, `Footer`.
- **გლობალური:** `AgeGate`, `Soundtrack`.
- **ფორმები და სექციები:** `NewsletterModal`, `Pricing`, `Fantasies`, `Brands`, `Creators`, `ReportForm`.
- **ანიმაცია და ეფექტები:** `Reveal`/`SplitText`, `Magnetic`, `Marquee`, `Cursor`, `SmoothScroll`, `FloatingCta`.
- **ფილტრები:** `TagFilter`, `FilteredStills`.

### Design tokens (`src/app/globals.css`)
- **ფერები:**

  | Token | Hex |
  |---|---|
  | forest | `#0e1a13` |
  | bottle | `#1a2e22` |
  | moss | `#3a5244` |
  | ivory | `#f1e8d6` |
  | parchment | `#d9cbb0` |
  | brass | `#b8925a` |
  | wine | `#9e3b2e` |
  | wine-hot | `#b5463a` |

  აქცენტები: limone, verde, rosa, lilla, cielo, aperol.
- **ფონტები:**
  - display: Instrument;
  - hero: DM Serif;
  - ui: Barlow;
  - sans: Roboto;
  - poster: Italiana;
  - script: Pinyon;
  - Bebas, Bodoni და სხვა.
- **კლასები:** `.btn`, `.btn-wine`, `.btn-brass`, `.label`, `.pill`, `.hairline`, `.gutter`, `.media`, `.art`.

### Storage (ბრაუზერში)
- `lp-age` (session): age gate გავლილია.
- `lp-sound`: soundtrack mute.
- `lp-veil`, `lp-prive`: veil-ის მდგომარეობა.
- `lp-modal` (session): newsletter pop-up ნანახია.

### ინტეგრაციები
- Cloudflare (Workers, D1, R2, custom domain). დომენი `lustyphotography.com` Cloudflare-ზეა ნაყიდი.
- მედია მომხმარებელი Dropbox-ის `scl` folder ბმულით აწვდის. `dl=1` მუშაობს, `/t/` transfer ბმული არ ჩამოიტვირთება.
- Instagram ბმული ფუტერში: `@classygreens_`.
- გადახდის სისტემა: არ არის.

## 5. რა დარჩა და ცნობილი პრობლემები

### დაუსრულებელი (სამოქმედო გეგმიდან)
- **შესრულებულია:**
  1. ატვირთვის სკრიპტის prune;
  2. კონტენტის პოლიტიკა;
  3. R2-ის გასუფთავება;
  4. იურიდიული გვერდები.
- **18+ შემოწმების გაძლიერება.** ზოგ ქვეყანაში (UK, FR, აშშ-ის ზოგი შტატი) მხოლოდ ღილაკი არ კმარა, რეალური ასაკის შემოწმება ან ამ ქვეყნების ბლოკირება სჭირდება. **ღია კითხვა მომხმარებელს: რომელ ქვეყნებს ვემსახურებით?**
- **გადახდის პროვაიდერი** (CCBill, Segpay ან Verotel; Stripe/PayPal ზრდასრულთა კონტენტს არ იღებს). გამოწერამ ავტომატურად უნდა შეცვალოს `users.tier`, ასევე უნდა მუშაობდეს გაუქმება და თანხის დაბრუნება. **ღია კითხვა: რომელი პროვაიდერი?** რეგისტრაცია მომხმარებელმა უნდა გაიაროს. შემდეგ მისი სახელი უნდა ჩაიწეროს Billing და Privacy გვერდებზე.
- **ოპერატორის მონაცემები** (კომპანია ან პირი, მისამართი, იურისდიქცია) იურიდიულ გვერდებზე. **უცნობია, მომხმარებელმა ჯერ არ მოგვაწოდა.** ტექსტს იურისტი უნდა გადახედოს გადახდების ჩართვამდე.
- **შეტყობინება ახალ საჩივარზე.** ამჟამად საჩივრები მხოლოდ D1-ის `reports` ცხრილში ჩანს, ადმინ პანელი ან email არ არის. **ღია კითხვა: შეტყობინება მეილზე? რომელ მისამართზე?**
- **იურიდიულ გვერდებზე ჩაწერილი ვალდებულებები:**
  - არასრულწლოვანის, რეალური ადამიანის ან ძალადობის შესახებ საჩივარზე მასალის ჩამოხსნა 24 საათში;
  - სხვა საჩივარზე პასუხი 7 დღეში;
  - პირადი მონაცემების მოთხოვნაზე პასუხი 1 თვეში;
  - დახურული ანგარიშის წაშლა 30 დღეში.

  ამის შესასრულებელი პროცესი ჯერ არ არსებობს.
- **გეგმის დანარჩენი პუნქტები:**
  - SEO (sitemap, meta, Search Console);
  - Cloudflare Web Analytics;
  - სოციალური მედია (მხოლოდ Dolce Vita);
  - კონტენტის რეგულარული რიტმი;
  - მეტი Dolce Vita short-ი;
  - მუზების სახეების მიხედვით გადანაწილება (ამჟამად ერთ მუზაზე სხვადასხვა სახეა);
  - D1-ის ბექაპი;
  - ავტომატური smoke test deploy-ის შემდეგ.

### ცნობილი პრობლემები და შეზღუდვები
- **ავტომატური ტესტები და CI არ არის.**
- **ენის გადამრთველი (EN/KA/IT) მხოლოდ UI-ია,** თარგმანები არ არის.
- **Pricing-ის ფასები (€0 / €9 / €19 თვეში) სანიმუშოა.** ფასიან გეგმაზე მხოლოდ waitlist-ში ჩაწერაა შესაძლებელი.
- **README.md ნაწილობრივ მოძველებულია:** ჯერ კიდევ წერს, რომ ფორმები backend-ის გარეშეა და legal გვერდები არ არის.
- **Workers Assets upload-ი ამ გარემოდან არ მუშაობდა (401).** ამიტომ საიტი R2-ით სერვინგდება. თუ ოდესმე Assets-ზე დაბრუნება მოინდომებთ, ჯერ ტოკენის უფლებები შეამოწმეთ.
- **ერთი მოდელის პარკის სერია:** ღია კითხვა მომხმარებელს (იხ. §3).
- **ფილმების `collection: "slow-burn"` ველი:** ზოგ ფილმზე არის, მაგრამ `slow-burn` კოლექციების სიაში აღარ ჩანს. როგორ მუშავდება: უცნობია / შესამოწმებელია.

## 6. ტერმინები და ბიზნეს-ლოგიკა

- **დონე (level),** კონტენტის თვისება:
  - `c` / dolce = **Dolce Vita**: ჩაცმული, საცურაო კოსტიუმი, SFW. ყველასთვის ღიაა.
  - `b` / boudoir = **Boudoir**: საცვალი, გამჭვირვალე, დაფარული ან ნაგულისხმევი სიშიშვლე.
  - `i` / prive = **Privé**: topless ან explicit.
- **Tier,** მნახველის თვისება:
  - `public` (არ არის შესული);
  - `free` (Dolce Vita ანგარიში);
  - `amante` (Boudoir);
  - `maison` (Privé).

  `LEVEL_TIER`: dolce→public, boudoir→amante, prive→maison.
- **Veil:** ჩაკეტილი მასალის ბლურ-პრევიუ. Privé-ს ის არ ჩანს.
- **Setting / სცენა:** სად არის გადაღებული კადრი. ის განსაზღვრავს კოლექციას, კატეგორიას, მუზას და სათაურს.
  - არსებული სცენები: dacha, kommunalka, library, interview, banya, spa, garage, kolkhoz, river, parco, piazza, promenade, beach, sea, lunapark, bus, climb, studio, ballet, villa, nonna, truck, storm, auto, cafe.
- **Collection:** სცენების ჯგუფი, რომელიც ერთ ამბავს ჰყვება. 15 კოლექციაა: soviet-village, kommunalka, river-at-dusk, kolkhoz-harvest, steam-and-linen, the-garage, park-bench, the-promenade, autostrada, storm-report, beach-days, luna-park, forest-climb, studio-sessions, la-dolce-vita.
- **Category:** განწყობა, მაგ. golden-hour, vintage-romance, linen-silk, villa-nights, riviera-summer, in-the-park, noir-italiano.
- **Muse:** AI-ით შექმნილი, ფიქტიური, ზრდასრული პერსონაჟი. სულ 12 მუზაა: livia-rinaldi, aurora-conti, serafina-bellini, mara-vale, giada-orsini, ottavia-neri, lucia-marchetti, beatrice-sole, daria-fiore, nives-castellani, elena-ambrosi, carlotta-reni.
- **Film:** ჰორიზონტალური, თავებიანი ვიდეო. **Short:** ვერტიკალური 9:16 რილსი. **Still:** სურათი.
- **Fantasies:** მნახველი წერს ფანტაზიას, რომელიც შეიძლება ფილმად იქცეს.
- **For Brands / For Creators:** B2B განაცხადები, ინახება `leads` ცხრილში.
- **კონტენტის მთავარი წესი:** ყველა პერსონაჟი ფიქტიური, AI-ით შექმნილი ზრდასრულია. ეჭვის შემთხვევაში მასალა არ ქვეყნდება.
