# Synthetic Clinical Abbreviation Dataset

This folder contains 1,000 fully synthetic records for sequence-to-sequence modelling of clinical abbreviation expansion and terminology normalization.

## File
`synthetic_clinical_abbreviation_dataset_1000.csv`

## Task
Input: abbreviated clinical sentence  
Target 1: expanded clinical sentence  
Target 2: normalized clinical sentence

## Splits
- Train: 800 records
- Validation: 100 records
- Test: 100 records

## Important Note
The records were generated using controlled synthetic templates and randomized clinical terminology. They do not contain real patient information. The dataset is suitable for prototyping, coursework, and GAN/Transformer pipeline experiments, but it is not a substitute for clinically validated data.

## Columns
- `record_id`: Unique synthetic identifier
- `abbreviated_clinical_text`: Input sentence containing an abbreviation
- `abbreviation`: Abbreviation appearing in the sentence
- `expanded_form`: Full clinical expansion
- `normalized_term`: Standardized term
- `expanded_clinical_text`: Sentence with the abbreviation expanded
- `normalized_clinical_text`: Sentence using the normalized term
- `clinical_specialty`: Associated medical specialty
- `icd10_category`: Indicative ICD-10 category
- `difficulty_level`: Easy, Medium, or Hard
- `dataset_split`: train, validation, or test
- `generation_method`: Transparent description of how the row was produced

## Suggested Models
T5, FLAN-T5, BART, mT5, or another encoder-decoder Transformer.
