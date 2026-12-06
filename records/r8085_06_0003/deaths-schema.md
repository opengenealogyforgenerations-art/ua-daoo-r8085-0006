# Civil death records

`deaths.csv` contains one row per death act.

- `record_id` is a stable identifier. `source_id`, `frame` (1-based PDF page), and `archival_leaf` cite the source.
- `record_number` preserves the act number. `death_date` is the recorded date of death, using DD.MM.YYYY when legible.
- Use `birth_date` for the recorded birth date or year, `death_place` for the recorded place of death, and `occupation`, `marital_status`, and `death_informant` for the corresponding register columns.
- Preserve the original wording of the deceased person's name, age, sex, and cause of death. Enter burial or clergy details where the act provides them.
- Preserve other details, including the registration date, registrar, declarant, relatives, residence and marginal notes, in `notes` when present.
- Leave absent values empty. Use `[reading?]` for uncertain readings and `[illegible]` for unreadable text.
