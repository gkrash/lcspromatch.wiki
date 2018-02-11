# Meeting Notes (Descending by date)

# Scheduled Meeting
#### 12 Feburary 2018 @ 3:00 PM (1500) EDT

### Discussion Notes

Gary committed comments all changes he made, but as a summary:

* Re-wrote support / install structure, so it can run on other machines more easily (like my lapotp.)

* Modified and renamed the distance/distance cap calculation so that it makes more sense.  The prior "error limit" that we used was a number far too high to make sense.  I did some analysis on the objects we were using, and pulled this back to being the mean difference between a given pair of C-alpha's at the same location in each protein, plus a standard deviation (or around .04).  This will need some additional analysis.

* Modified the script to more consistently implement base-cases between the different local choices.

* Added some additional collected data from PDB, in the residue number.  This makes comparison within PyMOL a lot easier.

* Implemented some export of data:
  * Can output "distance to next" CA for both proteins, as well as the difference for import into a spreadsheet or other software for some diagnostics.
  * Can output the "matched" substructure in PDB format for import into PyMOL and comparison / RMSD analysis
  * Can output just the CA atoms from each structure as well, if needed (don't believe this is largely useful, so it's really only half-implemented)

* Added a MD file that contains some notes on PyMOL that I've been using to cut / paste in looking at the data we have matched.

RMSD for the "matched" structures is currently sitting slightly higher than the RMSD found for the total structure, but at least it's getting closer now

#### lcsProMatch RMSD (from PyMOL)
RMSD=4.749
Starting with 485 atoms, finishing at 327 over 6 cycles
32.57731959% of original structure thrown away

#### Base Structure RMSD (from PyMOL)
RMSD=4.296
Starting with 3831 atoms, finishing at 2698 over 6 cycles
29.57452362% of original structure thrown away

As to why this happens? - I think since the RMSD takes into account 3d structure, it will cause "more" error because we're ignoring it to a certain degree with our intra-molecular distances.  A good sign, however, is that we're reducing the number of steps we have to do fairly drastically, and maintaining an RMSD similar to the original structure.  only looking at 485 atoms to begin with, out of 3831 in the original structure is a reduction of around ~87% of the structure.  This might be able to be further improved by a better error cap, and/or gap selection criteria.





---

# Scheduled Meeting

#### 2 Feburary 2018 @ 2:00 PM (1400) EDT

### Discussion Notes

Discussed Z-scores, Dali's implementation

Dr. Na to send me a paper on RMSD implementation for protein matching (rotation / translation being the focus of what needs to be worked on)

Covered notes from papers, decided to leave out vector information for now, perhaps in the future we can put that back in.

Discussed the possibility of implementing '20' amino acid types in with what we're doing as well. Likely will be included later on.

### Next Steps

Implement z-Score based on RMSD, compare to Dali result for some 2 proteins, compare to our algorithm on the same.

Gary needs to correct localError vs myError problem in GH MatchPDB.

Gary needs to modify run scripts to post results to Git

Dr. Na needs to pull together some protein structures to do the matching on.

#### Next Scheduled Meeting: 9 February 2018 @ 2:00 PM (1400) EDT

---

# Scheduled Meeting
#### 24 January, 2018 @ 5:00 PM (1700) EDT

### Discussion Notes

Met and discussed some of the papers that Dr. Na found related to the project, as well as discussed the changes to the existing program that needed to be made, as well as testing criteria.

### Next Steps

Gary to modify existing program to only 'add to the end' with a single pair

Gary to write summaries of 2-3 of the papers that were provided, and write citations for each

Dr. Na to review papers as well, for applicability.


#### Next Scheduled Meeting:

2 February 2018 - 1400 EDT - 1500 EDT

---

# Initial Meeting
#### 18 January, 2018 @ 1700 EDT - 1800 EDT

Today we discussed what the overall targets are for the semester and this independent study.  Dr. Na made several observations regarding the state of the paper and work from last semester, along with suggestions of things to fix moving forward.

### Discussion Notes

#### Timeline + Goals agreed to:

Out of 15 weeks to work in the semester,

Work focused on the Algorithm and Program will be focused on for the first 10 weeks, then 3-4 weeks to work on the paper rewriting parts, and some potential minor tweaks to the program / algorithm.

We agreed to meet weekly, preliminarily scheduling meetings for Friday at 3 PM (1500) EDT.  Generally speaking Gary should be in town at this time, but on the off chance that it's not possible for a given week, we will attempt to meet remotely if we have to, via Gary's webex.

Target is to produce a paper that we are comfortable submitting to a conference.

#### Contingency Plan

If for some reason the results still aren't strong by mid-April, we will likely continue to make some tweaks to the algorithm, and more than likely combine this work with the work from other students for submission with their paper at a later time.


#### Next scheduled meeting: Wednesday, 24 January 2018 @ 5:00 PM (1700) EDT

---
