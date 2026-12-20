# Requirements Specification - Combien ?

## 1. Functional requirements
What the system must do.

| ID | Requirement | Feasible? |
|----|-------------|-----------|
| FR1 | The user can choose a departure and a destination | Yes |
| FR2 | The user can see the fair price range for a taxi or a motorcycle | Yes |
| FR3 | The user can refer to former prices recorded on his or her account when there is no data | Yes |
| FR4 | The user can propose a price he or she has paid before | Yes, but longer and difficult |
| FR5 | The app estimates a price even when no data exists | Difficult |

## 2. Non-functional requirements
How the system must behave.

| ID | Requirement | Feasible? |
|----|-------------|-----------|
| NFR1 | The application is simple and easy to use on a phone | Yes |
| NFR2 | The system adjusts the prices according to conditions entered by the user (for example weather conditions), using periods and dates, to indicate whether there might be traffic or not | Yes, but longer |
| NFR3 | The system adjusts the fares according to the time of the day: daytime 06:00-18:59 and night 19:00-05:59 | Yes |
| NFR4 | The app is fast and works within 5 seconds | Yes |

## 3. Feasibility analysis
Conclusions of the team:
- FR1 to FR3: feasible with Python, Flask and the trips already collected. FR3 needs user accounts and a database.
- FR4: feasible, but longer and difficult. It needs a form, a place to store the submitted prices, and a check before publishing.
- FR5: difficult. It needs an estimation method, for example the distance between neighborhoods.
- NFR1 and NFR4: feasible.
- NFR2: feasible, but longer. It needs data about weather and traffic.
- NFR3: feasible, but it needs prices collected by time of the day. Our current data has no time information.
