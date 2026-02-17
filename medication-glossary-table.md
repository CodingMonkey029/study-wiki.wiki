|                             | 현재 사용 중                                       | legacy 5                              | 4                             |  3                                       | 2                                        | 1             |
|-----------------------------|-----------------------------------------------|---------------------------------------|-------------------------------|------------------------------------------|------------------------------------------|---------------|
| 복용                          | SCHEDULED_DOSE                                |                                       |                               |                                          | DOSE_INSTANCE                            |               |
| 복용 레코드                      | (prescription_id, SD_i_MIN)                   | (prescription_id, SD_i_TS)            | (drug_id, SD_i_TS)            | (drug_id, DI_i_TS) 2144a25 슈도수정 yaml에 반영 | (Drug_i, DI_i_TS)                        | (Drug_i, T_i) |
| 약효 발현<br>end point          |                                               |                                       |                               | DOA_i_End_TS                             | End(Drug_i, T_i)                         | End_i         |
| 약효가 발현되어<br>점유된 time frame  | DrugEffect_DurationOfAction_INTERVAL_i        |                                       |                               |                                          | EFFECT(i)                                | 커버            |
| 말기<br>interval              | DrugEffect_WearingOff_INTERVAL_i              |                                       |                               | DrugEffect_WearingOff_Interval_i         | tail_effect_active_interval(Drug_i, T_i) | 끝물            |
| 약효<br>길이                    | drug_effect_duration_minutes[prescription_id] | drug_effect_duration(prescription_id) | drug_effect_duration(Drug_id) | drug_effect_duration(Drug_i)             |                                          |               |
| 말기<br>길이                    |                                               |                                       |                               | drug_effect_WearingOff_duration(Drug_i)  | tail_effect_duration(Drug_i)             |               |





| 기능 | 설명 |
|---|---|
| 줄바꿈 | 첫 번째 줄<br>두 번째 줄 |
| 목록 | <ul><li>항목 1</li><li>항목 2</li></ul> |
