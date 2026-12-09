# 0.4.55.1a - Tetration Block Layer
## MAIN IMPROVEMENTS
Tetration Blocks now have their own separate layer/tab with 20 upgrades purchased using available Blocks
Block upgrades strengthen all lower-layer production, T.P.P.B Token payout and speed, and Free Auto-Level gains
Every lifetime Block reduces the Free Auto-Level rung requirement: x10,000 / (Blocks earned + 1), to a minimum of x2
Blocks spent on upgrades still count toward the permanent rung-requirement reduction
Existing v0.4.55 saves migrate their Block balances into the new layer and lifetime counter

i fixed it. (now the library is extended to 10^^^1.79e308)
# 0.4.55a - Tetration Blocks
## MAIN IMPROVEMENTS
Tetration Blocks: exchange every 10^150 Tetration Tokens for 1 Block; exchange all complete Blocks at once and keep the remainder
Tetration Blocks are saved, displayed on the Tetration tab, and survive Re-Tetration
Re-Tetrate now resets the potential rung and its per-run baseline, so another Tetration must be earned after rebuilding
Potential progress uses cumulative Free Auto-Level grants since the last Re-Tetrate; manual upgrade purchases cannot skip rungs
Free Auto-Level uses adaptive layer steps when Decimal's floating-point tower-height precision would otherwise stall growth
Extreme Crystal Booster labels are shortened safely so nested names cannot sprawl or recurse forever
HzScript loop/while commands resume correctly when a nested bulk command yields across ticks
A locked Infinity/Eternity dialog can be reopened after a save/load interruption
The animated background has slow, theme-matched glow blooms behind the glass panels

# How it works
Start your HZ Gain.  
reach 1M Hz to get volume.  
get more volume for speaker  
get infinity  
get infinity upgrade  
get infinity machine  
get eternity  
get eternity upgrade  
automate stuff  
and thats it for all.
# 0.4.54a - Tetration Tokens
## MAIN IMPROVEMENTS
the potential has no ceiling any more — ^^24, ^^100, ^^1000, it keeps going
new layer: Tetration Tokens with 25 upgrades (every layer, tokens, bar speed, bar payout, free levels)
new interactive T.P.P.B with 15 upgrades of its own — click to push, claim when full
the bar pays tetration-powered Tokens: each rung of the potential multiplies the payout by 10
Re-Tetrate wipes everything below, keeps Free Auto-Level and Tokens, and gives +1 Tetration (x10 everywhere)
# 0.4.53.5a - Potential From Gains
## MAIN IMPROVEMENTS
the potential now climbs on what you gain instead of a 5-second timer
every rung needs your total free levels to grow x10,000
the card shows a progress bar to the next rung instead of a countdown
idle time alone moves the ladder nowhere
# 0.4.53.4a - Crystal Booster Crash Fix
## MAIN IMPROVEMENTS
fixed Buy Max on the crystal element crashing the Sound Crystals layer
cause: at wild Booster counts the name builder fed NaN back into itself and recursed until the stack blew
booster names, power labels and Greek numerals now stop safely instead of recursing
Buy Max can no longer store an Infinity Booster count, and a save holding NaN/Infinity is cleaned on load
# 0.4.53.3a - Free Auto-Level: Real Tetration
## MAIN IMPROVEMENTS
fixed ^^2 / ^^3 / ^^4 doing nothing once levels got enormous
cause: at that size a plain power hands back the same number, the library has no precision left there
tetration rungs now use the exact layer step: ^^2 adds 1 layer, ^^3 adds 2, ^^4 adds 3, and so on
if a rung overflows it falls back to adding a layer rather than returning what you already had
# 0.4.53.2a - Free Auto-Level: No Ceiling
## MAIN IMPROVEMENTS
fixed the ^2 / ^4 / ^8 potential rungs doing nothing
free levels were clamped at 1e300, so squaring a capped level came straight back to the same number
levels now climb past 1e300, so every rung of the ladder is visibly stronger
if a rung would overflow the number library it falls back to squaring instead of freezing
# 0.4.53.1a - Free Auto-Level: Potential
## MAIN IMPROVEMENTS
Free Auto-Level now always gives levels (it did nothing when you couldn't afford one)
Gains escalate: x4 -> x8 -> x16 -> ^2 -> ^4 -> ^8 -> ^x^2 -> ^x^4 -> ^x^x^2 -> ^^2 -> ^^3 -> ...
Potential climbs one rung every 5s while it is on, up to ^^30
# 0.4.53a - Free Auto-Level
## MAIN IMPROVEMENTS
Free Auto-Level toggle on the Hz tab (needs Sound Crystals): hz/vol/spk/infinity upgrades level themselves for free, nothing spent
Eternity and Sound Crystal upgrades are excluded
# 0.4.52a - Crystal Boosters
## MAIN IMPROVEMENTS
Crystal Boosters — a sub-prestige inside Sound Crystals, bought with crystals
Every Booster boosts every layer, and every Booster above it boosts it again
Alpha ... Omega, then Omega-/BiOmega- ... KilliOmega-, then Alpha2-... up to KilliOmega1000, then Alpha^2 ... Alpha^2^2
# 0.4.51a - LOOPS
## MAIN IMPROVEMENTS
buymaxautoall <N> — N loops of: max everything, Volume→Speaker, then Hz→Volume while Volume is empty
you can now automate the main layers.
Buy Max All Layers — maxes Hz, Volume and Speaker upgrades in one click
Buy Max All Prestige Layers — maxes Infinity, Eternity and Sound Crystal upgrades in one click
Sound Crystals — new prestige at 10^10^3 (1e1000) Eternity, 15 upgrades, boosts every layer
HzScript: buymaxall base / prestige / all
# 0.4.46.1a
## MAIN IMPROVEMENTS
You can now bulk max all on the layers
new prestige
## Bug fixes?:
way too much
## Planned updates
done  
done  
done  
0.4.4a: PROGRAMMING LANGUAGE OF ITS OWN????!?! (Now done!)  
0.4.5a: Sound crystals (boosts All prestige layers) (in progress)  
0.4.51a: automator LOOPS — buymaxautoall (Now done!)  
0.4.52a: Crystal Boosters sub-prestige (Now done!)  
0.4.53a: Free Auto-Level for hz/vol/spk/infinity (Now done!)  
0.4.53.1a: Free Auto-Level potential ladder (Now done!)  
0.4.53.2a: no level ceiling, power rungs actually do something (Now done!)  
0.4.53.3a: tetration rungs add real layers so ^^2 / ^^3 / ^^4 never freeze (Now done!)  
0.4.53.4a: Buy Max on crystal element no longer crashes the layer (Now done!)  
0.4.53.5a: potential climbs from gains, not time (Now done!)  
0.4.54a: unlimited potential + Tetration Tokens + T.P.P.B (Now done!)  
0.4.55a: Tetration Blocks (1 per 10^150 Tokens), review fixes and a softer themed background (Now done!)
0.4.55.1a: separate Tetration Blocks layer + upgrades, Block-scaled potential rung requirements (Now done!)
0.4.6a: Layer breaking..?  
0.4.7a: Superlayers (after tiers) and many more  
0.4.8a: Supertiers (what) and many more  
0.5b: [REDACTED]
