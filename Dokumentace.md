# HOW TO INSTALL

See: https://github.com/Grez/Skeleton/tree/master/install

## API

### Teddy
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
- systém o sobě umí sbírat informace `Teddy\Console\GenerateDetailedStatsCommand a GenerateDailyStatsCommand`, které ukládá do databáze a pak je v administraci umí zobrazit `Teddy\AdminModule\Components\StatsControl`
- `DetailedStats` sbírají každou minutu počet online/celkový/aktivní počet hráčů a zátěž serveru, `DailyStats` z toho pak o půlnoci udělají denní výcuc
- `Teddy\Entities\Logs\UserLog` loguje akce uživatelů/adminů

