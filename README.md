# Data

This folder contains the price data used by the Combien? application.

## Source
Prices were collected through a WhatsApp questionnaire sent to residents of different neighborhoods in Yaoundé, and from personal knowledge of team members.

## File: prix.csv
One line per trip. The prices come from the answers received.

## Columns
- depart: starting neighborhood
- destination: arrival neighborhood
- taxi_min / taxi_max: price range by taxi (FCFA)
- moto_min / moto_max: price range by motorcycle (FCFA)
- nb_taxi / nb_moto: number of answers behind each price

## Other file
The spreadsheet prix_yaounde.xlsx contains the same data, with a sheet of raw answers and a summary sheet.

## Notes
- Prices are in FCFA.
- When only one price was given, min and max are equal.
- An empty cell means that no price is known (for example, 8 trips have no motorcycle price).
- Some prices still need to be confirmed by a second person.
