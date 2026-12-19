[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001519-blue)](https://doi.org/10.82901/nemar.nm001519)

# Data and analysis of behavioral and fNIRS data on arithmetic across the lifespan

## What this dataset is

BIDS (raw) fNIRS dataset: Data and analysis of behavioral and fNIRS data on arithmetic across the lifespan. This deposit contains 148 participant(s); 148 SNIRF recording(s); task(s): arithmetic. Source record: https://www.psycharchives.org/jspui/handle/20.500.12034/16994.
[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1371%2Fjournal.pone.0353139-blue)](https://doi.org/10.1371/journal.pone.0353139)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.


## Citation and contact

Artemenko, Christina, Avcil, Mine. "Data and analysis of behavioral and fNIRS data on arithmetic across the lifespan". https://www.psycharchives.org/jspui/handle/20.500.12034/16994. This deposit is a BIDS conversion of that release.

## Source

- Repository: psycharchives (doi:10.23668/psycharchives.21611)
- Dataset DOI: https://doi.org/10.23668/psycharchives.21611
- URL: https://www.psycharchives.org/jspui/handle/20.500.12034/16994
- Creators (repository metadata): Artemenko, Christina; Avcil, Mine
- Publication year: 2026
- Licence stated by the source: CC-BY-4.0
- Associated paper: doi:10.1371/journal.pone.0353139 [dataset config (reviewed)]


## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The study was approved by the Ethics Committee for Psychological Research of the University of Tuebingen.


## At a glance

- 148 participant(s); 148 SNIRF recording(s); task(s): arithmetic; device (sidecar): Hitachi ETG-4000; sampling 10.0 Hz (details in Conversion below).

## Contents of this copy

- Recordings converted: 148 of 148 selected (snirf files in the release); subjects: 148; total duration: 75.372 h.
- fNIRS recording files found by the census, by format: {'snirf': 148}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'nirs': 148, 'csv': 22, 'jasp': 16, 'xlsx': 2, '': 1, 'r': 1, 'm': 1}. They stay available from the source repository.
- Tasks (BIDS task labels): arithmetic.
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 4736}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 148 converted subjects. Columns group, age, gender come from the source participants.tsv or the recording file headers (148 subjects).
- Subject labels are the 3-digit participant codes of the release (first digit 1 = children, 2 = younger adults, 3 = older adults).
- group: age group from the release folder (children, younger adults, older adults); paper: children (3rd and 4th grade), younger adults (18-34 years), older adults (above 60 years).
- age (years) and gender (female, male, diverse) from the release table life-neuro_data_behavioral.csv (columns age, gender; 'NA' there is n/a here). Education, test scores, questionnaire items and the exclusion columns of that table are not carried.

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 148 of 148 converted files open with mne.io.read_raw_snirf (MNE-Python).

## Data provenance

Acquisition facts that the recording files do not state, with where each value comes from. Confidence: stated (the release), paper (associated paper), device-spec (manufacturer specification of the named model), software-convention (documented export convention of the software that wrote the files), derived-from-data (a test on the data).

