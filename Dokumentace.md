# Instalace

Viz zde: https://github.com/Grez/Skeleton/tree/master/install

## Stručný popis API

- [Dokumentace tříd vygenerovaná přes ApiGen](http://game.tombarton.cz/apigen/)
- Skeleton si přes Composer nahraje několik knihoven: Teddy, Publisher (tyto dva potřebuje vždy), Map a WebSockets (dají se odstranit)

### Teddy\Teddy
- rozdělen na tři části IndexModule / AdminModule / GameModule
- Třídy začínající namespace `Game` zpravidla rozšiřují třídy `Teddy`, ale samotné `Game` jsou prázdné (slouží pro modifikaci ve Skeletonu)
- helpery pro templaty jsou v `Teddy\TemplateHelpers`

**Správa uživatelů**

- registrace, přihlašování `\Teddy\IndexModule\Presenters\HomepagePresenter`
- zapomenutá hesla `Teddy\IndexModule\Presenters` (umožňuje vygenerování tokenu pro změnu hesla)
- nastavení detailů uživatele, změna hesla, změna e-mailu `\Teddy\Game\Components\`, mazání hráčů / obnovování / přihlašování admina za hráče, změna jejich údaje je poté v `Teddy\AdminModule\Components\User\` a `Teddy\AdminModule\Presenters\UsersPresenter`
- správa administrátorů `Teddy\AdminModule\Presenters\AdminsPresenter`

**Antimulti**
- banování IP `Teddy\AdminModule\Presenters\BansPresenter`
- inspector (procházení (ne)úspěšných přihlášení uživatelů a informací k nim) `Teddy\AdminModule\Presenters\BansPresenter`
- loguje se při přihlášení `Teddy\Entities\User\LoginListener`, loguje čas, IP, vygenerovanou cookie, vygenerovaný [fingerprint](https://github.com/Valve/fingerprintjs2) hash
- při mnoha pokusech v nějakém časovém období automaticky banuje přihlašování z té IP adresy

**Pošta**
- odesílání, čtení, mazání příjemcem / odesílatelem, vše v `Teddy\Entities\PM` a `Teddy\GameModule\Presenters\MessagesPresenter`

**Fóra**
- různá fóra, jména v `Teddy\Entities\Forums\Forum::$forums`
- vytvářejí se přímo v databázi (tabulka `forum`)
- práva pro přístupy se řeší `Teddy\Entities\Forums\Forum::canView(Player $user)` a `::canWrite(Player $user)`
- posílání zpráv na fórum, mazání, počet nepřečtených zpráv (celkově i jednotlivá fóra `Forum::countUnreadPostsForUser($user)`)

**Logování**
- systém o sobě umí sbírat informace v `Teddy\Console\GenerateDetailedStatsCommand a GenerateDailyStatsCommand`
- `DetailedStats` sbírají počet online/celkový/aktivní počet hráčů a zátěž serveru, `DailyStats` z toho pak o půlnoci udělají denní výcuc
- ten se dá poté zobrazit v administraci pomocí `Teddy\AdminModule\Components\StatsControl` (využívá [Chart.js](https://github.com/chartjs/Chart.js))
- `Teddy\Entities\Logs\UserLog` umožňuje logovat akce uživatelů/adminů (admin akce se poté zobrazují v `MainPresenter` v administraci)

**Donate systém (Coins)**
- umožňuje přidávat uživatelům "sáčky zlaťáků" `Teddy\Entities\Coins\`
- sáček může vydržet různou dobu, obsahuje vždy nějaký počet zlaťáků
- zatím není na nic napojené, uživatel si jen drží informaci o počtu zlaťáků a existují obslužné funkce typu `useCoins($amount, Player $player)` (spotřebovává zlaťáky dle expirace sáčků)

**CLI skripty**
- využívá [Kdyby/Console](https://github.com/kdyby/console), základní třída `Teddy\Console\BaseCommand` pro Crony `Teddy\Console\CronCommand`
- spouští se přes `php www/index.php __COMMAND__`

### Teddy\Publisher
- Composer nahrává věci do neveřejné `/vendor` složky => je potřeba je přesunout ven do `/www`, od toho je Publisher
- popis configu je v [repozitáři](https://github.com/grez/publisher)

### Teddy\Map
- stará se o obsluhu mapy
- jedna `\Teddy\Map\Map` se skládá z různých `Position`
- je vždy čtvercová, prostředek je v souřadnici `O;O`, mapa si drží svůj `radius` a podle si vykresluje pozice
- `MapService` umožňuje generovat/zvětšovat mapy...
- `pathfinding.workers.js` umožňují hledání nejkratší cesty - pomocí Web Workers na pozadí využívají [astar.js](https://github.com/bgrins/javascript-astar) knihovnu

### Teddy\WebSockets
- má `Controller`, který zpracovává příchozí zprávy od klienta (může být buď přímo uživatel, nebo i server) a případně posílá nějakou zprávu dál
- `Controller` obsahuje metodu `authorize`, která se volá vždy při připojení na WS server (samotná Teddy\WebSockets knihovna vrací vždy `TRUE`, předpokládá se, že se ta metoda přepíše v projektu)
- (ve Skeletonu je to již hotovo, k autorizaci se používá ID a ApiKey, které se drží v cookie)

### Teddy\Skeleton
- spojuje všechny tyto knihovny dohromady
- vezme jádro Teddy, ke kterému do hry na Main stránku vloží Mapu z `Map`, chat využívající WebSockets

## Ukázka jak modifikovat Skeleton a udělat z něj funkční hru, např. v tomto PR https://github.com/Grez/Skeleton/pull/1