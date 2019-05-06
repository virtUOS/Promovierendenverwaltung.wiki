# Zuordnung Felder HisInOne <-> Stud.IP

## Tabelle _doktorandenverwaltung_ in Stud.IP

| Feld in Stud.IP                             | Feld in HIO                                     |
|---                                          |---                                              |
| hisinone_person_id                          | person.id                                       |
| geschlecht                                  | person.k_gender_id                              |
| geburtsdatum_tag                            | person.birthdate                                |
| geburtsdatum_monat                          | person.birthdate                                |
| geburtsdatum_year                           | person.birthdate                                |
| nachname                                    | person.surname                                  |
| vorname                                     | person.firstname                                |
|                                             | person.                                         |
|                                             | person.                                         |
|                                             | person.                                         |
|                                             | person.                                         |
|                                             | person.                                         |
|                                             | person.                                         |
|                                             | person.                                         |
|                                             | person.                                         |
|                                             | person.                                         |
|                                             | person.                                         |
|                                             | person.                                         |




## Alt

| Feldname                   | Tabelle HIO                 | Feld HIO                       | Feldname Stud.IP       |
|---                         |---                          |---                             |---                     |
| Hochschule                 | study_before                | university_lid                 |                        |
| Semester                   | study_before                | first_term_type_id             |                        |
| Jahr                       | study_before                | first_term_year                |                        |
| Geschlecht                 | person                      | k_gender_id                    |                        |
| Geburtsdatum               | person                      | birthdate                      |                        |
| Nachname                   | person                      | surname                        |                        |
| Vorname                    | person                      | firstname                      |                        |
| Matrikelnummer             | student                     | registrationnumber             |                        |
| Staatsangehörigkeit        | person_info                 | country_lid                    |                        |
| WeitereStaatsangehörigkeit | personinfo                  | second_nationality_country_lid |                        |
| Art der Promotion          | k_type_of_doctorate         | id                             |                        |
| ArtRegProm                 | k_doctoral_candidate_status |                                |                        |
| HochschuleErst             | university                  | id                             |                        |
| StaatHochschuleErst        | country                     | id                             |                        |
| HochschuleAbschlPr         | university                  | id                             |                        |
| StaatAbschlPr              | country                     | id                             |                        |
| Studienform_AbschlPr       | k_form_of_studies           | id                             |                        |
| Abschluss_AbschlPr         | degree                      | id                             |                        |
| Studienfach_AbschlPr       | subject                     | lid                            |                        |
| HZBArt                     | entrance_qualification_type | id                             |                        |
| HZBKreis                   | district                    | lid                            |                        |
| StaatHZB                   | country                     | id                             |                        |