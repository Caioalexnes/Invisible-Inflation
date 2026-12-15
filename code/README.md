# Code

Scripts are written after the pre-analysis plan is deposited and run in this order:

1. `00_download.py`: downloads every source file and records its URL, date and checksum.
2. `01_panel.py`: builds the country-year panel, per person, 1970 to 2024, and records the coverage of
   world energy in each year.
3. `02_bounds.py`: floor, ceiling and official check for each country and year, and for the world.
4. `03_sensitivity.py`: the sensitivity analyses of Section 6 of the plan.
5. `04_figures.py`: figures of the paper.

`config.py` holds the paths and the parameters fixed in the plan.
