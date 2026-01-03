# 3D Catan

The files herein are plated for 'mass production' ie optimized to fill plates to reduce waste per piece. If you only ever intend to print one set and don't care about your waste ratios, just delete out the excess from each plate. In the `deprecated/reference` folder there are some `complete_catan` type .3mf files that are set up for those counts, but they have not been maintained with latest painting updates etc so I don't recommend them. 

Peep the [Google Sheet](https://docs.google.com/spreadsheets/d/1Kl_eqmvmkOhHKKvHT_TMTZsfkRc8bmmIzon64lV1jWs/edit?usp=sharing) [WIP] in this folder for BOM for each set for item counts if going that route, as well as other supplemental info such as the filaments that I recommend having tried several over a few full set prints to-date.

# Notes
- Magents used are 6x2mm [sample](https://www.amazon.com/MIN-CI-Refrigerator-Whiteboard-Decorative/dp/B096LYVGPS/ref=sr_1_1_sspa)
- Deprecated folder has *lots* of stuff in it. Don't recommend going in there as there is lots of older files that weren't maintained, but if you are looking for something specific like source stl or licenses for respective components that is the spot.


## ! Cautions !
### Print Setting Reliability
When I was working on these I had a bad habit of changing *Global* print settings when tuning in printing for a given plate, rather than scoping settings to specific objects/plates. Whoops. Live and learn. With that said, before hitting print on any given plate you should _really_ inspect the sliced version and make sure that everything makes sense before printing. If you find errors like this, please feel free to toss an issue on the repo or even fix and PR!

### Filament Selections
- Matte filament looks nice IMO. Layer adhesion however is worse than regular PLA, and for some of these pieces it does make a significant differnce. Also it is a board game, so losing all color pop I found actually takes away the overall 'fun' quality. Some things though do beefit from the sheen reduction such as landscape foundations. The filaments shown in the 3mf files *do not* match my recommendations! Google sheet is gold source for that. Feel free to fix mismatches and PR. 
- Player pieces printed in board colors are hard to see. Recommend using unqiue filamets from board for player pieces for contrast.
	- tokens.3mf vs tokens_2_tone.3mf : in 2 tone I added a few black layers to try to help contrast on colors needing it, but still meh. Recommend splurging on other colors.

### Known Issues
- 6p number tokenss '3' an '?' 'bips' have tapered base. Break easily. Would print a few extras, or fix and PR.
- Sheep : 2 specific sheep are weakly adhered and tend to break
- Wheat : Grain silos are weakly adhered and tend to break


## Why git?
Idk what the 'right' SW is for verisoning CAD, but this seemed like a convenient way to let me version control with immutable history and commit messaging, branches, etc. Idc about diff'ing features or geometry awareness. 