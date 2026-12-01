# AI Beauty Assistant — Персональды бьюти-ассистент мобильді қосымшасы

Бұл жоба жасанды интеллект (Computer Vision және ML) технологиялары негізінде пайдаланушының тері типі мен күйін талдап, жеке күтім құралдары мен макияж бойынша дербес ұсыныстар беретін мобильді қосымша болып табылады. Қосымша косметикалық өнімдерді таңдаудағы қателіктерді азайтып, күнделікті тері күтімі тәртібін (skincare routine) тиімді ұйымдастыруға арналған.


## Мақсаты
Пайдаланушының жеке ерекшеліктері мен бет терісінің жағдайын ЖИ-талдау арқылы анықтап, ғылыми негізделген персоналды бьюти-ұсыныстар ұсыну.

## Пайдаланушылар
* **Пайдаланушы (Клиент)** — бет терісін сканерлеп, жеке ұсыныстар мен өнімдер тізімін алатын тұлға.
* **Косметолог-сарапшы** — ЖИ ұсыныстарын тексеретін, өнімдер базасын толықтыратын және кеңес беретін маман.
* **Әкімші (Администратор)** — жүйе жұмысын, пайдаланушыларды және косметикалық өнімдер каталогын басқаратын тұлға.

## Талаптар
1. Пайдаланушы қосымшада тіркеліп, жеке бьюти-профилін (аты-жөні, email, туған жылы — `birth_year`, еске салу уақыты) толтырады.
2. Пайдаланушы смартфон камерасы арқылы бет терісін суретке түсіріп, ЖИ-талдауға жібереді.
3. Жүйе компьютерлік көру (Computer Vision) моделі арқылы тері типін, ылғалдылық деңгейін және мәселелерін (акне, пигментация, әжім) анықтайды.
4. Жүйе талдау нәтижесі бойынша пайдаланушыға сәйкес келетін күтім құралдары мен таңғы/кешкі күтім кестесін қалыптастырады.
5. Пайдаланушы косметикалық өнімнің штрих-кодын немесе құрамын сканерлеп, оның өз терісіне сәйкестігін тексереді.
6. Пайдаланушы ұнаған өнімдер мен күтім жоспарын «Таңдаулылар» бөліміне сақтайды және күтім уақыты туралы хабарлама алады.
7. Косметолог-сарапшы өнімдер базасындағы құрамдарды (ингредиенттерді) сипаттап, ұсыныс алгоритмдерін жаңартады.

## Құжаттама
* [Activity диаграмма: Бет терісін ЖИ-талдау және ұсыныс алу](docs/analysis/activity-skin-analysis.png)
* [Sequence диаграмма: Бет терісін ЖИ-талдау және ұсыныс алу](docs/analysis/sequence-skin-analysis.png)
* [DFD: Контекстік диаграмма](docs/analysis/dfd-context.png)
* [DFD: 0 деңгейі](docs/analysis/dfd-level0.png)
* [DFD: 1 деңгейі (2.0 «Бет терісін талдап, ұсыныс беру» процесі)](docs/analysis/dfd-level1.png)
* [ERD: деректер қорының моделі](docs/database/erd.png)
* [SQL схема, тестілік деректер және сұраныстар (schema.sql)](docs/database/schema.sql)
* [Сұраныстар нәтижесінің скриншоты](docs/database/query-results.png)
* 
### Модельдердің сәйкестігі

| DFD сыртқы объектісі | README пайдаланушысы | `users.role` |
|---|---|---|
| Пайдаланушы (Клиент) | Пайдаланушы (Клиент) | `client` |
| Косметолог-сарапшы | Косметолог-сарапшы | `expert` |
| Әкімші (Администратор) | Әкімші (Администратор) | `admin` |

| DFD қоймасы | ERD кестесі | SQL кестесі |
|---|---|---|
| D1 | users | `users` |
| D2 | skin_analyses | `skin_analyses` |
| D3 | recommendations | `recommendations` |
| D4 | products | `products` |
| D5 | ingredients | `ingredients` |
| D6 | favorites (M:N users — products) | `favorites` |
| D7 | product_ingredients (M:N products — ingredients) | `product_ingredients` |

DFD-дегі 2.0 процесі 12 аптадағы Sequence сценарийіне («Бет терісін ЖИ-талдау және ұсыныс алу») сәйкес келеді.
## Интерфейс


### Навигация және экран макеттері

- [Навигация диаграммасы](docs/ui/navigation.png) ([drawio](docs/ui/navigation.drawio))
- [01. Кіру / тіркелу экраны](docs/ui/screens/01-login.png) ([drawio](docs/ui/screens/01-login.drawio))
- [02. Басты бет](docs/ui/screens/02-home.png) ([drawio](docs/ui/screens/02-home.drawio))
- [03. Бьюти-профиль формасы](docs/ui/screens/03-profile-form.png) ([drawio](docs/ui/screens/03-profile-form.drawio))
- [04. Бет суретін түсіру](docs/ui/screens/04-scan-photo.png) ([drawio](docs/ui/screens/04-scan-photo.drawio))
- [05. ЖИ-талдау нәтижесі](docs/ui/screens/05-analysis-result.png) ([drawio](docs/ui/screens/05-analysis-result.drawio))
- [06. Өнімді тексеру](docs/ui/screens/06-product-check.png) ([drawio](docs/ui/screens/06-product-check.drawio))
- [07. Таңдаулылар тізімі](docs/ui/screens/07-favorites.png) ([drawio](docs/ui/screens/07-favorites.drawio))
- [Интерфейсті бағалау есебі](docs/ui/evaluation.md)

### Түстер палитрасы және `status` мәндерінің түстер кестесі

| Түс атауы | HEX коды | Қолданылу мақсаты / `schema.sql` `status` мәні |
| :--- | :--- | :--- |
| Күлгін (Primary) | `#6B4E9B` | Негізгі әрекет батырмалары мен экран тақырыптары |
| Ақ (Background) | `#FFFFFF` | Негізгі экран фоны және енгізу өрістері |
| Қара-сұр (Text) | `#222222` | Негізгі мәтіндер мен сипаттамалар |
| Жасыл (Success) | `#2E7D32` | `skin_analyses.status = 'success'` (Сәтті аяқталған ЖИ-талдау) |
| Қызыл (Danger) | `#D32F2F` | `skin_analyses.status = 'failed'` (Сәтсіз талдау) және форманы тексеру қателері |

### Сәйкестік кестесі

| Экран | Талап | Кесте | Бағандар |
| :--- | :--- | :--- | :--- |
| 01 Кіру / тіркелу | Т1 | `users` | `email`, `password_hash`, `full_name`, `role` |
| 02 Басты бет | Т4, Т6 | `skin_analyses` | `analyzed_at`, `status` |
| 03 Бьюти-профиль | Т1 | `users` | `full_name`, `email`, `birth_year`, `reminder_time` |
| 04 Бет суретін түсіру | Т2 | `skin_analyses` | `user_id`, `photo_path`, `status` |
| 05 Талдау нәтижесі | Т3, Т4 | `skin_analyses`, `recommendations`, `products` | `skin_type`, `hydration_level`, `acne_level`, `pigmentation_level`, `wrinkle_level`, `routine_time`, `step_order` |
| 06 Өнімді тексеру | Т5 | `products`, `ingredients`, `product_ingredients` | `barcode`, `name`, `brand`, `suitable_skin_type`, `is_irritant` |
| 07 Таңдаулылар | Т6 | `favorites`, `products` | `user_id`, `product_id`, `added_at`, `name`, `brand` 


