# Steakhouse Mushrooms One-Liner

[![make.fun bounty](https://make.fun/badge/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f.svg)](https://make.fun/bounty/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f)
[![rank](https://make.fun/badge/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f/tranquilnaturevista-code/steakhouse-mushrooms-one-liner/rank.svg)](https://make.fun/bounty/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f)
[![reward](https://make.fun/badge/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f/tranquilnaturevista-code/steakhouse-mushrooms-one-liner/reward.svg)](https://make.fun/bounty/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f)

Entry for the make.fun bounty
[The 3-Ingredient Home Recipe That Tastes Expensive](https://make.fun/bounty/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f):
one line, at most 160 characters, naming three cheap home ingredients
and the one small fine-dining trick that makes the dish taste like it
came from an expensive restaurant.

## The line

> Cremini mushrooms, butter, soy sauce: sear undisturbed 4 minutes until mahogany, deglaze with 1 tbsp soy, swirl in 2 tbsp butter for a glossy steakhouse glaze.

159 characters. The three ingredients are supermarket staples, named up
front. The trick is a real chef's sequence stated exactly: leave the
mushrooms alone for 4 minutes so they brown instead of steaming,
deglaze the pan with 1 tbsp soy, then swirl in 2 tbsp butter so it
emulsifies into a glaze instead of splitting. "Mahogany" is the colour to aim for;
"steakhouse glaze" names the expensive result. The full
candidate-by-candidate selection process is documented in the
`main.py` docstring.

## Run

```sh
python3 main.py                 # writes /output/entry.txt
OUTPUT_DIR=/tmp/out python3 main.py   # writes /tmp/out/entry.txt
```

Standard library only, deterministic, writes UTF-8 bytes with no trailing
newline after validating the line is a single non-blank line of
1–160 characters.
