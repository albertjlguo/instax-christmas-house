# Instax Christmas House

A little house that holds four Instax Mini photos. It prints in one piece, with the hinge and both colors included, so there is nothing to assemble.

![The closed house on a desk, with a photo in the front window](docs/images/hero.jpg)

## The finished print

<img src="docs/photos/finished-house.jpg" width="480" alt="The printed house standing half open on a laptop, with no photos in it yet">

This is the third print, with no photos in it yet. The design is on the screen behind it.

| | |
|---|---|
| Holds | 4 Instax Mini photos (54 × 86 mm), two per side, back to back |
| Size, closed | About 77 × 132 × 9 mm |
| Print time | About 1 h 20 min on a Bambu Lab A1 mini |
| Filament | About 32 g white PLA and 3 g red PLA |
| Supports, glue, screws | None |

## How it works

![Animation: the house prints flat, the hinge is folded, the photos go in and the house closes](docs/images/build-it.gif)

1. Print the house flat, with the outside face down.
2. Take it off the plate and fold it gently a few times to free the hinge.
3. Put in two photos facing out, one in each window.
4. Put two more on top, back to back with the first pair, facing in.
5. Close it like a book, or leave it half open so that it stands up.

The printer in the animation is a stand-in, not the A1 mini I used.

## Print your own

Open [`print/house.3mf`](print/house.3mf) in Bambu Studio **as a project**, so that the settings come with it. It is set up for an A1 mini with an AMS lite and a 0.4 mm nozzle.

- **Test the hinge first.** [`print/hinge-test.3mf`](print/hinge-test.3mf) is a short piece of the same hinge. It takes about 10 minutes and 4 g. If it folds freely, the house should too.
- **Wash the plate.** The lettering prints straight onto it, and small red strokes lift easily.
- **Check the color slots before you send.** Bambu Studio matched red to the wrong slot for me.
- **Watch the first two layers.** They hold all the red, and the printer changes color twice. After that it is all white.
- **Let the plate cool** before you flex the house off. Don't pry on the hinge.

Settings, if you use another slicer: 0.2 mm layers, 3 walls, 20% infill, no supports, both colors at 220 °C, and Arachne walls for the lettering.

## How the design got here

This took four days and 20 saved versions. These are the ones that changed the design.

### 1. A film strip for 12 photos

![Six white pages in a zigzag with film perforations, next to a slip-on band](docs/images/01-film-strip-pages.jpg)

The first idea was a zigzag album that looked like a strip of film, with photos that slid in and a band to hold it shut. My first test frame was 60 × 90 mm, which was too loose. A real Instax Mini measures 54 × 86 mm.

I dropped this version because the photos could slide back out, the edges were thick, and I didn't like the band.

### 2. Slim pages with photo corners

![Six slim pages in a zigzag, with photos held at the corners](docs/images/02-slim-pages.jpg)

Four small corners held each photo, as in an old paper album. The pages were thinner, and I later took off all the numbers and engraving. The photos fitted well.

The pages were joined by separate printed pins, and that was the weak point. In the first trial one pin hole didn't work and another deformed. I tried shorter hidden pins, which clicked and crept out, and then pins with three different amounts of bend. The middle one felt best, so I printed all six pages with it.

**It failed anyway.** By the second or third day the pins were pushing themselves out. They held by staying bent, and bent PLA slowly relaxes.

### 3. Covers

![Three Christmas cover ideas: a house, an airmail letter and a snowy forest](docs/images/03-covers.jpg)

While the pages were printing I sketched covers. Three plain ones felt dull, so I tried a Christmas house, a letter and a forest at night. None of these were printed, but the house stayed with me.

### 4. Starting again in one piece

![Three one-piece ideas: a house that opens like a book, a folding street and a four-sided cottage](docs/images/04-one-piece-options.jpg)

After the pins failed I set one rule: nothing to assemble. I also cut 12 photos down to between 4 and 6. Of these three ideas I chose the simplest, the house that opens like a book.

![Cutaway of the hinge, with a white cone sitting inside a red socket](docs/images/05-hinge-cutaway.jpg)

The new hinge has solid cones that sit inside hollow ones, with a 0.4 mm gap between them. The two halves are printed already locked together. Their shape holds them, so nothing has to stay bent.

### 5. Three prints of the house

![The first layer seen from above, with mirrored red and white lettering](docs/images/06-first-layer.jpg)

The house prints face down, so the first two layers make the whole picture. That gives a smooth front, but any flaw in the first layer shows.

- **Print 1** worked, with small flaws in the *y*, *t* and *m*. The sliced file had left gaps inside the thin strokes of the *y* and *t*. Switching to Arachne walls closed most of them. The *m* had no gaps in the file, so its flaw was probably red filament lifting.
- **Print 2** failed. I had lowered the red from 220 °C to about 200 °C to tidy the letters, and it came off the plate in the first layer. That was probably the cause.
- **Print 3** went back to 220 °C with a fresh coil of red, and the letters came out clean. This is the one in the photo above, and the file in this repo.

![Close-ups of the letters: the first print, the gaps in its first layer, and the first layer after the fix](docs/images/07-letter-gaps.jpg)

*Black marks are spots where the slicer put no filament.*

## What I learned

- Don't rely on bent PLA to hold anything for long. Let the shape do it.
- Print the risky part first. A 10-minute hinge test settled the hinge before I printed the whole house.
- For small lettering, look at the first layer in the slicer preview before you print.
- A first layer that sticks matters more than one that looks tidy.

## Files

| Folder | What's inside |
|---|---|
| [`print/`](print) | The house and the hinge test, ready for Bambu Studio |
| [`cad/`](cad) | `house.step` for other CAD programs, and one STL per color. Load both STLs together as one object so they stay lined up. |
| [`source/`](source) | The editable design, with its "Try it" and "Build it" animations |
| [`docs/`](docs) | The pictures on this page |

I designed this with Claude, in an artifact type called 3D Builds. The files in `source/` are written in Partdown, the CAD language it uses, and ordinary CAD programs can't open them. The photo size is a setting in [`front_w.part.txt`](source/front_w.part.txt), but the window and lettering are fixed, so another photo format would need a redesign.

I have only printed the 3MF files. The STEP and STL files have the same shape but are untested.

## License

You are welcome to print, change, share and even sell this design, under the [Creative Commons Attribution 4.0 license](LICENSE). Please credit [albertjlguo](https://github.com/albertjlguo), link to the license and say if you changed anything.

This is a hobby project, printed on one printer. Keep it out of hot cars and away from heaters, because PLA softens. It is not affiliated with Fujifilm.
