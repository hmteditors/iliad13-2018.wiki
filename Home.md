Notes on Clean Up Work

as of 8:18 PM 7/13: bad dse triangle is fixed on the main scholia of Book 13.
I need to:
- re-run validation on all the folios to check bad xml and bad characters
- figure out which folios are missing other scholia indices (at this point because of how bad the mains are, I doubt that we should salvage anything that might be in the archive and just go from fresh with what's in this repo)
Both of these tasks should be quick and easy



- things I will not be addressing:
  - named entities without URNs
  - it appears in almost all the scholia that when they were edited, anywhere there is TEI mark up, the editors lost the first letter in subsequent words (e.g. when they tagged a persName they somehow grabbed the next letter in the next word and lost it when they were tagging so `Ἑκτωρ δε` became `<persName n="blah">Ἑκτωρ</persName>ε` 
  - there is some terrible discourse disambiguation mark up in Book 13 as well and that must be reviewed 
  - many of the scholia are missing passage references 

- other ongoing issues:
1. weird thing happened when I validated 169r, a scholion from 169v popped up on the bad characters report, as far as I can tell, everything in the dse relations was done correctly, so I'm stumped. Will see if present an issue still when I move on to the next folio
2. were the reinserted lines dealt with, because the ones with comments are not treated in our scholia edition. 