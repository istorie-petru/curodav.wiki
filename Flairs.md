# Flairs — default cover photos

"Flairs" are automatic default cover photos: create a label, group, project, event, task, or habit named something like "Yoga" or "Weekly board game night", and it gets a matching photo as its banner automatically, before you ever upload one of your own. Google Calendar has the same feature under the same internal name — Curodav's version works the same way, matched against your own photos.

## Why no photos ship with the app

The keyword list this feature is built on was originally matched against Google's own production flair images, and those images are Google's copyrighted material. Curodav has no license to redistribute them, so **no photo files ship with the app at all** — only the keyword data (which name matches which flair id). The actual photo for each id is something you supply yourself. A fresh install has zero flairs configured until you add some, exactly like a fresh install has no uploaded banners either. Entirely optional.

## Adding your own photos

Flairs are read from a folder outside the installed app itself, so updating the app never touches your photos. The folder is controlled by the `CC_FLAIRS_DIR` setting (default: a `flairs` folder next to your database).

**If you deployed with `curodav-ctl`:** run `sudo curodav-ctl flairs` — it creates the folder with the right permissions, wires up the setting if it isn't already there, and prints the path back to you. A brand-new install already does this automatically; the standalone command is for upgrading an existing deployment in place. Safe to run any time.

**Any other install:** create the folder yourself and drop image files into it, named after the flair id you want to supply:

```
~/.command_center_web/flairs/
  basketball.jpg
  yoga.png
  cinema.webp
```

- The filename (before the extension) has to exactly match one of the ids in the table below.
- Supported formats: `.jpg`, `.jpeg`, `.png`, `.webp`.
- No particular size is required, but a wide banner shape (roughly 3:1, like 1200×400) matches the rest of the app's banners best.
- You don't have to supply all of them — add only the ones you care about. A missing id just means that flair never shows; it's not an error, it falls through to the label's own group banner, then a plain gradient.
- The folder is read fresh on every page load, so new files show up without a restart.

## How matching works

- Matching is a case-insensitive substring match — "Weekly yoga class" matches the `yoga` flair the same as something literally named "Yoga".
- **Labels, groups, and projects** try to match their own name first, as a default you start with — uploading a real banner always overrides it, and "Clear banner" can force a blank cover even when the name matches a keyword. Flairs are a default, never something you're stuck with.
- **Events, tasks, and habits** only try their own name if they carry no label/project, or if the label/project they carry has no banner of its own. Otherwise they inherit whatever their label or project already shows.
- **Contacts are excluded** — a person's name containing a keyword says nothing real about them.
- If a name matches more than one flair's keywords, the lower-priority-number match wins.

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
