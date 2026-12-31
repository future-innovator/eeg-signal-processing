# Decoding imagined hand movement from EEG

**Question:** can a computer tell whether someone is imagining moving their left or right hand, using only EEG?

**Data:** PhysioNet EEG Motor Movement/Imagery dataset (64 electrodes, 160 Hz), imagined left and right fist runs, about 45 trials per person.

**Method:** 8-30 Hz band-pass filter, 0.5 to 3.5 s after the cue, 4 CSP components, and LDA, scored with 5-fold cross-validation. I used person 1 to develop the method, fixed the plan (21 electrodes over the movement area), then tested it on 10 new people.

## Results

![Accuracy by person](accuracy_by_person.png)

- The 10 new people averaged 58%, ranging from 36% to 98%. Guessing is about 50%.
- Two people were decoded well (87% and 98%). For the 98% person, the CSP maps showed clear spots over the left and right hand areas.
- As a group, the average was not clearly better than guessing (p = 0.2).

## Limitations

- Only 45 trials per person, so scores between about 35% and 65% could be luck.
- Electrodes outside the movement area still reached 89% for the best person, so signal spread or visual attention may contribute.
- There were no muscle recordings to confirm that people only imagined moving.

## Notebooks

1. Signal processing basics
2. EEG basics
3. Machine learning basics
4. Linear algebra for CSP
5. Left vs. right hand decoding

## Credits

Data: PhysioNet EEG Motor Movement/Imagery dataset (https://physionet.org/content/eegmmidb/1.0.0/).
Tools: MNE-Python and scikit-learn.
Code was written with help from an AI assistant. I made the analysis decisions and checked the results.