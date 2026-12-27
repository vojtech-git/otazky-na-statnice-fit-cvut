NÁSTROJE PRO PODPORU TVORBY SOFTWAROVÝCH PRODUKTŮ

1. DEFINICE
Systém pro správu úkolů eviduje práci a chyby: co se má udělat, kdo to udělá, do kdy a v jakém je to stavu. Systém pro správu verzí uchovává v repozitáři soubory i historii jejich změn. Oba řeší, že tým potřebuje společný a dohledatelný zdroj informací.

2. HLAVNÍ PRINCIPY

Úkol (issue, ticket) má ID, popis, typ, prioritu, stav a odhad i vykázaný čas. Priorita říká, jak brzy úkol řešit, severita jak moc chyba dopadá na uživatele. U chyby je nutný postup reprodukce, verze a prostředí, protože co nelze zopakovat, to se těžko opravuje.

Životní cyklus:

New -> Assigned -> Resolved -> Closed
        |            |
        --------Reopened

Resolved znamená, že řešitel práci dokončil, Closed, že ji reportér potvrdil. Nesouhlasí-li, úkol znovu otevře. Způsob vyřešení: fixed, invalid, wontfix, duplicate.

Nástroje: GitLab, JIRA, Redmine, Bugzilla, Mantis, Trac.

Správa verzí přináší sdílení, návrat ke starším verzím a ochranu před ztrátou dat (díky vzdálenému repozitáři).
- Centralizovaná (SVN, CVS): historie je jen na serveru, takže práce s ní vyžaduje připojení.
- Distribuovaná (Git, Mercurial): každý klon má celou historii, většina operací funguje lokálně.

Spolupráce:
- Slučování: lidé pracují souběžně, překrývající se změny (konflikt) řeší člověk. Vhodné pro kód.
- Zamykání: soubor upravuje jen jeden. Vhodné pro binární soubory, které nelze sloučit po částech (SVN, Git LFS).

3. SOUVISLOSTI
Týmové workflow určuje práci s větvemi. Git Flow (main, develop, feature, release, hotfix) se hodí pro verzovaná vydání, ale je složitý. GitHub Flow (main a feature) je jednoduchý. GitLab Flow přidává větve pro prostředí. Před sloučením lze provést code review (merge/pull request).

4. PŘÍKLAD
Zákazník nahlásí nefunkční platbu (úkol #121). Vývojář ji ve větvi opraví, commit označí "Fix #121" a po review ji sloučí. GitLab po začlenění do výchozí větve úkol zavře. Je tak dohledatelné, proč a jak se kód změnil.

5. SHRNUTÍ
Správa úkolů zachycuje, co a proč měnit, správa verzí, jak se to změnilo. Jejich propojení dává týmu přehled a kontrolu.
