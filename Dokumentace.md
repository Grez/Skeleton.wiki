# HOW TO INSTALL

See: https://github.com/Grez/Skeleton/tree/master/install

## API

### Teddy

- rozdělen na tři části IndexModule / AdminModule / GameModule
- helpery pro templaty jsou v `Teddy\TemplateHelpers`
- classy `\Game` extendují `\Teddy`, ale samotné `\Game` jsou prázdné (slouží pro modifikaci ve Skeletonu)

**Správa uživatelů**

- registrace, přihlašování `\Teddy\IndexModule\Presenters\HomepagePresenter`
- zapomenutá hesla `Teddy\IndexModule\Presenters` (umožňuje vygenerování tokenu pro změnu hesla)
- nastavení detailů uživatele, změna hesla, změna e-mailu `\Teddy\Game\Components\`, to stejné + mazání/obnovování v administraci `Teddy\AdminModule\Components\User\`
- správa administrátorů `Teddy\AdminModule\Presenters\AdminsPresenter`
- správa uživatelů pro administrátory `Teddy\AdminModule\Presenters\UsersPresenter`

**Antimulti**
- banování IP `Teddy\AdminModule\Presenters\BansPresenter`
- inspector (procházení (ne)úspěšných přihlášení uživatelů a informací k nim) `Teddy\AdminModule\Presenters\BansPresenter`
- loguje se při přihlášení `Teddy\Entities\User\LoginListener`, loguje čas, IP, vygenerovanou cookie, vygenerovaný [fingerprint](https://github.com/Valve/fingerprintjs2) hash

**Pošta**
- odesílání pošty, čtení pošty, mazání pošty příjemcem / odesilatelem, vše v `Teddy\Entities\PM` a `Teddy\GameModule\Presenters\MessagesPresenter`

**Fóra**
- různá fóra, jména v `Teddy\Entities\Forums\Forum::$forums`, aktivní se dávají v administraci
- přístupy se řeší `Teddy\Entities\Forums\Forum::canView(Player $user) a ::canWrite(Player $user)`
- posílání zpráv na fórum, mazání, počet nepřečtených zpráv (celkově i jednotlivá fóra `Forum::countUnreadPostsForUser($user)`)

**Logování**
- systém o sobě umí sbírat informace `Teddy\Console\GenerateDetailedStatsCommand a GenerateDailyStatsCommand`
- `DetailedStats` sbírají každou minutu počet online/celkový/aktivní počet hráčů a zátěž serveru, `DailyStats` z toho pak o půlnoci udělají denní výcuc
- ten se dá poté zobrazit v administraci pomocí `Teddy\AdminModule\Components\StatsControl` (využívá [Chart.js](https://github.com/chartjs/Chart.js))
- `Teddy\Entities\Logs\UserLog` umožňuje logovat akce uživatelů/adminů (admin akce se poté zobrazují v `MainPresenter` v administraci)

**Donate systém (Coins)**
- umožňuje přidávat uživatelům "pytlíky se zlaťáky" `Teddy\Entities\Coins\`
- zatím není na nic napojené, jen si drží informaci o počtu zlaťáků a má obslužné funkce typu `useCoins($amount, Player $player)`

**Console**
- využívá [Kdyby/Console](https://github.com/kdyby/console), základní třída `Teddy\Console\BaseCommand` pro Crony `Teddy\Console\CronCommand`
- spouští se přes `php www/index.php __COMMAND__`

