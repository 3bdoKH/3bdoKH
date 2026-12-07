<div align="center">

<img src="assets/neofetch.svg" alt="neofetch: abdo@archlinux" width="100%"/>

[![Portfolio](https://img.shields.io/badge/~/abdokhairy.tech-0d1117?style=for-the-badge&logo=gnubash&logoColor=3fb950)](https://abdokhairy.tech)
[![LinkedIn](https://img.shields.io/badge/linkedin-the_professional_version_of_me-0d1117?style=for-the-badge&logo=linkedin&logoColor=58a6ff)](https://www.linkedin.com/in/abdo-khairy-391801305/)
[![Facebook](https://img.shields.io/badge/facebook-abdulrahman-0d1117?style=for-the-badge&logo=facebook&logoColor=58a6ff)](https://www.facebook.com/profile.php?id=100022343641360)

</div>

---

## `$ cat about.txt`

```console
sup, i'm abdulrahman .

i'm a developer from egypt who learned to code because i was bored
and now i can't stop.

  * writes code that works once and never again
  * Claude is just my unpaid senior developer
  * `git push --force` and then immediately close the laptop and go to bed
  * has googled "how to center a div" more times than i will ever admit
```

## `$ vim about.js`

<div align="center">
<img src="assets/vim.svg" alt="vim editing about.js: abdo object with name, role frontend developer at DomApp, location Kafr El-Sheikh Egypt, stack React Next.js Node MongoDB PostgreSQL" width="100%"/>
</div>

---

## `$ htop`

> what i actually know (according to me, which is a biased source)

<div align="center">
<img src="assets/htop.svg" alt="htop: skill meters" width="100%"/>
</div>

```console
Git     the 90% is git stash. the other 10% is crying.
JS      writes it. fears it. loves it. hates it.
CSS     i am good at css and i will die on this hill.
Rct     useEffect has broken me as a person.
Nod     it's just javascript but angrier.
Mdb     NoSQL because structure is for cowards.
Py      enough to be dangerous, not enough to be useful.
C++     studied it. traumatized by it. we don't talk about it. (state: Z)
Cof     98%. load-bearing.
Slp     12%. see systemctl below.
```

---

## `$ systemctl --user status abdo.target`

<div align="center">
<img src="assets/svc.svg" alt="systemctl status of abdo.target: coffee, css, overengineer and php-backend running, motivation dead, sleep failed" width="100%"/>
</div>

---

## `$ btop`

<div align="center">
<img src="assets/btop.svg" alt="btop panel: caffeine peaks at 2am while will to live drops to 5 percent; 35 percent of the day is debugging, 20 stackoverflow, 15 real code" width="100%"/>
</div>

---

## `$ git log --graph --oneline --decorate --all`

<div align="center">
<img src="assets/gitlog.svg" alt="git log graph: works on my machine, friday deploy, small fixes, git push --force, closes laptop" width="100%"/>
</div>

---

## `$ journalctl -b | grep abdo`

<div align="center">
<img src="assets/boot.svg" alt="journalctl boot log: 2022 html-css, 2023 javascript and react, 2024 full-stack apps, 2025 admin dashboards and towing websites, 2026 still here" width="100%"/>
</div>

---

## `$ ls -la ~/projects`

```console
drwxr-xr-x  abdo  domapp-erp/            # enterprise ERP (the backend is PHP... WTF)
drwxr-xr-x  abdo  crm-system/            # marketing agencies and media buyers
drwxr-xr-x  abdo  portfolio/             # over-engineered. jwt. admin. hidden CLI.
drwxr-xr-x  abdo  towing-website-{1..4}/ # egypt needed them
-rwx------  abdo  index.html             # what it should have been
```

### the portfolio, over-engineered, unhinged, and i regret nothing

```console
$ tree portfolio/ -L 3        # artist's impression
portfolio/
├── client/                   # react + vite, yes i used vite, fight me
│   ├── hero/                 # the part where i lie about myself
│   ├── projects/             # evidence of my crimes
│   ├── skills/               # bar charts i made look higher than they should be
│   ├── contact/              # please talk to me
│   ├── cli/                  # easter egg. built for 3 people including myself
│   └── admin/                # so i can feel powerful
└── server/                   # node + express. works on my machine
    ├── auth/                 # jwt, because i'm paranoid
    ├── security/             # helmet + rate limiter. someone tried something funny once
    ├── mail/                 # nodemailer. pings me at 3am when someone says hi
    └── db/                   # mongodb. schemas are a social construct
```

```mermaid
graph LR
    U([visitor]) -->|desperate requests| FE
    subgraph FE ["frontend · react + vite"]
        H[hero] --- P[projects] --- S[skills]
        C[contact]
        CLI["hidden CLI 🕹️"]
        A[admin dashboard]
    end
    FE -->|rest api · resting in peace| BE
    subgraph BE ["backend · node + express"]
        AU[jwt auth]
        SEC[helmet + rate limiter]
        M[nodemailer]
    end
    BE --> DB[("mongodb<br/>projects · messages · admin: just me")]
    C --> M
    M -.->|3am ping| ME([abdo])

    classDef fe fill:#0d1117,stroke:#3fb950,color:#c9d1d9
    classDef be fill:#0d1117,stroke:#58a6ff,color:#c9d1d9
    classDef db fill:#0d1117,stroke:#d29922,color:#c9d1d9
    class H,P,S,C,CLI,A fe
    class AU,SEC,M be
    class DB db
```

| thing | what it does | was it necessary |
|---|---|---|
| frontend | react + vite, dark terminal theme | yes obviously |
| backend | express api, jwt, rate limiting | probably not but here we are |
| db | mongodb | schemas are a social construct |
| security | helmet, bcrypt, input validation | someone tried something funny once |
| easter egg | hidden CLI terminal | built for me. found by nobody. |
| admin panel | manage projects and messages | i felt like a ceo for 10 minutes |
| contact | emails me via nodemailer | i check it obsessively |
| deployed | vercel | and i refreshed the url 47 times after |

---

## `$ cat TODO`

```console
[ ] finding increasingly unhinged ways to over-engineer things that could be a single html file
[~] ERP system for enterprise-level corporates (the backend is PHP... WTF!!)
[~] CRM system for marketing agencies and media buyers
```

---

## `$ ./stats.sh`

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=3bdoKH&show_icons=true&hide_border=true&bg_color=0d1117&title_color=3fb950&icon_color=3fb950&text_color=c9d1d9&count_private=true" alt="github stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=3bdoKH&layout=compact&hide_border=true&bg_color=0d1117&title_color=3fb950&text_color=c9d1d9&langs_count=8" alt="top languages"/>

<img src="https://streak-stats.demolab.com?user=3bdoKH&hide_border=true&background=0d1117&ring=3fb950&fire=d29922&currStreakLabel=3fb950&sideLabels=58a6ff&currStreakNum=c9d1d9&sideNums=c9d1d9&dates=8b949e" alt="streak"/>

</div>

---

## `$ man abdo`

```console
ABDO(1)                        User Commands                        ABDO(1)

NAME
       abdo - full-stack developer. over-engineers on request.

SYNOPSIS
       abdo [--fullstack-app] [--react|--node|--css] [--towing-website]
            [--tabs] [--5-years-of-a-2-year-old-framework] [--not-scalable]

OPTIONS
   accepted
       --fullstack-app
              ✅ built by someone who will over-engineer it for free

       --react, --node, --css
              ✅ talk about them, or why css is simultaneously my passion
                 and my villain origin story

       --towing-website
              ✅ i have experience. too much experience.

   rejected
       --tabs
              ❌ tabs instead of spaces. i will not recover from this.

       --5-years-of-a-2-year-old-framework
              ❌ recruiters. i hope your dropdown menus never align properly.

       --not-scalable
              ❌ it works. leave me alone.

BUGS
       cannot center a div on the first try. fix pending since 2022.

AUTHOR
       Abdulrahman Khairy <abdokhairy.tech>
```

**SEE ALSO:** [abdokhairy.tech](https://abdokhairy.tech) · [linkedin](https://www.linkedin.com/in/abdo-khairy-391801305/) · [facebook](https://www.facebook.com/profile.php?id=100022343641360)

---

<div align="center">
<img src="assets/panic.svg" alt="kernel panic: sleep.service exited with code 1. end of README, go outside." width="100%"/>
</div>

<div align="center">

[![](https://visitcount.itsvg.in/api?id=3bdoKH&icon=0&color=0)](https://visitcount.itsvg.in)
![profile views](https://komarev.com/ghpvc/?username=3bdoKH&color=3fb950&style=flat-square&label=profile+views) ← (just me reloading this page)

</div>
