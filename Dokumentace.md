# Instalace

Viz zde: https://github.com/Grez/Skeleton/tree/master/install

## API

- [Dokumentace tříd vygenerovaná přes ApiGen](http://game.tombarton.cz/apigen/)
- Skeleton si přes Composer natáhne několik knihoven: Teddy, Publisher (tyto dva potřebuje vždy), Map a WebSockets (dají se odstranit)
### Teddy
- rozdělen na tři části IndexModule / AdminModule / GameModule
- helpery pro templaty jsou v `Teddy\TemplateHelpers`
- Třídy začínající namespace `Game` zpravidla rozšiřují třídy `Teddy`, ale samotné `Game` jsou prázdné (slouží pro modifikaci ve Skeletonu)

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
- Pytlík může vydržet různou dobu, obsahuje vždy nějaký počet zlaťáků
- zatím není na nic napojené, jen si drží informaci o počtu zlaťáků a má obslužné funkce typu `useCoins($amount, Player $player)` (spotřebovává to podle expirace pytlíků)

**CLI skripty**
- využívá [Kdyby/Console](https://github.com/kdyby/console), základní třída `Teddy\Console\BaseCommand` pro Crony `Teddy\Console\CronCommand`
- spouští se přes `php www/index.php __COMMAND__`

### Publisher
- Composer nahrává věci do neveřejné `/vendor` složky => je potřeba je přesunout ven do `/www`, od toho je Publisher
- popis configu je v [repozitáři](https://github.com/grez/publisher)

### Map
- stará se o obsluhu mapy
- jedna `\Teddy\Map\Map` se skládá z různých `Position`
- je vždy čtvercová, prostředek je v souřadnici `O;O`
- `MapService` umožňuje generovat/zvětšovat mapy...
- umožňuje hledání nejkratší cesty na mapě pomocí knihovny `astar.js` a Web Workers `pathfinding.workers.js`

### WebSockets
- má `Controller`, který obstarává příchozí zprávy a dává odpověď
- `Controller` obsahuje metodu `authorize`, která se volá vždy při připojení na WS server (tady jen vrací TRUE, je potřeba napojit na databázi / podobně)
- (ve skeletonu se k autorizaci používá ID a ApiKey v cookie)

### Skeleton
- spojuje všechny tyto knihovny dohromady
- vezme jádro Teddy, ke kterému do hry na Homepage vloží Mapu z `Map`, chat využívající WebSockets