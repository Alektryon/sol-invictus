# ☉ Sol Invictus — The Calendar of the Unconquered Sun

*A Golden Calendar for an Age of Light*

A single-file web app (HTML, CSS and JavaScript) that converts dates between the **Gregorian calendar** and the **Calendar of the Unconquered Sun** (Sol Invictus).

## Usage

Open `sol-invictus.html` in any modern browser. You don't need to install or build anything.

- Change the day, month or year in either calendar and everything else updates instantly: the other calendar, the Season, Period and Month, and the daily cycle.
- The Season, Period and Month each have a **slider**. Drag it to any day of that cycle, from its first day to its last. The Gregorian dates under the slider show where the cycle begins and ends.
- The **year bar** (364 days, coloured by Season) is a slider too. All the sliders and both calendars move together.
- The days out of time can't be reached with the sliders. The **Day of Abraxas** and **Day of Hermes** buttons go to them. The Day of Hermes button only works in leap years.
- **Today**, **Prev day** and **Next day** let you move through the calendar. With the cursor outside the input fields, Alt + ← / → also works.

## The Calendar

### The Year

- Every year **begins on 25 December** and ends on **23 December**.
- **24 December** is a day out of time, the **Day of Abraxas**.
- A year has 364 regular days, divided into three cycles:

| Cycle   | Count | Length  | Attributed to           |
|---------|-------|---------|-------------------------|
| Seasons | 4     | 91 days | The four Elements       |
| Periods | 7     | 52 days | The seven classical Planets |
| Months  | 13    | 28 days | The Major Arcana        |

**Elements:** Water, Air, Fire, Earth

**Planets:** Sun, Moon, Mars, Mercury, Jupiter, Venus, Saturn

**Major Arcana:** Magus, Priestess, Empress, Emperor, Hierophant, Lovers, Chariot, Justice, Hermit, Wheel of Fortune, Strength, Hanged Man, Death

So 25 December is the first day of the Season of Water, the Period of the Sun and the Month of the Magus.

### The Day of Hermes (Leap Day)

The leap day is **24 June**, the **Day of Hermes**, which replaces 29 February as the extra day. Like the Day of Abraxas, it lies outside every Season, Period and Month.

In Gregorian leap years, 29 February counts as an ordinary day. From 1 March to 23 June, dates therefore fall one day later in the Solar year than in common years. After the Day of Hermes the count matches common years again.

The Day of Hermes falls at the exact middle of the year:

- between day 182 and day 183;
- between the 14th and 15th days of the Month of the Chariot;
- between the end of the Season of Air and the beginning of the Season of Fire;
- in the middle of the Period of Mercury, between its 26th and 27th days.

### The Daily Cycle

Every regular day also carries a daily Element, Planet and Arcanum, running through the three lists in parallel:

| Day of year | Daily cycle             |
|-------------|-------------------------|
| 1 (25 Dec)  | Water · Sun · Magus     |
| 2 (26 Dec)  | Air · Moon · Priestess  |
| 3 (27 Dec)  | Fire · Mars · Empress   |
| …           | …                       |

Since 4 × 7 × 13 = 364, each combination happens exactly once a year. The Day of Abraxas and the Day of Hermes have no place in the daily cycle.

### The Solar Era

Years are counted in the **Solar Era (SE)**. The Solar year is the Gregorian year of its 25 December minus 273, so **25 December 274 CE was the first day of Year 1 SE**.

A Solar year *N* runs from 25 December (*N* + 273) to 24 December (*N* + 274). It has a Day of Hermes if the Gregorian year *N* + 274 is a leap year.

### Why 274 CE?

On 25 December 274 CE the Roman Emperor **Aurelian** revived the cult of **Sol Invictus** and established the feast of ***Natalis Solis Invicti***, the Birth of the Unconquered Sun. In that period the Julian and proleptic Gregorian calendars matched exactly, so 25 December 274 is the same date in both.

## Examples

| Gregorian         | Sol Invictus                                |
|-------------------|---------------------------------------------|
| 25 December 274   | 1 Magus, Year 1 SE — Water · Sun · Magus    |
| 24 December 275   | Day of Abraxas, Year 1 SE                   |
| 29 February 2028  | 11 Empress, Year 1754 SE                    |
| 24 June 2028      | Day of Hermes, Year 1754 SE                 |
| 25 June 2028      | 15 Chariot, Year 1754 SE — Fire · Sun · Magus |

## Technical Notes

- Everything is in one HTML file with no dependencies, apart from Google Fonts (Cinzel and Cormorant Garamond) for the typography. Without an internet connection it falls back to system serif fonts.
- Dates are calculated with integer day counts in the proleptic Gregorian calendar, not with JavaScript `Date` objects. This avoids time-zone problems and supports any year from 9999 BCE to 9999 CE.
- Years before 1 CE are entered with the **BCE** era selector. Solar years before Year 1 are shown as Year 0, −1, −2, and so on.

---

Vibe coded with [Claude](https://claude.ai/).
