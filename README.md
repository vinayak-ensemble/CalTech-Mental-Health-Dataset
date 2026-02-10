---
dataset_info:
  features:
  - name: user
    dtype: string
  - name: age
    dtype: int64
  - name: ethnicity
    dtype: string
  - name: gender
    dtype: string
  - name: phq1
    dtype: float64
  - name: phq2
    dtype: float64
  - name: phq3
    dtype: float64
  - name: phq4
    dtype: int64
  - name: phq5
    dtype: int64
  - name: phq6
    dtype: int64
  - name: phq7
    dtype: int64
  - name: phq8
    dtype: float64
  - name: phq9
    dtype: int64
  - name: phq
    dtype: float64
  - name: phq_2
    dtype: float64
  - name: gad1
    dtype: float64
  - name: gad2
    dtype: float64
  - name: gad3
    dtype: float64
  - name: gad4
    dtype: float64
  - name: gad5
    dtype: float64
  - name: gad6
    dtype: float64
  - name: gad7
    dtype: float64
  - name: gad
    dtype: float64
  - name: gad_2
    dtype: float64
  - name: duration
    dtype: float64
  - name: prompt_vad_cut_duration
    dtype: float64
  - name: prompt_vad_trimmed_duration
    dtype: float64
  - name: conversational_vad_cut_duration
    dtype: float64
  - name: conversational_vad_trimmed_duration
    dtype: float64
  - name: mos_pred
    dtype: float64
  - name: noi_pred
    dtype: float64
  - name: loud_pred
    dtype: float64
  - name: dis_pred
    dtype: float64
  - name: col_pred
    dtype: float64
  - name: bin_phq
    dtype: int64
  - name: bin_gad
    dtype: int64
  - name: split
    dtype: string
  - name: prompt
    dtype: string
  - name: state
    dtype: string
  - name: income
    dtype: string
  - name: english_preferred
    dtype: string
  - name: preferred_lang
    dtype: string
  - name: scores_anxiety
    dtype: float64
  - name: quantized_labels_anxiety
    dtype: int64
  - name: scores_depression
    dtype: float64
  - name: quantized_labels_depression
    dtype: int64
  - name: is_unbiased
    dtype: bool
  splits:
  - name: validation
    num_bytes: 4337865
    num_examples: 8113
  - name: test
    num_bytes: 3743545
    num_examples: 7034
  download_size: 1717911
  dataset_size: 8081410
configs:
- config_name: default
  data_files:
  - split: validation
    path: data/validation-*
  - split: test
    path: data/test-*
---
