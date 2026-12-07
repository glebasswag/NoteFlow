# Specificația Cerințelor Software (SRS) – NoteFlow

Acest document definește funcțiile și caracteristicile de calitate propuse pentru aplicația desktop **NoteFlow**. Aceste cerințe reprezintă specificații pentru dezvoltarea ulterioară, nu rezultate ale testării unei aplicații implementate.

## 1. Descrierea generală și utilizatorii țintă

**NoteFlow** este un proiect de aplicație desktop destinat creării, organizării și partajării notițelor, cu sincronizare prin cloud și protecție prin criptare.

* **Utilizatori:** elevi, studenți și alte persoane care își organizează informațiile și au nevoie de acces la ele de pe mai multe dispozitive.
* **Destinatari:** utilizatorii cu care o notă este partajată.

## 2. Cerințe funcționale

| Cod | Cerință |
| :--- | :--- |
| **CF01** | Autentificarea utilizatorilor. |
| **CF02** | Crearea notelor cu titlu și conținut. |
| **CF03** | Editarea notelor existente, cu salvare automată. |
| **CF04** | Ștergerea notelor și restaurarea lor din coș. |
| **CF05** | Organizarea notelor în foldere și căutarea lor. |
| **CF06** | Partajarea unei note cu alt utilizator, cu drept de citire sau de editare. |
| **CF07** | Sincronizarea notelor cu cloud-ul și lucrul offline. |

## 3. Cerințe nefuncționale

| Cod | Cerință |
| :--- | :--- |
| **CNF01** | Criptarea datelor: notele sunt stocate local și în cloud criptate cu AES-256. |
| **CNF02** | Parolele sunt stocate prin hash cu salt. |
| **CNF03** | Transmiterea datelor către cloud prin conexiune securizată (HTTPS/TLS). |
| **CNF04** | Timp de răspuns propus de maximum 2 secunde în condiții normale. |
| **CNF05** | Interfață clară și intuitivă. |
| **CNF06** | Salvarea periodică a datelor. |
