# Meeting Notes (Descending by date)

# Scheduled Meeting

#### 6 April 2018 @ 2:00 PM (1400) EDT

### Discussion Notes

### Next Steps

#### Next Scheduled Meeting: 13 April 2018 @ 2:00 PM (1400) EDT

---

# Scheduled Meeting

#### 30 March 2018 @ 2:00 PM (1400) EDT

### Discussion Notes

Gary successfully rewrote the program to include the "substring" technique that we discussed last time.  Essentially this is similar to subsequence, except that it does not allow for skipping.  This appears to align the existing structures that we had been working on in a way that is more in line with what we expected (reducing the local optimization issue present in the prior algorithm).

Gary also chose a given domain from the CATH database with 6 component proteins, and wrote a quick script to align them all against each other, and gathered statistics from them.  The chains all were aligned very tightly to each other, to the point that only a small number of Carbon-alpha's were unaligned. This doesn't really seem statistically significant, so we will likely not use these results in any way.

### Next Steps

Dr. Na suggested that we look at functional similarity within different chains, and compare alignments between those. Gary will attempt to choose some of these with Dr. Na's help.  

Dr Na also had to step out around 3:15 PM or so, which cut our meeting time short today, as Gary has a 4 PM call that he needed to attend.  Gary will do some more reading about functional similarity in protein families and get back to Dr. Na via email as to some potential candidates.