| Fact | Value | Source | Quote | Confidence |
|---|---|---|---|---|
| Wavelengths (nm) | 695.0, 830.0 | release SNIRF files life-neuro_NNN.snirf /nirs/probe/wavelengths (all 148 files); paper Artemenko & Avcil 2026 (PLOS ONE, doi:10.1371/journal.pone.0353139), ... | probe/wavelengths [695. 830.]; paper: "This fNIRS device uses wavelengths of 695 ± 20 nm and 830 ± 20 nm as light sources" | stated |
| Sampling frequency (Hz) | 10.0 | paper Methods 'fNIRS data acquisition'; release SNIRF /nirs/data1/time (median step 0.1 s in all 148 files) | "a sampling rate of 10 Hz" | stated |
| Device | Hitachi ETG-4000 Optical Topography System (continuous wave), 10 sources and ... | paper Artemenko & Avcil 2026, Methods 'fNIRS data acquisition' | "The fNIRS data was acquired using the continuous wave ETG-4000 Optical Topography System (Hitachi Medical Corporation, Tokyo, Japan) ... The optodes (10 sources and 8 detectors) were embedded in a cap (Brain Products GmbH, Herrsching, Germany) with an inter-optode distance of 30 mm." | paper |
| Channel kinds | raw CW light intensity (SNIRF dataType 1, NIRSCWAMPLITUDE), one channel per s... | release SNIRF measurementList dataType (1 in all 32 entries of every file); release METADATA.md; release analysis script life-neuro_analysis_neuro_script.m | METADATA.md: "life-neuro_XXX.snirf = data files including raw fNIRS data per participant"; script: "%% convert data to optical density changes (dOD) j = nirs.modules.OpticalDensity;" then "j = nirs.modules.BeerLambertLaw;" | stated |
| Channel layout | 16 source-detector channels in two probesets (left and right hemisphere, 8 ch... | release SNIRF measurementList (16 source-detector pairs x 2 wavelengths, identical in all 148 files); release analysis script; paper Fig 1 | script: "amplitude = zeros(size(hbBlockAverage,1),16,4); % number of subjects, 16 channels, 4 conditions"; paper Fig 1: "fNIRS probesets covering frontal and parietal areas of the left and right hemispheres. The probesets were fixed at P3/P4 and oriented towards F3/F4" | stated |

- Wavelengths (nm): the registered report protocol (Artemenko 2021, doi:10.1371/journal.pone.0256232) states the same
- Sampling frequency (Hz): SNIRF metaDataTags TimeUnit reads 'unknown'; the time vectors (0, 0.1, 0.2, ... s; recordings of 1264-4579 s) agree with 10 Hz in s
- Device: the release SNIRF files were written by Homer3 (metaDataTags AppName snirf-homer3); they have 10 sources and 8 detectors as in the paper
- Channel kinds: unit not stated (ETG-4000 raw output): values lie between -5.0 and 4.9998 over the 148 files (median per-file mean about 2.2), largest value 4.9998 in 46 files (saturation ceiling); 53 files hold values <= 0
- Channel layout: 8 pairs per probeset from the SNIRF link list (sources 1-5 / detectors 1-4 at negative x, sources 6-10 / detectors 5-8 at positive x); the paper text reads "The probesets consisted of 4 parietal channels (IPS, SMG, AG) and 5 frontal channels (MFG, IFG) per hemisphere" (9 per hemisphere), while the released files and the authors' script hold 16 channels. SNIRF optode positions are a schematic fl...

## Known issues

- The SNIRF files were written by Homer3 (snirf-homer3) from the authors' Homer .nirs files; their metaDataTags TimeUnit and FrequencyUnit read 'unknown'; time steps are 0.1 s in every file (10 Hz, as stated in the paper).
- Raw ETG-4000 light intensities (SNIRF dataType 1) are kept unchanged; the device output is bounded at +/-5 (largest value 4.9998 in the release, reached in 46 of 148 files, a detector saturation ceiling) and 53 files contain values <= 0 (smallest -5.0), which cannot be log-transformed to optical density without treatment (the authors' script uses nirs.modules.OpticalDensity followed by FixInfs and FixNaNs).
- Paper/report check, participants.n: the paper states 183 (doi:10.1371/journal.pone.0353139, Methods > Participants, paragraph 15); the deposited data show 148 (match note: 60 children + 62 younger adults + 61 older adults participated; exclusions follow (criteria, missing data, noisy channels); the release has 148). The data were kept as released (raw data are the reference).
- Paper/report check, participants.age_mean: the paper states children: 9.46; younger_adults: 22.4; older_adults: 68.56 (doi:10.1371/journal.pone.0353139, Methods > Participants, paragraph 15); the deposited data show 34.495 (match note: group-wise, before exclusions). The data were kept as released (raw data are the reference).
- Paper/report check, participants.age_sd: the paper states children: 0.61; younger_adults: 2.92; older_adults: 5.41 (doi:10.1371/journal.pone.0353139, Methods > Participants, paragraph 15); the deposited data show 25.194. The data were kept as released (raw data are the reference).
- Paper/report check, participants.age_range: the paper states children: 8.33, 10.67; younger_adults: 18.25, 32; older_adults: 60.08, 83.92 (doi:10.1371/journal.pone.0353139, Methods > Participants, paragraph 15); the deposited data show 8.33, 82.92. The data were kept as released (raw data are the reference).

## Optode positions

- The source files store a flat 2-D probe layout (z = 0 or 2-D arrays only). optodes.tsv gives x, y of that layout with z n/a; these are layout coordinates, not anatomical positions.

## Events

- 19646 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- 19646 stimulus rows repeat another row exactly (the source files carry duplicate stim groups, as Homer3 exports do); each event is listed once in events.tsv. The SNIRF files keep the source stim groups.
- Events are the SNIRF stim groups of the release files (onset in s from the recording start). trial_type from the release analysis script life-neuro_analysis_neuro_script.m (RenameStims): code 1 'as' addition simple (without carry), 2 'ac' addition complex (with carry), 3 'ss' subtraction simple (without borrow), 4 'sc' subtraction complex (with borrow), 5 practice items; the script keeps 1-4 for analysis. Every file has 32 events of each code 1-4 (128 trials; paper: 'The 128 trials were presented in 4 runs of 32 trials each (8 trials per condition)'); code 5 has 4 events in 138 files and is absent in 10; 3 files also hold 50 events of an undocumented code 6, kept as '6'. Paper: each problem was shown with a 30 s time limit and disappeared upon button press, followed by a 4-7 s inter-trial interval; the stored event duration of 10 s is the value in the files, not the trial length (trials end at the response). Each release SNIRF file holds every stim group twice (stim01..stim05 and stim1..stim5, identical onsets, durations and names); they stay in the SNIRF files as released, events.tsv lists each event once.

## Known gaps

- 35 of the 183 participants of the study have no fNIRS file in the release: the 25 participants flagged exclusion_fNIRS = 1 in life-neuro_data_behavioral.csv (excluded from the fNIRS analysis by the authors; paper: more than 50% missing neural data n = 1, more than 5 noisy channels n = 7, besides the general exclusions) and 10 participants with exclusion_fNIRS = 0 whose absence the release does not explain.
- the auxiliary channel aux1 of the release SNIRF files is all zero in every file.

## Source data, conversion provenance and quality checks

- **Conversion provenance**: Built directly from the upstream PsychArchives SNIRF files (`doi:10.23668/psycharchives.21611`) and `life-neuro_data_behavioral.csv` using Python (`h5py`) as described in `## Conversion` above. No standalone `code/` directory or local executable pipeline scripts are redistributed in this repository.
- **Quality checks**: All `148` SNIRF files open with `mne.io.read_raw_snirf`, preserve `32` channels (`16` source-detector pairs x `2` wavelengths `695/830 nm`) at `10.0 Hz`, and contain raw ETG-4000 CW intensity values (all channels include non-positive samples, `0%` have median `<= 0`). Automated QC output is stored under `derivatives/neuralreport/`.

## Paper and verification

- Paper: Christina Artemenko (first author) (2026). No developmental fronto-parietal shift in brain activation during mental arithmetic across the lifespan: A registered report. PLoS ONE. https://doi.org/10.1371/journal.pone.0353139
- Association with this dataset: confirmed (data statement: data on OSF 6emdy and PsychArchives 10.23668/psycharchives.21611 / deposit ReferencesAndLinks doi:10.23668/psycharchives.21611 and doi:10.1371/j [...]; N: 183 participated (60 children, 62 younger adults, 61 older adults) before exclusions / deposit 148 sub-* folders (children 40, younger adults 58, older adult [...]; task: mental arithmetic (addition/subtraction with and without carry/borrow), verbal production / deposit TaskName arithmetic; device: Hitachi ETG-4000, 695/830 nm, 10 Hz, 10 sources x 8 detectors, 30 mm / deposit Hitachi ETG-4000, 10 src, 8 det, 16 pairs, 695/830 nominal, 10 Hz; authors: Artemenko C., Avcil M. (University of Tuebingen) / deposit Authors: Artemenko, Christina; Avcil, Mine).
- Paper comparison summary below was verified directly against `doi:10.1371/journal.pone.0353139` (`PMC13440826`) and the PsychArchives source files; standalone intermediate comparison files are not redistributed in this deposit.
- Agrees (7): device.make (Hitachi); device.model (ETG-4000); device.wavelengths_nm (695, 830); device.sampling_rate_hz (10); placement.n_sources (10); placement.n_detectors (8); participants.age_unit (years).
- Filled in from the paper (2): CapManufacturer = Brain Products in *_nirs.json (148 files) (doi:10.1371/journal.pone.0353139, Methods > fNIRS data acquisition, paragraph 24); EthicsApprovals = "The study was approved by the Ethics Committee for Psychological Research of the University of Tuebingen" in dataset_description.json (doi:10.1371/journal.pone.0353139, Methods > Participants, paragraph 15).
- Stated by the paper, not in the BIDS metadata of this deposit (summarized here, not written into data or participant files) (4): placement.sd_distance_mm (30); placement.anchors_10_20 (P3, P4); placement.regions (frontal (MFG, IFG), bilateral, parietal (IPS, SMG, AG), bilateral); participants.population (children (3rd and 4th grade), adults (younger, 18-34 years), older adults (above [...]).
- Disagrees (4): participants.n: deposit 148, paper 183; participants.age_mean: deposit 34.495, paper children: 9.46; younger_adults: 22.4; older_adults: 68.56; participants.age_sd: deposit 25.194, paper children: 0.61; younger_adults: 2.92; older_adults: 5.41; participants.age_range: deposit 8.33, 82.92, paper children: 8.33, 10.67; younger_adults: 18.25, 32; older_adults: 60.08, 83.92. The data were kept; see Known issues.
- Ethics (paper): "The study was approved by the Ethics Committee for Psychological Research of the University of Tuebingen" (doi:10.1371/journal.pone.0353139, Methods > Participants, paragraph 15); consent: "Informed consent was obtained via mouse click from all adult participants, from the parents of the participating children, and from the participating children in an age-appropriate, simplified form.".

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`).
- `derivatives/fnirs-montage/`: Approximate 3D `fsaverage` optode and channel coordinates placed from the 2D layout and paper anatomical anchors (`P3`/`P4` toward `F3`/`F4`).
