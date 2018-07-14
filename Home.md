Notes on Clean Up Work

- indexed missing scholia (non-Mains) through 167r
- started just cleaning main scholia from 167v

- still missing all other non-main scholia indices from 167v to 174v

- 175r missing interiors, interlinear, and exterior indices 
- 175v missing interior and interlinear indices
- 176r missing interior indices
- 176v missing exterior, interior, interlinear indices
- 177r missing interlinear, interior, exterior indices
- 177v missing interlinear and interior indices
- 178r missing interlinear and interior indices (the triangle is a hot mess) 
- 178v 
- 179r
- 179v
- 180r

realized at 178v, that images are not matched to the correct xml edition of main scholia. I hope this is only affecting the ones labeled A... xml A34 corresponds to image A32 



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