Gary opted to stay for another hour after Dr. Na returned and we discussed next steps.  We found a site regarding functional similarity of proteins, along with known similar residues that we can pull from.  We decided to run the program as it stands on a set of these, located [here](http://www.cathdb.info/version/v4_2_0/superfamily/1.20.80.10/funfam/2751/files/stockholm?task_id=&max_sequences=200&onlyseq=1). Dr. Na also asked Gary to look into implementing RMSD in the program as well, to get an idea of how good the alignment is once it's completed.

#### Next Scheduled Meeting: 6 April 2018 @ 2:00 PM (1400) EDT

---


# Scheduled Meeting

#### 16 March 2018 @ 2:00 PM (1400) EDT

### Discussion Notes

Gary and Dr. Na met for well over an hour to discuss further the issues surrounding the local optima problem in the algorithm.  It worked out that they had similar, but slightly different approaches.  Gary's being a 2-part algorithm that first used a version of the same algorithm with limited skips to find large sequences of well-aligned points, then using the original algorithm starting in the middle of some small number (2-3) of the top finds to produce the final alignment.

Dr. Na's version essentially performed the same task, but on a single run-through, maintaining multiple data items within the matrix.

Data item description:

LCUS - Longest Common Unbroken Sequence - using the Longest Common Substring type algorithm to maintain the longest unbroken alignment sequence ending at the current cell.  If the LCUS is starting anew, this will simply be a pointer back at the current cell.  We will also store length of the subsequence (starting at 1).

LCS*n* - Longest Common Subsequence - using the Longest Common Subsequence (the algorithm we're already using) to maintain the longest *n* subsequences available.  This is important as we likely want to maintain some small number of these as we proceed in our alignments.  We will also store length and error for the subsequence, starting at 1 and 0, respectively.

(Gary apologizes for not typing these up closer to when the meeting happened, I had them typed into my note taking app in my laptop, and forgot to paste them into Github and publish).

### Next Steps

Gary will get to revising the code to function in the above technique.  As discussed prior, Gary will be in all day meetings + presentations at the IBM Think conference all next week and will not be around Friday March, 23rd.  This meeting was "made up for" during spring break.  Gary will also look into pulling together some more test data if this revised algorithm appears to create some good results with the known data sets we have now.  Otherwise we will discuss results on the meeting on the 30th.

#### Next Scheduled Meeting: 30 March 2018 @ 2:00 PM (1400) EDT

---


# Scheduled Meeting

#### 9 March 2018 @ 2:00 PM (1400) EDT

### Discussion Notes

Gary and Dr. Na discussed thoughts around how to offset the local optima imposed by measuring fitness as distance from the substructure that's already been created.  By starting at the "beginning" the "match" is weighted toward the beginning of the structure.  There was some talk about using longest common substring in conjunction with longest common subsequence to get rid of this local optima - but it was determined that at least for now, we'd be losing out on later strings.  Gary also had a few ideas around cutting the search off at the point that 50% or more C-Alpha's were matched, if we were to do multiple searches, in order to reduce the runtime.

After being at home and thinking for a bit, Gary also had an idea to scan the protein chains first, obtaining the longest subsequence, with the caveat of no more than 1 sequential skip.  (similar to substring, but allowing for small errors), we could then run through a slight modification of the existing algorithm, starting at this largest (or perhaps the 2-3 largest) substructure - then being able to see which of the alignments is best.  This wouldn't affect the big-O notation of the algorithm - and ideally allow us to exit the optimization issue we have.

### Next Steps

Gary to continue refining the program to attempt to resolve the local optima issue.  We will meet next week, but the 23rd, we made up for over Spring Break, as Gary will be out-of-state on a business trip he can't get out of.

#### Next Scheduled Meeting: 16 March 2018 @ 2:00 PM (1400) EDT

---

# Scheduled Meeting

#### 2 March 2018 @ 2:00 PM (1400) EDT

### Discussion Notes

It was later in the week when Gary got the protein structures that were to be aligned with the program, so there was some work to be done in-session in terms of looking at and deciphering the aligned structures.

Dr. Na and Gary talked over the potential shortcomings of the algorithm as it stands.  Gary's line of thinking was that the starting point for the algorithm was potentially causing issues.  The LCS algorithm is obviously still correct, however the fitness measure of a complete graph measured on the structure starting at the 'first' backbone was causing a lack of alignment.

Gary's thought is that he wants to investigate starting a new structure when the algorithm "skips" over a pair of atoms. The algorithm should compare the length of the sequences at the end of the algorithm, and the longest should be returned.  This may cause some long runtimes in edge cases, but since the error bound is fairly tight for low string length, the algorithm should not create many unnecessary additional sequences. An additional help for this might be to ignore structures if they only contain 1-2 atoms, or test addition to the larger structures first, before adding to the smaller ones.

Dr. Na advocated for a slightly different technique using longest substring in addition to subsequence, which we will investigate further on the next visit.



### Next Steps





> Gary and Dr. Na agreed to meet next week, during spring break, as Gary will be speaking at an IBM conference the week of March 19th , and won't be able to make it back into Harrisburg by the meeting time that Friday.

Gary will work on implementing the changes he talked about, and attempt to choose some domains to pull test proteins from. 

Dr. Na will continue to talk about his version of the algorithm next time.

#### Next Scheduled Meeting: 9 March 2018 @ 2:00 PM (1400) EDT

---

# Scheduled Meeting

#### 26 February 2018 @ 2:00 PM (1400) EDT

### Discussion Notes

Gary refactored much of the original program, and data structures into a more generic form, in addition to this, the removal of the 13 angstrom limit seems to have finally fixed the algorithm so that it can match appropriate sections of the matched proteins.  

There's some concern in the ability of the algorithm to match different sections of the protein when substructures are similar at small scales, but different at larger scales, however all in all the results are far more positive than they have been.

### Next Steps

Dr. Na to provide some additional protein structure to match, and Gary to look into domains of proteins to potentially submit to the algorithm to match against eachother, and compare within the PyMOL viewer.

#### Next Scheduled Meeting: 2 March 2018 @ 2:00 PM (1400) EDT

---

# Scheduled Meeting

#### 26 February 2018 @ 2:00 PM (1400) EDT

### Discussion Notes

Showed the results from the new algorithm, which look to be far more promising.  The algorithm is still accepting too many carbon-alphas into the chain, but it's functioning much better.  Dr. Na suggested to ditch the 13 Angstrom limit in scope and continue to calculate across the full structure as an improvement.  He also suggested looking at pulling some functions into subs as debugging wasn't easy for him in the current program structure.

Additionally, we discussed going over the quaternion paper at the next meeting.

### Next Steps

Gary to remove the 13 Angstrom limit, and ensure the rest of the program structure is functioning as designed.  


#### Next Scheduled Meeting: 26 February 2018 @ 11:30 AM (1130) EDT

---

# Scheduled Meeting

#### 16 February 2018 @ 2:00 PM (1400) EDT

### Discussion Notes

Met and discussed some of the potential shortcomings of only looking at a single distance from the new C-alpha to the previous ones.  We had a long talk about how to use a complete graph to do this, which is actually more in line with the original implementation, the difference being to calculate the error for all of the distances, instead of comparing them all to find a match, which was erroneously done in the initial implementation.  We also talked some about quaternions and how we can use those to look at our results.

Additionally, the PyMOL viewer, and output from the program of the aligned subset of Carbon-alphas in PDB form  has been instrumental in moving forward, and made visual inspection of the proteins and resulting aligned structures far, far easier.

### Next Steps

Gary's going to rewrite the extension logic to use differences in complete graph to calculate the error.

#### Next Scheduled Meeting: 23 February 2018 @ 2:00 PM (1400) EDT

---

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

#### Next Scheduled Meeting: 16 February 2018 @ 2:00 PM (1400) EDT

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