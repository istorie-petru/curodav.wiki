# Flairs: default cover photos

A flair is a default banner photo chosen by keyword. If a shelf, group, project, event, task or habit is named something like "Yoga" or "Weekly board game night", it gets the matching photo as its cover until you upload one of your own.

**No photos ship with the app.** The keyword list was built against Google Calendar's flair images, which are copyrighted, so only the keyword data is included. You supply the images. Flairs are entirely optional: with an empty folder the feature does nothing.

## Setting it up

Photos go in the `CC_FLAIRS_DIR` folder (see [Configuration](Configuration#variables)). It sits outside the installed app, so updates never touch it.

| Install | Folder | How to add photos |
|---|---|---|
| curodav-ctl | `/srv/curodav/shared/data/flairs/` | New installs create it. For older installs, run `sudo curodav-ctl flairs`, which creates the folder, adds `CC_FLAIRS_DIR` to `.env` and prints the path. Copy files in, then run `sudo chown curodav: /srv/curodav/shared/data/flairs/*` |
| Docker | `/data/flairs/` in the `app_data` volume | `docker compose exec app mkdir -p /data/flairs`, then `docker compose cp yoga.jpg app:/data/flairs/` |
| Local run | `~/.command_center_web/flairs/` | Create the folder and copy the files in |

Rules for the files:

- Name each file after a flair **id** from the table below, for example `yoga.jpg` or `game-night.webp`. The name before the extension has to match exactly.
- The formats are `.jpg`, `.jpeg`, `.png` and `.webp`. A wide image of about 3:1 (e.g. 1200×400) fits best.
- You only need to add the ones you want. A missing id isn't an error; that item falls back to its shelf's banner, or to a plain gradient.
- The folder is read on every page load, so you don't need to restart.

## Which item gets which photo

- Matching is **case-insensitive and substring-based**, so "Weekly yoga class" matches `yoga`. If a name matches several flairs, an internal priority taken from the reference data decides first, then the longest keyword. That priority isn't visible in the table, so the result isn't always the most specific one: "Christmas dinner" picks `dinner`, not `christmas-meal`.
- **Shelves, groups and projects** match on their own name. An uploaded banner always takes precedence, and "Clear banner" forces a blank cover.
- **Events, tasks and habits** use their own name only when their shelf or project has no banner. Otherwise they inherit that banner.
- **Contacts** never get flairs.

## Supported flair ids and keywords

79 ids in total. A few examples to get a feel for it, then the full list.

| Flair id | Matches on |
|---|---|
| `yoga` | yoga |
| `basketball` | basketball |
| `birthday` | bday, birthday, birthday party |
| `coffee` | cafe, coffee, espresso |
| `hiking` | hike, hikes, hiking |

<details>
<summary>Full list (79 ids)</summary>

| Flair id | Matches on any of these words/phrases |
|---|---|
| `american-football` | american football, football, gridiron, nfl, super bowl, superbowl |
| `art` | art class, art workshop, art workshops, drawing workshop, paint night, painting, sketching workshop |
| `artistic-gymnastics` | artistic gymnastics |
| `athletics-jumping` | jumping |
| `baby-shower` | baby shower, babyshower, maternity |
| `back-to-school` | back to school, back2school, backtoschool, first day of school, first school day |
| `badminton` | badminton |
| `baseball` | baseball |
| `basketball` | basketball |
| `bbq` | barbecue, barbeque, bbq, cookout, grill, grilling |
| `beer` | beer, beers, brewery, pub |
| `birthday` | bday, bday party, birthday, birthday party, birthdays |
| `book-club` | book club, book group, reading |
| `bowling` | bowling |
| `breakfast` | breakfast, breakfasts, brunch, brunches |
| `camping` | camp, camping, campsite |
| `chinese-new-year` | chinese lunar new year, chinese new year, chinese new year's, chinese new years, vietnamese new year |
| `christmas` | christmas, x-mas, xmas |
| `christmas-meal` | christmas brunch, christmas dinner, christmas eve brunch, christmas eve dinner, christmas eve lunch, christmas eve luncheon, christmas lunch, christmas luncheon, x-mas brunch, x-mas dinner, x-mas eve brunch, x-mas eve dinner, x-mas eve lunch, x-mas eve luncheon, x-mas lunch, x-mas luncheon, xmas brunch, xmas dinner, xmas eve brunch, xmas eve dinner, xmas eve lunch, xmas eve luncheon, xmas lunch, xmas luncheon |
| `christmas-party` | christmas eve party, christmas party, x-mas eve party, x-mas party, xmas eve party, xmas party |
| `cinema` | cinema, film, films, movie, movie night, movies, visiting cinema, watching a movie |
| `clean` | chores, clean house, clean the apartment, clean the house, cleaning, housecleaning, tidy up, vacuum clean, vacuum cleaning |
| `climbing` | bouldering, climbing, indoor climbing, rock climbing |
| `code` | code review, coding, hackathon, learn to code, programming, software dev, write code |
| `coffee` | cafe, coffee, coffees, espresso |
| `concert` | concert, concerts, gig, gigs |
| `cooking` | cook dinner, cook lunch, cook meal, cooking, make dinner, make lunch, prepare dinner, prepare lunch, prepare meal |
| `cricket` | cricket competition, cricket game, cricket match |
| `cycling` | bicycle, bicycles, bike, bikes, biking, cycling, mountain bike, mountain biking |
| `cycling-bmx` | bmx |
| `dancing` | dance, dances, dancing |
| `date-night` | candle light dinner, candlelight dinner, date night, romantic dinner |
| `dentist` | dental, dental appointment, dental checkup, dentist, dentistry, teeth cleaning |
| `dinner` | dinner, dinners, restaurant, restaurants |
| `drinks` | bachelorette party, cocktail, cocktails, drinks, happy hour, night out, stag party |
| `field-hockey` | field hockey |
| `game-night` | board game, board games, boardgame, boardgames, games night |
| `generic-new-year` | new year, new year's, new years |
| `golf` | golf, golf course, golfing |
| `graduation` | commencement, graduation, graduation ceremony |
| `gym` | crossfit, fitness center, fitness class, fitness evaluation, fitness program, fitness test, fitness training, gym, weight lifting, weightlifting, workout, workouts |
| `haircut` | barber, hair, hair appointment, haircut, hairdresser, salon appointment |
| `halloween` | all hallows eve, all saints eve, allhalloween, halloween, halloween dance, helloween |
| `hiking` | hike, hikes, hiking |
| `islamic-new-year` | hijri new year, islamic new year, parsi new year |
| `karate` | aikido, jiu jitsu, jiu-jitsu, judo, jujutsu, karate, martial arts, taekwondo |
| `kayaking` | canoe, canoeing, kayaking |
| `learn-instrument` | band practice, cello, choir, choir practice, clarinet, classical music, contrabass, cornett, flute, guitar lesson, music class, music ensemble, music lesson, oboe, orchestra, piano, saxophone, singing, string quartett, trombone, trumpet, tuba |
| `learn-language` | english class, english course, french class, french course, german class, german course, italian class, language class, practice english, practice french, practice german, spanish class |
| `lunch` | lunch, luncheon, lunches |
| `mardi-gras` | fat tuesday, mardi gras, mardigras, shrove tuesday |
| `massage` | back rub, backrub, massage, massages, spa |
| `nowruz` | nowruz, persian new year |
| `ping-pong` | ping pong, ping-pong, pingpong, table tennis |
| `plan-my-day` | plan day, plan quarter, plan vacation, plan week, vacation planning, week planning |
| `pride` | christopher street day, dyke march, euro pride, europride, gay and lesbian, gay lesbian, gay parade, gay pride, gaygler, gayglers, lesbian march, lesbian parade, lesbian pride, world pride, worldpride |
| `reach-out` | reach out to, write letter |
| `read` | book, ebook, reading, reading time |
| `repair` | diy, electrician, fix, fridge repair, handyman, home repair, maintenance, plumber |
| `rhythmic-gymnastics` | rhythmic gymnastics |
| `rowing` | head of the charles, head of the river race, may bumps, rowing |
| `rugby-sevens` | rugby |
| `running` | jog, jogging, jogs, running, sprinting, track and field |
| `saint-patricks-day` | saint patricks day, st patricks, st. patrick's day |
| `santa` | father christmas, meet santa, santa claus, visit santa |
| `skiing` | ski, skiing, skis |
| `sleep` | nap, napping, relaxing, resting, sleep, sleeping |
| `soccer` | soccer |
| `swimming` | diving, swim, swimming, swims, synchronized swimming |
| `tennis` | tennis |
| `thanksgiving` | thanksgiving |
| `triathlon` | triathlon |
| `valentines-day` | valentine day, valentine's day, valentines day |
| `video-gaming` | agdq, games done quick, sgdq, video game, video games, video gaming, videogames, videogaming |
| `volleyball` | volleyball |
| `walk` | going for a walk, walking |
| `walking-dog` | dog sitting, dog walker, dog walking, dogsitting, take dog out, take out dog, walk dog, walk the dog |
| `wedding` | wedding, wedding eve, wedding-eve party, weddings |
| `yoga` | yoga |

</details>
